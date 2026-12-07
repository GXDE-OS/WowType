# GXDE fork 维护说明

本仓库是 [Gloridust/WowType](https://github.com/Gloridust/WowType) 的 GXDE 分支：
上游源码按 tag 合并进来，`main` 上只额外带 GXDE 自己的打包和少量行为调整。

## GXDE 自己的改动

| 位置 | 内容 |
|---|---|
| `debian/` | Debian 标准打包（`dpkg-buildpackage`）；产物与 `scripts/package-deb.sh` 等价，另加下面两样 GXDE 默认值 |
| `.github/workflows/program-builder.yml` | 走 GXDE 的 building-deb 构建；上游的 `ci.yml`、`telegram-*.yml` 不再使用 |
| `docs/INSTALL.md` | 多一节 Debian 标准构建 |
| `debian/gxde/profile` | 系统默认的 fcitx5 输入法列表（新用户免「一键设置」） |
| `wowtype-data-wanxiang` 包 | 万象词库 + `/etc/xdg/fcitx5/conf/wowtype.conf`，默认词库用万象 |
| `.gitignore` | 忽略构建产物 |

## 为什么用 fork 提交而不是 debian/patches

`debian/source/format` 是 `3.0 (quilt)`，技术上可以放 quilt patch；但 GXDE 的改动大多不是
「给上游源码打补丁」：`debian/` 打包、CI、系统默认 profile/config 都是 fork 自己的文件，拆成
「上游源码 + patch」反而两套地方要维护；而 `scripts/package-deb.sh`、Arch/RPM 这些打包路径
根本不经过 dpkg 的 patch 机制，走那些路径时补丁就丢了。所以 GXDE 的改动都做成 fork 上的普通提交，
合并上游 tag 时 Git 会保留；上游改到同一处时会以冲突形式冒出来，按下面的清单处理。

从 0.7.18-1 起用 Debian revision 区分 GXDE 自己的重建（上游版本号部分不变）；二进制构建仍是
`dpkg-buildpackage -b`，不需要 orig tarball。

## 跟随上游版本

```bash
git fetch upstream --tags        # upstream = https://github.com/Gloridust/WowType
git merge vX.Y.Z
```

- 冲突只该出现在 GXDE 自维护的文件（`debian/`、`.github/workflows/`、`docs/INSTALL.md`、
  `scripts/package-deb.sh` 里的 postinst 副本）。`settings/wowtype-config` 里的 GXDE 改动
  （见下面几节）也可能和上游撞上，冲突时两边的意图都要保住；其他源码文件冲突说明上游动到了
  补丁附近，需要人工看一遍再合。
- `.github/workflows/ci.yml` 保持删除（GXDE 用 `program-builder.yml`）。
- 在 `debian/changelog` 最上面加新版本条目，作者写 `shenmo <shenmo@spark-app.store>`；
  上游版本号部分要和 `core/Cargo.toml`、`sync/`、`voice/`、`voice-daemon/`、
  `fcitx5-addon/CMakeLists.txt` 一致，GXDE 自己的重建用 `-1`、`-2` 这样的 revision
  （例如 `0.7.18-1`）。
- 验证：

  ```bash
  python3 scripts/test-config-contract.py
  python3 scripts/test-shift-config.py
  python3 settings/wowtype-config --self-test
  ```

- 打 tag（轻量 tag，名字和 changelog 版本一致，比如 `0.7.18-1`）并推送，触发 GXDE 打包 CI。

## 装完默认就在输入法列表里

- 包里的 [`debian/gxde/profile`](../debian/gxde/profile) 装到 `/etc/xdg/fcitx5/profile`。
  fcitx5 的 profile 走 `PkgConfig` 查找：用户没有 `~/.config/fcitx5/profile` 时读
  `XDG_CONFIG_DIRS`（默认 `/etc/xdg`）下 fcitx5 的那份，所以新用户（GXDE 预装、全新安装）直接就有
  `keyboard-us + pinyin + wowtype`，`DefaultIM=wowtype`。列表里留着 pinyin，是因为 GXDE 的 ISO
  会装 fcitx5-chinese-addons，只用 `keyboard-us + wowtype` 会把发行版默认的中文输入法挤掉；
  没装对应引擎时 fcitx5 会把该项去掉。
- `gxde-iso-builder` 只负责装 `fcitx5`、`fcitx5-chinese-addons`、`wowtype` 这些包，不写任何 fcitx5
  profile；`/usr/share/fcitx5/default/zh_CN`（fcitx5-data 的默认输入法）不能由 wowtype 覆盖
  （会文件冲突），所以系统默认 profile 只能放在这里，或者在 ISO 里另做。
- 用户已经有自己的 profile 时不覆盖，保持原样；装完的通知（`postinst` 里的 `--notify-setup`）
  照旧提示去点「一键设置」。fcitx5 正在跑时不能直接改 profile（它退出时会写回），所以不做静默追加。
- 校验：`dpkg-deb -c wowtype_*.deb | grep xdg/fcitx5/profile`；新建一个没有 `~/.config/fcitx5`
  的用户登录，`fcitx5-remote -n` 应该是 wowtype，`~/.config/fcitx5/profile` 里能看到 wowtype。

## 默认词库：万象拼音

- 单独的二进制包 `wowtype-data-wanxiang`（`debian/control` 里第二个 stanza），数据由
  `scripts/make-wanxiang.sh` 在构建时生成到 `dist/wanxiang/`，装到
  `/usr/share/wowtype/dicts/wanxiang/`；主包 `Recommends` 它，apt 默认会一起装。
- 默认值靠包里的 `/etc/xdg/fcitx5/conf/wowtype.conf`
  （[`debian/gxde/wanxiang.conf`](../debian/gxde/wanxiang.conf)）：`Lexicon=/usr/share/wowtype/dicts/wanxiang/lexicon.tsv`。
  fcitx5 和 `wowtype-config` 都按「用户配置在就用用户的，没有才读系统这份」处理，所以：
  - 新用户 / 没有 `~/.config/fcitx5/conf/wowtype.conf` 的用户 → 默认用万象；
  - 已经有配置的用户 → 保持原来的选择（升级不强制切）；
  - 在设置里切「雾凇」写空的 `Lexicon`，切「万象」写回系统路径，随时能来回切。
- `settings/wowtype-config` 里为此加的三处（都在 `# GXDE` 注释附近）：
  `system_config_file()` + `read_config()` 的系统回退、`active_lexicon()` 认系统万象路径、
  `wanxiang_lexicon_path()`（切万象时优先用户目录、其次系统目录）。上游改了这几处要重新对一遍。
- 校验：`dpkg-deb -c wowtype-data-wanxiang_*.deb`；在没配置过的用户下
  `wowtype-config --diagnostics` 里「词库」应为「万象」。
