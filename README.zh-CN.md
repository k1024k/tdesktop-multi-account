# tdesktop-multi-account

[English](README.md) | 简体中文

基于 [Telegram Desktop](https://github.com/telegramdesktop/tdesktop) 官方原生客户端源码的非官方 patch 项目。

**唯一的功能改动是解除客户端的多账号数量限制**：原版普通账号最多添加 3 个账号、Premium 最多添加 6 个账号；本 patch 去掉了这个限制，普通账号也可以继续添加，总上限为 50 个。除此之外，界面、功能、协议和日常行为都保持官方原生客户端的样子，没有添加其他功能。

## 下载（Download）

预编译好的便携版发布在仓库的 GitHub Releases 页面：

1. 从 Releases 下载最新的 `tdesktop-multi-account-win64-*.zip`
2. 解压到任意可写目录
3. 运行解压后的 `Telegram/Telegram.exe`

便携目录会把 `tdata/`、日志和缓存保存在 `Telegram.exe` 同级目录，不会写入 AppData 或注册表。如果你已有 `tdata` 文件夹，在启动前把它放到 `Telegram.exe` 旁边即可。

## Patch

patch 基于官方 Telegram Desktop 的 **v7.6.0** tag（当前仓库基线：`v7.6.0`）。

```bash
git clone https://github.com/telegramdesktop/tdesktop.git tdesktop
git clone https://github.com/k1024k/tdesktop-multi-account.git tdesktop-multi-account
cd tdesktop
git checkout v7.6.0
git submodule update --init --recursive

git apply ../tdesktop-multi-account/patches/multi-account-limit.patch

# 可选：把 Windows 构建依赖放到仓库内
git apply ../tdesktop-multi-account/patches/local-deps-path.patch
git -C cmake apply ../../tdesktop-multi-account/patches/cmake-local-deps-path.patch
```

patch 文件说明：

- `patches/multi-account-limit.patch`：移除 3/6 个账号限制（总上限改为 50），并设置 `Telegram/cmake/telegram_options.cmake` 中的默认 API ID/HASH
- `patches/local-deps-path.patch`：可选，把根仓库的 CMake/准备脚本依赖路径改为仓库内路径
- `patches/cmake-local-deps-path.patch`：可选，`cmake` 子模块里对应的依赖路径调整，需要在 `cmake/` 目录内应用

## GitHub Actions 自动发布

仓库包含 `.github/workflows/release.yml`，在 GitHub 托管的 Windows runner 上自动编译并发布 Windows x64 便携版：

- `workflow_dispatch`：手动构建指定官方 tag（留空则使用上游最新 tag），并上传或替换 Release 资产
- 推送 `v*` tag：自动构建该 tag 并发布 Release
- 每日定时检查：获取官方最新 Telegram Desktop tag，如果本仓库还没有对应 Release，则自动构建发布

工作流会检出目标 tag 的官方源码，应用 `patches/multi-account-limit.patch`，借助 Actions 缓存准备 Windows 构建依赖，以关闭 LTO 的 Release 配置编译，按下文便携版目录结构打包，并上传 `tdesktop-multi-account-win64-<tag>.zip` 到 GitHub Releases。CI 使用上游的 `Libraries/`、`ThirdParty/` 同级目录布局，因此不会应用可选的 local-deps-path patch。首次运行需要从源码编译全部依赖，可能耗时数小时；后续运行会复用依赖缓存。

## 与官方客户端的差异

- **多账号限制**：只移除客户端的添加账号数量限制，不再区分普通账号和 Premium 的 3/6 个上限；所有账号统一最多可添加 50 个（在 `Telegram/SourceFiles/main/main_domain.h` 中通过 `kMaxAccountsLimit` 调整）
- 除了上述限制的解除以及对应的账号列表/存储校验调整外，没有修改聊天、消息、登录、加密、网络协议或 UI 功能

账号上限相关文件：

- `Telegram/SourceFiles/main/main_domain.h`
- `Telegram/SourceFiles/main/main_domain.cpp`
- `Telegram/SourceFiles/storage/storage_domain.cpp`
- `Telegram/SourceFiles/settings/sections/settings_information.cpp`
- `Telegram/SourceFiles/tgw/tgw_storage.cpp`

## 从源码构建（可选，高级）

把 patch 应用到官方源码树后，按上游文档 `docs/building-win.md`、`docs/building-mac.md`、`docs/building-linux.md` 构建即可。

Windows 64 位 Debug 构建示例：

```bash
# 仅当应用了可选的 local-deps-path patch 时需要
python Telegram/build/prepare/prepare.py

python Telegram/configure.py -G "Ninja Multi-Config" \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_MSVC_DEBUG_INFORMATION_FORMAT=Embedded

cmake --build out --config Debug --target Telegram
```

生成的可执行文件位于 `out/Debug/Telegram.exe`。

### Releases 使用的便携版目录

```text
Telegram/
├── Telegram.exe
├── modules/
│   └── x64/
│       ├── TelegramWidgetHelper.exe
│       └── d3d/
│           └── d3dcompiler_47.dll
└── tdata/
```

运行时工作目录就是 `Telegram.exe` 所在目录，因此 `tdata/`、日志和缓存都会保存在这个目录里。

## 版本号

本项目版本号跟随官方 Telegram Desktop 的发布版本：

- patch 仓库的 tag 和 GitHub Releases 直接使用对应的官方基线 tag，例如 `v7.6.0`
- Release 资产命名为 `tdesktop-multi-account-win64-v7.6.0.zip`
- 升级到新的官方版本时，更新 README 里的基线 tag、基于新 tag 重新生成 patch，并用相同 tag 发布 Release；推送该 tag 或运行 Release 工作流即可自动编译并发布便携包

## 更新策略

本项目只关注官方正式发布的大版本（例如 `v7.5.0`、`v7.6.0` 这类 tag），不跟随 `origin/dev` 的日常小提交。升级时以官方 tag 为基线，重新应用 patch 并同步子模块和依赖。

## 免责声明

本项目仅用于学习、研究和本地测试。绕过客户端付费功能限制可能违反 Telegram 的服务条款及相关使用规则，可能导致账号受到限制或封禁；请勿将其用于商业分发、批量注册/养号、垃圾信息或其他滥用行为。使用本项目产生的任何风险由使用者自行承担。

## 许可证

本项目基于 Telegram Desktop 源码修改，遵循上游的 **GPLv3（含 OpenSSL 例外）** 许可证，详见仓库根目录的 `LICENSE` 和 `LEGAL` 文件。上游代码版权归 Telegram Desktop 及其贡献者所有。

## Telegram 频道

- [t.me/telehubbbb](https://t.me/telehubbbb)
