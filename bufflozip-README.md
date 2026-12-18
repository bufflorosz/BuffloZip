# BuffloZip — Extract archives straight to saved path buttons

[English](#bufflozip--extract-archives-straight-to-saved-path-buttons) · [한국어](#한국어)

> A Linux archive manager that saves twenty extract folders as buttons, so archives open straight where you want them

BuffloZip is a Linux archive manager built to remove the repeated folder-picking step from extracting archives.
Opening a zip shows its file list right away, without an extra top-level folder, and nested files appear as an indented tree.
Select only the files you need and drag them into a file manager window to extract them there without overwrite prompts.
Up to twenty extract folders can be saved as buttons, and the first ten can be triggered with Ctrl+1 through Ctrl+0.
Each saved path can carry a command such as `deploy.sh`, `cargo run`, or `build-appimage.sh`, run from the built-in CLI in the extracted folder.
If a run script is missing from the folder, BuffloZip creates it from a built-in template and never overwrites an existing one.
Bookmarked folders also work as save targets when creating archives, so extracting and compressing stay in one window.
File association and AppImage packaging let it serve as the default archive app on Ubuntu and Arch-based systems.

## Features

- **Twenty extract paths**: save frequently used folders as 20 buttons in two rows of ten; the first ten work with Ctrl+1~0, the rest by click
- **Drag-and-drop extraction**: drag selected files into a file manager window to extract them there without overwrite prompts
- **Bookmark archive saving**: save new archives straight into bookmarked folders
- **Per-path run commands**: attach commands such as `deploy.sh`, `cargo run`, `./build-appimage.sh`, or `./build-appimage.sh --install-deps --install` to a path and run them in the built-in CLI right after extracting
- **Built-in script templates**: creates `build-appimage.sh`, `build-fast.sh`, or `deploy.sh` from a template when missing, and never overwrites an existing script
- **Inner-folder cargo runs**: if the extract path has no `Cargo.toml`, BuffloZip finds the inner project folder and runs there
- **New window closes the old one**: opening another archive closes existing BuffloZip windows so they do not pile up
- **Stays in front**: keeps the window on top until it receives focus, so it does not hide behind other windows
- **File association and AppImage**: can be the default archive app on Ubuntu and Arch-based systems
- **Multicore compression and extraction**, checkbox/range/rubber-band selection, and mouse back/forward buttons

## Installation

Build and install from source. Ubuntu and Arch-based systems are supported.

```bash
./build-appimage.sh --install-deps --install
```

If you download a built AppImage, make it executable and run it.

```bash
chmod +x BuffloZip.AppImage
./BuffloZip.AppImage
```

## Usage

1. Double-click an archive or open it with BuffloZip. The file list appears right away.
2. Click an extract-path button to extract straight into a saved folder. The first ten also work with Ctrl+1~0.
3. Right-click a path button to type a path directly or pick a folder to save.
4. Attach a run command to a path and it runs in the bottom CLI right after extraction.
5. Drag selected files into a file manager window to extract them there.
6. Drag files onto a bookmarked folder to save them as an archive in that folder.

---

## 한국어

# BuffloZip — 경로 버튼으로 바로 푸는 압축 프로그램

> 자주 푸는 폴더 20개를 버튼으로 저장해 두고, 압축 파일을 열자마자 원하는 곳에 바로 푸는 Linux 압축 프로그램

BuffloZip은 압축 파일을 풀 때마다 폴더를 다시 고르는 번거로움을 줄이려고 만든 Linux용 압축 프로그램입니다.
zip 파일을 열면 최상위 폴더를 거치지 않고 안의 파일 목록이 바로 나오며, 폴더 아래 파일은 들여쓰기 트리로 구분됩니다.
원하는 파일만 골라 파일 관리자 창으로 끌어다 놓으면 중복 여부를 묻지 않고 그 자리에 바로 풉니다.
자주 쓰는 풀기 경로를 20개까지 버튼으로 저장할 수 있고, 처음 10개는 Ctrl+1~0 단축키로 바로 풀 수 있습니다.
경로마다 `deploy.sh`, `cargo run`, `build-appimage.sh` 같은 실행 명령을 함께 저장해 두면, 푼 폴더에서 하단 CLI로 이어서 실행할 수 있습니다.
실행 스크립트가 폴더에 없으면 내장 템플릿으로 만들어 주고, 이미 있는 스크립트는 덮어쓰지 않습니다.
북마크한 폴더에 압축 파일을 저장하는 기능도 있어, 풀기와 압축하기를 한 화면에서 처리합니다.
파일 연결과 AppImage 실행을 지원해 Ubuntu와 Arch 계열에서 압축 파일 기본 프로그램으로 쓸 수 있습니다.

## 주요 기능

- **풀기 경로 20개**: 자주 쓰는 폴더를 버튼 20개(10개씩 2줄)로 저장. 처음 10개는 Ctrl+1~0, 11~20번은 클릭으로 바로 풀기
- **드래그앤드롭 풀기**: 원하는 파일만 골라 파일 관리자 창으로 끌어다 놓으면 중복 묻지 않고 바로 풀기
- **북마크 압축 저장**: 북마크한 폴더에 압축 파일을 바로 저장
- **경로별 실행 명령**: 풀기 경로마다 `deploy.sh`, `cargo run`, `./build-appimage.sh`, `./build-appimage.sh --install-deps --install` 같은 명령을 저장해 풀기 한 번에 CLI에서 실행
- **내장 스크립트 템플릿**: `build-appimage.sh`, `build-fast.sh`, `deploy.sh`가 없으면 내장 템플릿으로 생성, 있으면 그대로 유지
- **cargo 안쪽 폴더 실행**: 풀기 경로에 `Cargo.toml`이 없으면 안쪽 폴더를 찾아 그곳에서 실행
- **새 창 열면 기존 창 닫기**: 압축 파일을 새로 열면 기존 BuffloZip 창을 닫아 창이 쌓이지 않음
- **항상 맨 앞 표시**: 창이 뒤로 숨지 않게 포커스를 받을 때까지 맨 앞에 유지
- **파일 연결·AppImage**: Ubuntu·Arch에서 압축 파일 기본 프로그램으로 연결 가능
- **멀티코어 압축·풀기**, 체크박스·범위 선택·러버밴드 선택, 마우스 뒤로/앞으로 버튼 지원

## 설치 방법

소스를 받아 빌드·설치합니다. Ubuntu와 Arch 계열을 지원합니다.

```bash
./build-appimage.sh --install-deps --install
```

빌드된 AppImage를 받는 경우, 실행 권한을 주고 실행하면 됩니다.

```bash
chmod +x BuffloZip.AppImage
./BuffloZip.AppImage
```

## 사용법

1. 압축 파일을 더블클릭하거나 BuffloZip으로 엽니다. 파일 목록이 바로 나옵니다.
2. 풀기 경로 버튼을 눌러 저장해 둔 폴더에 바로 풉니다. 처음 10개는 Ctrl+1~0으로도 됩니다.
3. 경로 버튼을 우클릭하면 경로를 직접 입력하거나 폴더를 골라 저장할 수 있습니다.
4. 경로마다 실행 명령을 저장해 두면, 풀기가 끝난 뒤 그 명령이 하단 CLI에서 실행됩니다.
5. 원하는 파일만 골라 파일 관리자 창으로 끌어다 놓으면 그 자리에 바로 풀립니다.
6. 북마크 폴더에 파일을 끌어다 놓으면 그 폴더에 압축 파일로 저장됩니다.
