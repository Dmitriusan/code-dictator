# Changelog

All notable changes to Code Dictator will be documented in this file.

## [Unreleased]

## [1.1.33] - 2026-12-23

### Changed
- **The Marketplace name now says what the extension does: "Code Dictator: Voice Dictation for AI Coding".** The extension itself is the same as 1.1.32: the same code, settings and shortcuts.
- This changelog lists every change under the version that brought it. Everything since 1.1.14 used to stand under "Unreleased".
- Development dependencies refreshed (security advisories in build and test tools). The extension has no runtime dependencies.

## [1.1.32] - 2026-12-04

1.1.31 was tagged but never reached the Marketplace, so its fixes arrived with this version.

### Fixed
- **A repository can no longer send your dictation, or the API key of your custom endpoint, to a server of its choosing.** The custom endpoint (`customApiUrl`) was also read from workspace settings, so a project's `.vscode/settings.json` could set the provider to Custom with an address of its own, and your next dictation went there, with the API key you saved for your own endpoint. The endpoint is now read only from your user settings. If you had set it in a workspace's settings, or in the settings of a profile other than the default one, set it again in your user settings, or run **Code Dictator: Set API Key**.
- **A transcription that gets no answer now fails instead of waiting indefinitely.** When the connection stalled, or a custom endpoint took the upload and never replied, "Transcribing..." could stay up for minutes or for good, and Escape, the only way out, threw the recording away. A recording sent to speech-to-text in one piece now fails after a minute plus 3 seconds per second of audio, like any other failed transcription: the recording is kept, and **Retry** sends it again. **Code Dictator: Transcribe Audio File** gets the same limit, and Escape now cancels it too.
- **Diagnostic logging no longer copies your transcriptions into the log.** With `diagnosticLogging` on, the Code Dictator output channel, which VS Code also keeps in its log files, held the full text of every transcription and of the AI cleanup's input and output, although the setting is meant for recording trouble and its log is what you would paste into a bug report. It now gives their length in characters. (With transcribing while speaking on, the log still shows the three words on either side of each join.)
- **Silence auto-stop on Linux: a recording that is cancelled or cut short no longer keeps its file open.** With `recording.silenceTimeout` set, `parecord` and `arecord` stream the audio to Code Dictator, which writes it to a temp file. When the recording was cancelled with Escape or the recorder quit on its own, the file was deleted but stayed open, holding a file handle and the recording's disk space until VS Code closed. A write that failed, on a full disk say, went unhandled and the recording was transcribed cut off where it failed; the stop now reports the error instead.

## [1.1.30] - 2026-11-17

### Changed
- **ElevenLabs' estimated cost follows the new price,** $0.20 an hour for Scribe v2 through the API instead of $0.22. The time left in the status bar now starts from about 17 to 20 credits a minute on paid plans.

## [1.1.29] - 2026-11-17

### Added
- **Long dictations can be transcribed while you are still speaking (off by default).** Code Dictator sends a recording once you stop, so the longer you speak, the longer you wait for the text: about 3 seconds after a minute or two, and 8 seconds or more after three or four minutes. With the new setting `recording.transcribeWhileSpeaking` on, a dictation of more than about 50 seconds is sent in parts while you speak, cut at pauses (the first part from 40 seconds into the recording), and when you stop only the last part is left to transcribe, which takes a second or two. Neighbouring parts share the 5 seconds around their cut (2.5 seconds on each side), so the speech-to-text service hears how a sentence goes on and does not end it at the cut, and each word is kept from one part only. That shared audio is billed twice, so a long dictation costs about 10 to 25% more. Shorter dictations are sent whole when you stop, as they are with the setting off. If a part cannot be sent, it goes again with the next one, or with the rest when you stop; if nothing could be sent, the whole recording goes when you stop, and a recording that still fails is kept for **Retry**. Parts already sent are billed even if you then press Escape, and again if you retry the recording or change the language, the provider or its API key during the dictation.

### Fixed
- **Usage stats count dictations that inserted nothing.** A dictation that came back without speech, or that you cancelled with Escape during AI cleanup, was billed by your provider but left out of the usage totals. Its audio and cost now count, though not as a transcription.
- **Recording with ffmpeg (Windows, and macOS without SoX): the end of a recording is no longer lost when ffmpeg has to be killed.** ffmpeg kept up to 8 seconds of audio in memory before writing any of it to the file, so when it did not stop on its own and was killed, those seconds were gone. It now writes the audio as it records, which also lets long dictations be transcribed while you speak.
- **macOS without SoX: ffmpeg now records from the microphone.** It was asked for the default camera instead (`-i default`), so it found no sound to record and every recording failed. It now asks for the default microphone (`-i :default`).

## [1.1.28] - 2026-11-10

### Added
- **With ElevenLabs, the status bar shows the credits left in your subscription.** The item next to the language used to show an estimated cost. It now shows your ElevenLabs balance and about how much dictation it buys, for example `96.4K · ~79h`, read from your account when VS Code starts and again after each dictation. The time left starts from ElevenLabs' API price for Scribe v2 (about 21 credits a minute on paid plans, 37 on the Free plan) and then follows what your own dictation has been charged. Hover over the item for the plan, when the credits renew and how the estimate was made, or click it for your usage. It turns yellow with less than half an hour of dictation left, and red when the credits are used up. Reading the balance needs an API key that may read your account (the **User** permission set to **Read**); without one, the item shows today's estimated cost and says how to change the key.

### Changed
- **With OpenAI and custom endpoints, the status bar says what its amount is.** Its hover now reads "Speech-to-text cost today", with the number of transcriptions and minutes of audio, and says that the amount is Code Dictator's estimate from the provider's price, not read from your account, and that AI cleanup is not included. The command behind it is now **Code Dictator: Show Speech-to-Text Usage**.
- **ElevenLabs' estimated cost uses its current price,** $0.22 an hour for Scribe v2 through the API instead of $0.40.

## [1.1.27] - 2026-11-09

### Changed
- **AI cleanup answers faster and never keeps you waiting.** On OpenAI's Standard processing, `gpt-6-luna` now and then took 15–45 seconds to answer a one-line transcript. Cleanup now asks for OpenAI's Fast mode, which answers in under a second. It costs twice the Standard rate, still half of what `gpt-4.1-mini` cost. If no reply comes within 8 seconds (longer for long dictations), your transcript is inserted without cleanup instead of waiting.

## [1.1.26] - 2026-11-08

### Changed
- **The OpenAI provider now transcribes with GPT Transcribe.** OpenAI shuts down `whisper-1`, `gpt-4o-transcribe` and `gpt-4o-mini-transcribe` on 26 February 2027. `gpt-transcribe` replaces all three: it costs $0.0045 a minute instead of $0.006, and it reports the spoken language as a code, so filler removal now picks the right language when it is auto-detected. A setting that still names a retired model uses `gpt-transcribe`.

## [1.1.25] - 2026-11-07

### Fixed
- **With ElevenLabs, filler removal and the AI cleanup's language check now use the language you spoke.** ElevenLabs reports it as a three-letter code ("ukr" for Ukrainian) that Code Dictator did not recognise, so filler removal always used the English list, and the check that discards an AI cleanup which switched your text to another alphabet (Ukrainian translated into English, say) never ran.

## [1.1.24] - 2026-11-06

### Fixed
- **Filler removal no longer cuts into real words.** When it worked in a language other than English, a dictation that began with a word starting like a filler lost those letters ("Отримав" became "Римав", "Это" became "То", "Ähnlich" became "Nlich"), and fillers that are also ordinary words, such as Ukrainian "значить" (it means) and "типу" (of type), Spanish "este" (this) or Portuguese "tipo" (type), were removed from the middle of sentences. Such words are now removed only where commas set them off as fillers, as in "Значить, …". Hesitation sounds like "uh", "äh" or "е" are still removed wherever they stand alone.

## [1.1.23] - 2026-11-05

### Fixed
- **A recorder that fails to start now says why.** When the recording tool (`parecord`, `ffmpeg`, `sox`…) quit right at startup, the error showed only its exit code, "Recording process exited immediately (code=1)." It now ends with the last of what the tool printed, such as `Connection failure: Connection refused` when the sound server isn't running.

### Changed
- **The README, the Marketplace description and the walkthrough now say what recording needs.** VS Code does not give extensions' web views access to the microphone, so Code Dictator records with a tool on your system: nothing to install on most Linux desktops (`parecord`, `pw-record` or `arecord`), `brew install sox` on macOS, `winget install Gyan.FFmpeg` on Windows. They no longer say that nothing needs installing or that a hidden WebView does the recording.
- **A missing recording tool now says what to install.** The error names the tool for your system (for example "Code Dictator needs SoX to record. Install it with: brew install sox — then press Alt+D again.") and, on macOS and Windows, has a button that copies the install command. It replaces a message that mentioned microphone permissions and listed the tools for all three platforms at once.
- **`recording.audioIsolation` is deprecated and has no effect.** It only applied to the in-editor recorder, which VS Code does not let use the microphone. The setting stays so existing configurations remain valid, and it is no longer listed in the README or the walkthrough.
- **The `recording.silenceTimeout` description now says where silence auto-stop works.** Only `parecord` and `arecord` (Linux) stream audio for silence detection. With `pw-record`, SoX (macOS) and ffmpeg (Windows) the setting has no effect, so use `recording.maxDuration` there.

## [1.1.22] - 2026-11-04

### Fixed
- **Hold mode: Escape cancels every transcription in progress.** When you dictated again while the previous recording was still being transcribed, the first transcription to finish switched Escape off for the other one, so it could no longer be cancelled and its text was inserted anyway.
- **Escape during AI cleanup now cancels the dictation.** Pressing Escape while the status bar showed "Cleaning up..." stopped only the cleanup, and the raw transcription was inserted anyway.
- **Escape pressed right after Alt+D now cancels the recording.** The recorder takes a moment to start, and an Escape in that moment was lost: the recorder started anyway and kept capturing, while the status bar showed a recording that Escape could no longer cancel. The audio was then transcribed at the next Alt+D or when the maximum recording time ran out, and in hold mode letting go of the key did not stop it either. The recorder is now stopped as soon as it has started, and nothing is kept or sent.

## [1.1.21] - 2026-10-16

### Fixed
- **The "Code Dictator: Recorder" editor tab no longer opens on the first recording.** The native recorder is used directly when one is installed.
- **Hold mode: pressing the key again right after letting go no longer leaves a recorder running.** When the press came while the previous recording was still being stopped, the new recording could no longer be stopped or cancelled, its recorder kept capturing, and the shortcut stopped working until VS Code was reloaded.
- **A recording cut short by the recorder process is no longer left in the temp folder.** When the native recorder ended on its own (microphone unplugged, sound server restarted), the partial recording stayed in the system temp directory.

## [1.1.20] - 2026-10-15

### Fixed
- **Choosing "Scribe v1" no longer breaks transcription.** ElevenLabs removed `scribe_v1` on 9 July 2026, so every recording sent with it failed. Scribe v1 is gone from the model list, and a saved `scribe_v1` now uses Scribe v2.

### Changed
- **AI cleanup now uses GPT-6 Luna.** OpenAI is retiring every model the cleanup offered: `gpt-4.1-nano` on 23 October 2026, and `gpt-4.1-mini` (the default) and `gpt-4.1` on 14 January 2027. After that, cleanup would have quietly returned the raw transcription. The choice is now `gpt-6-luna` (the default, cheaper than the old one) or `gpt-6-sol` for the best quality, and a setting that still names a retired model uses `gpt-6-luna`.

## [1.1.19] - 2026-10-01

### Added
- **A failed transcription no longer loses your recording.** When the speech-to-text service turns a recording away (quota exceeded, rate limit, network error), the audio is now kept and the error offers **Retry** to send it again once the problem is sorted. A recording you didn't retry from the notification can be sent later with **Code Dictator: Retry Failed Transcription**, even after restarting VS Code. Up to 10 failed recordings are kept, and each is deleted once it has been transcribed.
- **ElevenLabs "system busy" errors are retried automatically.** When ElevenLabs answers that its servers are overloaded (`system_busy`), Code Dictator now waits and resends the recording up to two more times before reporting an error. Escape cancels the wait.

### Changed
- **ElevenLabs 429 errors now say what actually happened.** They were all reported as "rate limit reached". The message now carries ElevenLabs' own code and explanation: overloaded servers (`system_busy`), your plan's concurrency limit, or a real rate limit.

## [1.1.18] - 2026-09-28

### Fixed
- **Recordings with a quiet start are no longer thrown away as "Microphone is producing silence".** The silence check that runs before transcription measured only the first second of audio. Microphones with noise suppression output near-digital silence until you start talking, so pausing for a second before speaking discarded the whole recording — minutes of dictation included. The check now scans the entire recording and skips transcription only when no part of it is audible. It also finds the samples in WAV files with extra header chunks (as ffmpeg writes them), and no longer tries to judge compressed webm/ogg audio.

## [1.1.17] - 2026-09-04

Marketplace keywords only. The extension itself is the same as 1.1.16.

## [1.1.16] - 2026-08-11

Marketplace description only: it now opens with Claude Code. The extension itself is the same as 1.1.15.

## [1.1.15] - 2026-08-03

### Fixed
- **AI cleanup no longer acts on what you dictated.** When a transcription read like a request ("write a description for…", "what's the capital of…"), the cleanup model would answer it and inject its reply instead of your words. The transcript is now passed as delimited data rather than as the request itself, and the result is checked against the original before use — if the model rewrote, summarised, or answered instead of tidying, the raw transcription is kept.
- **Silence auto-stop now works on Linux.** `parecord`/`arecord` often emit a chunk of digital silence while the microphone spins up. That chunk was used to calibrate the noise floor, pinning it ~35 dB below real ambient noise. Everything afterwards then registered as speech, so the noise floor never adapted and `recording.silenceTimeout` never fired for the whole recording. The floor is now seeded from the first chunk with real signal, adapts downward quickly, and drifts back up if it ever gets stuck below ambient.

### Changed
- Dependencies refreshed: TypeScript 6, esbuild 0.28 (clears a Windows dev-server advisory), ESLint 10.8, Vitest 4.1.10, `@vscode/vsce` 3.9, `@vscode/test-electron` 3, and `actions/checkout@v7` in CI.

## [1.1.14] - 2026-06-13

### Fixed
- **Linux: recovered the last 1–2 seconds of longer recordings.** When the native `parecord` (PulseAudio/PipeWire) recorder was in use, the tail of each recording was silently dropped — PulseAudio/PipeWire buffers ~1–2 s of audio, and that buffer was discarded when recording stopped, cutting off the final words. `parecord` now runs with a capped capture latency (`--latency-msec=100`), reducing tail loss from 1–2 s to ~0.1 s. Affects both the default (file) and silence-detection (raw stream) recording paths.

### Changed
- Linux completion chime now prefers PipeWire/PulseAudio players (`pw-play` → `paplay`) before falling back to `aplay`, so it routes to your active output device (including Bluetooth).
- Docs: corrected the native-recorder description (PulseAudio/PipeWire preferred over ALSA for Bluetooth support) and the AI-cleanup default model in the README, and clarified that silence auto-stop works with `arecord`/`parecord` (but not `pw-record`).

## [1.1.0] - 2026-03-17

Stability improvements and bug fixes. Better Bluetooth headphone support on all platforms — the extension now detects when a wireless device disconnects mid-recording and shows a helpful message instead of producing empty transcriptions. On Linux, PipeWire/PulseAudio recorders are preferred over ALSA for reliable Bluetooth audio routing. Improved language handling in AI text cleanup — the post-processing LLM now respects your configured languages instead of occasionally producing output in unrelated languages.

### Added
- Voice model selection — choose between provider models (e.g. `scribe_v2`, `whisper-1`, `gpt-4o-transcribe`) or leave on auto
- Configurable filler word removal toggle (`textProcessing.fillerRemoval`)
- Bluetooth/wireless headset disconnect detection with user-friendly warning message
- Linux: prefer `parecord`/`pw-record` over `arecord` for better Bluetooth audio support
- Empty/too-short recording guard to prevent transcription of silence from device disconnects
- No-audio-data detection (2s timeout) in native recorder
- Clearer ElevenLabs API key setup instructions in walkthrough and setup wizard

### Changed
- Settings restructured into logical groups: `recording.*`, `textProcessing.*`, `output.*`, `feedback.*` (old flat keys are migrated automatically)
- README updated with grouped settings reference, provider comparison table, and keyboard shortcut guidance

### Fixed
- LLM text cleanup no longer outputs in random languages (e.g. Kazakh) — detected language from STT provider is now passed to the cleanup prompt with a top-of-prompt language constraint
- Status bar transient messages no longer interrupted by stale timers during recording

## [1.0.2] - 2026-03-16

### Fixed
- Release workflow improvements

## [1.0.1] - 2026-03-16

### Fixed
- Improved extension description for better readability

### Added
- Marketplace, CI, GitHub stars, and license badges in README
- GitHub Releases with `.vsix` downloads

## [1.0.0] - 2026-03-14

### Added
- Push-to-talk voice recording with toggle mode
- ElevenLabs Scribe v2 integration (recommended provider)
- OpenAI Whisper integration
- Custom Whisper-compatible API support
- Transcription copied to clipboard for easy pasting into any input — Claude Chat, Copilot Chat, editors, terminals
- Audio isolation with three modes: off, basic (browser-native), aggressive (multi-stage filtering)
- Code-aware dictation with 50+ spoken-to-symbol mappings
- LLM text cleanup (optional, via OpenAI)
- 90+ language support with auto-detection
- Preferred languages shortlist for quick switching
- Usage tracking with cost estimation
- Transcription history (last 50 entries, searchable)
- Audio file transcription (MP3, WAV, M4A, WebM, FLAC, OGG)
- Onboarding walkthrough for first-time setup
- Secure API key storage via OS keychain
- Cross-platform support (Windows, macOS, Linux) with zero native dependencies
- Silence detection with configurable auto-stop
- Maximum recording duration enforcement
- Session status bar with recording timer, language indicator, and cost display
