# AndroidAutoMuse

Capture ideas by voice while driving with Android Auto, and send the
transcribed text to Muse for later. No instant reply is required: the
point is to get the idea out of your head safely and deal with it after
the drive.

## Scope

Locked on 2026-12-16:

- The dictated text lands in two places: with Muse as a todo/idea for
  later, and in a local history inside the app.
- The whole flow happens on the Android Auto display while the phone
  stays locked and its screen stays off.
- Dictation language is auto-detected, following the user's device
  settings.

## How it works

Android Auto only allows approved app categories on the car screen;
there is no arbitrary one-button app category. So AndroidAutoMuse
dresses as a messaging app:

1. The app posts a messaging-style notification
   (`MessagingStyle` with a `RemoteInput` reply action).
2. In the car, the driver taps reply and dictates.
3. Android Auto transcribes the voice reply and delivers the text back
   to the app through `RemoteInput`.
4. The app saves the text to its local history and forwards it to Muse
   for later. No reply is read back while driving.

### Root enhancement (optional)

Since Android 14, Android Auto's Unknown sources developer option is
not always enough for sideloaded apps to appear: Android Auto can hide
apps that were not installed from a trusted store. For rooted devices,
an optional LSPosed module can report the Play Store as the install
source inside the Android Auto (gearhead) process only, the same
general approach used by existing sideloaded Android Auto enablers.
Non-root users use the sideloaded messaging-notification route.

## Technology

- Native Kotlin.
- Messaging notification route first: `MessagingStyle` +
  `RemoteInput`, with Android Auto doing the transcription.
- Optional LSPosed module for rooted devices.
- Templated messaging (a real launcher icon and car UI through the Car
  App Library) is a possible future route; it is currently limited to
  Play internal/closed testing tracks, so it is not the first step.

## Open questions

- Delivery channel into Muse (for example Muse Mail or another inbox)
  is not decided yet.
- Confirmation feedback in the car: keep it minimal, nothing to read
  while driving.

## Status

Early planning. The first step is a spike: messaging notification +
`RemoteInput` voice reply, tested in the Desktop Head Unit (DHU) and in
a real car, then local history and forwarding.
