# GXDE fork 维护说明

本仓库是 [Gloridust/WowType](https://github.com/Gloridust/WowType) 的 GXDE 分支：
上游源码按 tag 合并进来，`main` 上只额外带 GXDE 自己的打包和少量行为调整。

## GXDE 自己的改动

| 位置 | 内容 |
|---|---|
| `debian/` | Debian 标准打包（`dpkg-buildpackage`），产物与 `scripts/package-deb.sh` 等价 |
| `.github/workflows/program-builder.yml` | 走 GXDE 的 building-deb 构建；上游的 `ci.yml`、`telegram-*.yml` 不再使用 |
| `settings/wowtype-config` | `gxde_keeps_qt_im_module` / `qt_im_module_hint_needed`：GXDE 必须保留 `QT_IM_MODULE`，不显示上游那条「去掉 QT_IM_MODULE」的提示 |
| `docs/INSTALL.md` | 多一节 Debian 标准构建 |
| `.gitignore` | 忽略构建产物 |

## 为什么不用 debian/patches

`debian/source/format` 是 `3.0 (native)`，quilt patch 用不上；而且 `scripts/package-deb.sh`、
Arch/RPM 这些打包路径根本不经过 dpkg 的 patch 机制。GXDE 的改动就是 fork 上的普通提交，
合并上游 tag 时 Git 会保留；上游改到同一处时会以冲突形式冒出来，按下面的清单处理。

## 跟随上游版本

```bash
git fetch upstream --tags        # upstream = https://github.com/Gloridust/WowType
git merge vX.Y.Z
```

- 冲突只该出现在 GXDE 自维护的文件（`debian/`、`.github/workflows/`、`docs/INSTALL.md`、
  `scripts/package-deb.sh` 里的 postinst 副本）。源码文件冲突说明上游改到了 GXDE 补丁附近，
  需要人工看一遍再合。
- `.github/workflows/ci.yml` 保持删除（GXDE 用 `program-builder.yml`）。
- 在 `debian/changelog` 最上面加新版本条目，作者写 `shenmo <shenmo@spark-app.store>`，
  版本号与 `core/Cargo.toml`、`sync/`、`voice/`、`voice-daemon/`、`fcitx5-addon/CMakeLists.txt`
  保持一致。
- 验证：

  ```bash
  python3 scripts/test-config-contract.py
  python3 scripts/test-shift-config.py
  python3 settings/wowtype-config --self-test
  ```

- 打 tag（轻量 tag，名字不带 `v`，和 `0.7.16`、`0.7.18` 一致）并推送，触发 GXDE 打包 CI。

## QT_IM_MODULE 提示（GXDE 补丁）

- GXDE 的 `/etc/profile.d/im-config_wayland.sh` 经 im-config 给会话导出 `QT_IM_MODULE=fcitx`；
  去掉后 XWayland 应用（WPS 等）不能输中文，所以这个变量必须留着。
- 上游 0.7.17 加的提示只在「KDE 桌面 + kwinrc 的 `[Wayland] InputMethod` 是 fcitx」时出现，
  GXDE（`XDG_CURRENT_DESKTOP=GXDE`）本来就不会显示。
- `gxde_keeps_qt_im_module()` 按 `/etc/os-release` 的 `ID=GXDE` 再兜一层：GXDE 上不管桌面是什么，
  `qt_im_module_hint_needed()` 都返回 False，提示（`--setup` 的输出、诊断信息、设置第一页的提示行）
  都不会自动出现。
- 上游以后如果改了这段判断，合并时保住 `qt_im_module_hint_needed` 的调用点（或把这段判断挪到
  新的入口），并在 `settings/wowtype-config --self-test` 里重新过一遍 `gxde=True` 的断言。
