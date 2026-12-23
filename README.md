# tdesktop-multi-account

English | [简体中文](README.zh-CN.md)

An unofficial patch project based on the official [Telegram Desktop](https://github.com/telegramdesktop/tdesktop) native client source code.

**The only functional change is removing the client-side multi-account limit**: the official client allows up to 3 accounts for regular users and up to 6 accounts for Premium users; this patch removes that restriction so regular accounts can keep adding accounts as well, with a total cap of 50 accounts. Apart from that, the UI, features, protocol behavior and daily usage stay the same as the official native client, with no other features added.

## Download

Ready-to-use portable builds are published on the repository's GitHub Releases page.

1. Download the latest `tdesktop-multi-account-win64-*.zip` from Releases.
2. Extract it to any writable folder.
3. Run `Telegram.exe` inside the extracted `Telegram/` folder.

The portable folder keeps `tdata/`, logs and caches next to `Telegram.exe`, so nothing is written to AppData or the registry. If you already have a `tdata` folder, put it next to `Telegram.exe` before launching.

## Patch

The patches are based on the official Telegram Desktop tag **v7.5.4** (current repository baseline: `v7.5.4`).

```bash
git clone https://github.com/telegramdesktop/tdesktop.git tdesktop
git clone https://github.com/k1024k/tdesktop-multi-account.git tdesktop-multi-account
cd tdesktop
git checkout v7.5.4
git submodule update --init --recursive

git apply ../tdesktop-multi-account/patches/multi-account-limit.patch

# Optional: keep Windows build dependencies inside the repository
git apply ../tdesktop-multi-account/patches/local-deps-path.patch
git -C cmake apply ../../tdesktop-multi-account/patches/cmake-local-deps-path.patch
```

Patch contents:

- `patches/multi-account-limit.patch`: removes the 3/6 account limit (cap set to 50) and sets the default API ID/HASH in `Telegram/cmake/telegram_options.cmake`.
- `patches/local-deps-path.patch`: optional, updates root CMake/prepare script paths for repository-local dependencies.
- `patches/cmake-local-deps-path.patch`: optional, the matching path changes for the `cmake` submodule; apply it inside the `cmake/` directory.

## Automated releases (GitHub Actions)

The repository includes `.github/workflows/release.yml`, which builds and publishes the Windows x64 portable release on GitHub-hosted runners:

- `workflow_dispatch`: build a specific official tag (empty input uses the latest upstream tag) and upload or replace the Release asset.
- `push` of a `v*` tag: build that tag and publish its Release.
- Daily schedule: check the latest official Telegram Desktop tag and build it if this repository has no Release for it yet.

The workflow checks out the official source at the target tag, applies `patches/multi-account-limit.patch`, prepares the Windows dependencies with Actions cache, builds the Release configuration without LTO, packages the portable layout described below, and uploads `tdesktop-multi-account-win64-<tag>.zip` to GitHub Releases. The optional local dependency path patches are not applied in CI because the workflow uses the upstream sibling `Libraries/` and `ThirdParty/` layout. The first run builds dependencies from source and can take several hours; later runs reuse the dependency cache.

## Differences from the official client

- **Multi-account limit**: the client-side 3-account / 6-account-Premium cap is removed; all accounts can add up to 50 accounts in total (adjustable via `kMaxAccountsLimit` in `Telegram/SourceFiles/main/main_domain.h`).
- Apart from removing this limit and adjusting the related account list/storage checks, no changes were made to chats, messages, login, encryption, network protocol or UI features.

Account limit related files:

- `Telegram/SourceFiles/main/main_domain.h`
- `Telegram/SourceFiles/main/main_domain.cpp`
- `Telegram/SourceFiles/storage/storage_domain.cpp`
- `Telegram/SourceFiles/settings/sections/settings_information.cpp`
- `Telegram/SourceFiles/tgw/tgw_storage.cpp`

## Build from source (optional, advanced)

After applying the patches to the official source tree, follow the upstream build docs `docs/building-win.md`, `docs/building-mac.md` and `docs/building-linux.md`.

For a Windows 64-bit Debug build, an example sequence is:

```bash
# only if the optional local-deps-path patches were applied
python Telegram/build/prepare/prepare.py

python Telegram/configure.py -G "Ninja Multi-Config" \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_MSVC_DEBUG_INFORMATION_FORMAT=Embedded

cmake --build out --config Debug --target Telegram
```

The executable is generated at `out/Debug/Telegram.exe`.

### Portable layout used by Releases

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

At runtime the working directory is the directory containing `Telegram.exe`, so `tdata/`, logs and caches are all stored in that folder.

## Versioning

This project mirrors the official Telegram Desktop release version:

- Patch repository tags and GitHub Releases use the same tag as the official baseline, for example `v7.5.4`.
- Release assets follow `tdesktop-multi-account-win64-v7.5.4.zip`.
- When the patch is updated for a new official release, update the baseline tag in this README, regenerate the patches against that tag, and publish a release with the same tag. Pushing the tag or running the Release workflow builds and publishes the portable zip automatically.

## Update policy

This project only tracks official major releases (tags such as `v7.5.0` and `v7.6.0`) and does not follow daily small commits on `origin/dev`. When updating, use the official tag as the base, re-apply the patch and sync submodules and dependencies.

## Disclaimer

This project is for learning, research and local testing only. Bypassing client-side paid feature limits may violate Telegram's Terms of Service and related usage rules and may lead to account restrictions or bans. Do not use it for commercial distribution, bulk account registration/farming, spam or other abuse. Any risk from using this project is solely your own responsibility.

## License

This project is modified from the Telegram Desktop source code and follows the upstream **GPLv3 (with OpenSSL exception)** license. See the `LICENSE` and `LEGAL` files in the repository root. Upstream code copyright belongs to Telegram Desktop and its contributors.

## Telegram Channel

- [t.me/telehubbbb](https://t.me/telehubbbb)
