# Sunshine "sem eco"

Fork of [LizardByte/Sunshine](https://github.com/LizardByte/Sunshine) v2026.914.233613 (GPL-3.0).

Adds one option to `sunshine.conf` (Windows only):

    audio_exclude_process = Discord.exe

Sunshine then captures all system audio **except** that process tree (Windows process
loopback, the same API OBS uses for application audio capture, Windows 10 2004+).
If the process is not running or the API fails, capture falls back to the normal behaviour.
The process is re-checked every 3 s, so starting/restarting Discord mid-stream is handled.

Change: `src/platform/windows/audio.cpp`, `src/config.{h,cpp}`.
