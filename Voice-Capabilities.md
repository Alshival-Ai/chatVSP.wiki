# Voice Capabilities

## What the App Supports

The app supports:

- Speech to text (STT): microphone audio to transcript
- Text to speech (TTS): assistant responses read aloud
- voice-related user preferences such as auto-send and auto-playback

## What It Is Not

This is not the same thing as a polished mobile-style always-on voice call experience by default.

It is better described as:

- browser microphone capture
- streaming transcription
- optional spoken playback
- chat-oriented turn taking

Rather than:

- a native phone-call-style, full-duplex, interruption-heavy voice assistant

## Admin Setup

Go to:

- `Admin -> Configuration -> Voice`

Configure:

- STT provider
- TTS provider
- default provider selection

## User Experience

In the app:

- click the mic to start recording
- transcription is sent over authenticated WebSockets
- transcript is inserted or sent depending on settings
- if TTS is enabled, responses can be spoken back

## Runtime Requirements

- an STT provider must be configured for microphone transcription
- a TTS provider must be configured for spoken playback
- `WEB_DOMAIN` must match the public origin
- nginx/proxies must support WebSocket upgrades for `/api/voice/*`

## Common Failures

- mic connects but no transcript: provider/config issue
- WebSocket fails immediately: proxy or origin-validation issue
- voice works locally but not in production: `WEB_DOMAIN` or proxy headers are wrong

## Related Pages

- [Architecture](Architecture)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
