# Leonida Test Lab 3.2 preview (Linux)

A preview for testing. It isn't finished. Its numbers can't be compared with the finished version.

**[Download](https://github.com/SuperPlasmaPanda/leonida-test-lab-preview/raw/main/leonida-test-lab-3.2.0-preview-linux-x64.tar.gz)** (56 MB, 64-bit Linux). Nothing else to install.

## How to start

1. Unpack it into its own folder, not over a Test Lab you already use.
2. Open `leonida-test-lab` in that folder. If a double-click does nothing: right-click > Properties > allow it to run as a program.
3. Pick the folder of your game. You need your own copy.
4. Add a build made for Linux, such as nativ64. Windows builds don't run on Linux.
5. Run one benchmark, then try Play.

Recorded videos (H.264 and VP9) play without installing anything: a small FFmpeg comes with the Test Lab.

## Something wrong?

Press the bug button at the top right of the window, write what happened and press Send.
**Reports are public**, on the Test Lab's GitHub page. They hold what you write, the logs, and what your graphics card and its driver can do. Your name, PC name and folders are taken out.

Nothing is sent by itself. Newer AMD cards and Intel cards haven't been tried yet, so reports from those help most.

## Check the download

SHA-256: `6a567b058506aba9c9c5120bd5f18a77b3f3212f6fab27dd094462a0db3f24a1`

## FFmpeg

The Test Lab uses code of [FFmpeg](https://ffmpeg.org), licensed under the [LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). FFmpeg belongs to its makers. Its unchanged source is [here](https://github.com/SuperPlasmaPanda/leonida-test-lab-preview/raw/main/ffmpeg-9.1.tar.xz), and `ffmpeg-build.sh` shows how it was built. You don't need either of them to use the Test Lab.
