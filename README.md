# Workspace Tabs

**[Download Windows installer · x64](https://github.com/Leks2000/workspace-tabs/releases/download/v0.2.0/Workspace-Tabs-0.2.0-OBS31-33-x64.msi)** · [Source code for 0.2.0](https://github.com/Leks2000/workspace-tabs/releases/download/v0.2.0/Workspace-Tabs-0.2.0-source.zip) · [SHA-256](https://github.com/Leks2000/workspace-tabs/releases/download/v0.2.0/SHA256SUMS.txt)

Beta by [Leks2000](https://github.com/Leks2000) for Windows x64. This is the release repository. Use the linked source archive for the plugin and build scripts. The automatic GitHub source archives contain only this release page.

## Быстрый старт

Закройте OBS, запустите [установщик](https://github.com/Leks2000/workspace-tabs/releases/download/v0.2.0/Workspace-Tabs-0.2.0-OBS31-33-x64.msi) и снова откройте OBS. Поддерживаются обычные установки OBS Studio 31, 32 и 33 для Windows x64. Установщик без цифровой подписи. Перед тестированием сохраните свои настройки.

Плюс создаёт вкладку, двойной щелчок меняет её название, замок закрепляет раскладку. Стрелка ↗ открывает второе окно. Кнопки в нём управляют той же записью и трансляцией. Веб-панели и сторонние плагины могут отображаться некорректно.

## Overview
Workspace Tabs is an independent Windows x64 plugin for OBS Studio 31–33. Save multiple dock layouts, switch between them, and move a workspace to another window. All windows control the same OBS session. Switching tabs leaves the current scene collection and profile in place.

## Install

1. Close OBS Studio. Back up your layout and settings before testing a beta.
2. Download the MSI from Releases and run it. The installer targets regular Windows installations and requires administrator permission. The package is unsigned.
3. Start OBS normally with third-party plugins enabled. The first tab captures your existing layout. Double-click to rename it. The tab controls currently use Russian labels.

Use **+** or Ctrl+T to duplicate a workspace, Ctrl+Tab to switch, and the padlock to lock the layout. Drag a tab out or select ↗ to detach it. Close that window to bring the tab back.

Uninstall through Windows Settings → Apps → Installed apps. Your layout file stays in the OBS configuration directory under `plugin_config/workspace-tabs/workspaces.json`. Remove that file with OBS closed to reset saved tabs.

## Limitations

Detached windows show scaled, interactive Qt mirrors running at about 15 fps. Controls affect the live OBS session, including recording and streaming. Browser docks, GPU-rendered content, third-party panels, popups and keyboard input may not work correctly. Check your setup before going live. The plugin adds application shortcuts and adjusts OBS styling.

## Build from source

Use the x64 C++ toolchain in Visual Studio 18 Community with a Windows SDK. The compiler path is set in Build.cmd.
Extract the include and lib folders of [Qt 6.6.3 from obs-deps](https://github.com/obsproject/obs-deps/releases/download/2024-09-12/windows-deps-qt6-2024-09-12-x64.zip) into build/qt31. Use this baseline for all three major versions. Run `Build.cmd package` from the repository root.
To make the MSI, extract [WiX 3.14 binaries](https://github.com/wixtoolset/wix3/releases/tag/wix3141rtm) into build/wix, install Python 3 and Pillow, and run `installer\package.cmd` on Windows with Segoe UI installed. Output goes to dist.

## License and credits

GNU GPL version 2 or later. See COPYING. Inspired by [jrDockie](https://github.com/dcmouser/obsPlugins/tree/main/jr/jrdockie). Unaffiliated with the OBS Project. Most of the implementation, installer and automated checks were generated with OpenAI Codex.
