# seen/audio

A float audio mixer on an SDL3 playback stream, and a WAV decoder (8-bit and
16-bit PCM to float samples). `mixBlock()` mixes without a device, so mixing
runs and is tested offline; `init()` opens the default playback device and
`update()` keeps a short, bounded amount of audio queued on it.

Depends on `seen/sdl3`. Requests `ffi`, `file` (WAV loading) and `unsafe`.
Tests run with `SDL_AUDIODRIVER=dummy`.

## Measured HRIR (0.1.2)

`spatialHrirLoad(path)` / `spatialHrirParse(bytes)` read a measured HRIR set in
the SHR1 format (`u32 magic "SHR1"`, `sampleRate`, `tapCount`, `directionCount`,
then per direction `azimuthDeg f32`, `elevationDeg f32`, left taps, right taps;
azimuth 0 = ahead, +90 = right, elevation +90 = up). `AudioMixer.loadHrir(path)`
switches placed voices from the round-head model (Brown-Duda) to convolution
with the nearest measured direction (distance loudness, air/wall low-pass and
room feed unchanged); `clearHrir()` returns to the round head. No measured set
is bundled; the game ships one.
