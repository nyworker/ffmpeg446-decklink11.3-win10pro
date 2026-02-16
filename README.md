# Building FFmpeg 4.4.6 with DeckLink, SRT, and RIST on Windows

## Prerequisites

- Windows 10 x86_64
- `curl` available (Git Bash or similar)
- `Blackmagic_DeckLink_SDK_11.3.zip` (must contain `Win/include/` with `.idl` files)
- `ffmpeg-4.4.6.tar.xz`

## Step 1: Install MSYS2

Download and run the installer silently:

```
curl -L -o msys2-installer.exe "https://github.com/msys2/msys2-installer/releases/download/2024-12-08/msys2-x86_64-20241208.exe"
msys2-installer.exe install --root C:\msys64 --confirm-command
```

### Configure proxy (if behind a proxy)

Create `C:\msys64\etc\profile.d\proxy.sh`:

```bash
export http_proxy=http://<PROXY_HOST>:<PORT>
export https_proxy=http://<PROXY_HOST>:<PORT>
export HTTP_PROXY=http://<PROXY_HOST>:<PORT>
export HTTPS_PROXY=http://<PROXY_HOST>:<PORT>
```

## Step 2: Install build toolchain and dependencies

Run all commands from MSYS2 bash (`C:\msys64\usr\bin\bash.exe -lc '...'`):

```bash
pacman -Syu --noconfirm
# Shell may close after core update — reopen and continue:
pacman -Su --noconfirm
pacman -S --needed --noconfirm \
  mingw-w64-x86_64-toolchain \
  mingw-w64-x86_64-nasm \
  mingw-w64-x86_64-yasm \
  mingw-w64-x86_64-pkg-config \
  make \
  diffutils \
  unzip \
  p7zip \
  mingw-w64-x86_64-srt \
  mingw-w64-x86_64-librist
```

## Step 3: Extract sources

```bash
cd /c/Users/admin/Downloads/ffmpeg-dklk11
tar xf ffmpeg-4.4.6.tar.xz
```

Extract the DeckLink SDK (PowerShell handles this zip better than MSYS2 unzip):

```
powershell -Command "Expand-Archive -Path 'Blackmagic_DeckLink_SDK_11.3.zip' -DestinationPath '.' -Force"
```

Verify `Blackmagic DeckLink SDK 11.3/Win/include/DeckLinkAPI.idl` exists.

## Step 4: Generate DeckLink headers from IDL

FFmpeg expects `DeckLinkAPI.h` and `DeckLinkAPI_i.c`, but the Windows SDK ships `.idl` files. Use `widl` (included in the MinGW toolchain) to generate them:

```bash
export PATH="/mingw64/bin:$PATH"
SDK="Blackmagic DeckLink SDK 11.3/Win/include"
OUTDIR="decklink-headers"
mkdir -p "$OUTDIR"

cd "$SDK"
widl -h -o "../../$OUTDIR/DeckLinkAPI.h" DeckLinkAPI.idl
widl -u -o "../../$OUTDIR/DeckLinkAPI_i.c" DeckLinkAPI.idl
cp DeckLinkAPIVersion.h "../../$OUTDIR/"
cd ../..
```

This produces:
- `decklink-headers/DeckLinkAPI.h` (~19,000 lines)
- `decklink-headers/DeckLinkAPI_i.c` (~161 lines, COM GUIDs)
- `decklink-headers/DeckLinkAPIVersion.h` (version 0x0b030000 = 11.3)

## Step 5: Configure FFmpeg

```bash
export PATH="/mingw64/bin:$PATH"
cd ffmpeg-4.4.6

./configure \
  --prefix=/usr/local \
  --enable-gpl \
  --enable-nonfree \
  --enable-decklink \
  --enable-libsrt \
  --enable-librist \
  --extra-cflags="-I/c/Users/admin/Downloads/ffmpeg-dklk11/decklink-headers" \
  --extra-ldflags="-L/mingw64/lib"
```

Verify the output shows:
- `decklink` under "Enabled indevs" and "Enabled outdevs"
- License: `nonfree and unredistributable`

## Step 6: Build and install

```bash
make -j$(nproc)
make install
```

Build takes ~5-10 minutes. Binaries install to `/usr/local/bin/` (`C:\msys64\usr\local\bin\`).

## Step 7: Create standalone distribution

Copy `ffmpeg.exe`, `ffprobe.exe`, and all required MinGW DLLs to one folder:

```bash
DEST="ffmpeg-standalone"
mkdir -p "$DEST"
cp /usr/local/bin/ffmpeg.exe /usr/local/bin/ffprobe.exe "$DEST/"

for dll in \
  libbz2-1.dll \
  libcjson-1.dll \
  libcrypto-3-x64.dll \
  libgcc_s_seh-1.dll \
  libiconv-2.dll \
  liblzma-5.dll \
  libmbedcrypto-16.dll \
  librist.dll \
  libsrt.dll \
  libstdc++-6.dll \
  libwinpthread-1.dll \
  zlib1.dll; do
  cp "/mingw64/bin/$dll" "$DEST/"
done
```

> **Tip:** If DLL versions change after a pacman update, re-run `ldd /usr/local/bin/ffmpeg.exe | grep mingw64` to get the current list.

## Verification

```bash
ffmpeg -version                        # Should show 4.4.6
ffmpeg -protocols 2>&1 | grep srt      # Should list srt
ffmpeg -protocols 2>&1 | grep rist     # Should list rist
ffmpeg -devices 2>&1 | grep decklink   # Should show "DE decklink"
```

## Library versions (as built)

| Component | Version |
|-----------|---------|
| FFmpeg | 4.4.6 |
| GCC | 15.2.0 (MSYS2 MinGW-w64) |
| libsrt | 1.5.4 |
| librist | 0.2.11 |
| DeckLink SDK | 11.3 |

## Notes

- DeckLink SDK >= 10.10 is required by FFmpeg 4.4.x (`BLACKMAGIC_DECKLINK_API_VERSION >= 0x0a0a0000`).
- The standalone folder (~54 MB, ~23 MB zipped) runs on any Windows x86_64 machine without MSYS2 installed.
- The `--enable-nonfree` flag makes the binary non-redistributable under GPL due to DeckLink.
