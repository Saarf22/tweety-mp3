# Third-party components in Tweety MP3 1.0

The installer runs the media tools locally as separate processes. The [release assets](https://github.com/Saarf22/tweety-mp3/releases/tag/v1.0.0) include the third-party notices, source materials, and build references in `Third-party-sources-1.0.zip`.

- [yt-dlp 2026.12.12](https://github.com/yt-dlp/yt-dlp/tree/2026.12.12) and its [licensing notes](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/README.md#licensing). See also [yt-dlp EJS](https://github.com/yt-dlp/ejs).
- The Android binaries come from [youtubedl-android 0.18.1](https://github.com/yausername/youtubedl-android/tree/0.18.1) and the [library and FFmpeg Android archives](https://repo.maven.apache.org/maven2/io/github/junkfood02/youtubedl-android/). The bundled tools are repackaged for Android ARM64. The upstream license is included in the source materials.
- [FFmpeg 7.1.1](https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz) reports GPL version 3 or later. The source bundle includes the upstream archive, the configuration reported by the executable, the Android supplier's build notes, and [Termux recipes and patches for 7.1.1](https://github.com/termux/termux-packages/tree/de5f604e60ba4a9d0d989c8d56e0c307fe6e3a0c/packages/ffmpeg). The recipe snapshot is a build reference, not a verified bit-for-bit rebuild of the supplier's binaries. See [Termux build scripts and dependency sources](https://github.com/termux/termux-packages/tree/de5f604e60ba4a9d0d989c8d56e0c307fe6e3a0c/packages).
- [Python 3.12 license](https://docs.python.org/3.12/license.html) and [CPython sources](https://github.com/python/cpython/tree/3.12).
- [QuickJS source and license](https://bellard.org/quickjs/).

The individual components retain their respective licenses. The checksums in the source bundle identify the input artifacts.
