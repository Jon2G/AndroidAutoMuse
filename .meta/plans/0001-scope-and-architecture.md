# 0001 - Scope and architecture

Date: 2026-12-16
Status: scope, technology, and name locked; not yet implemented.

## Name

AndroidAutoMuse.

## Idea

Capture ideas by voice while driving with Android Auto. The driver
dictates, Android Auto transcribes, and the text is sent to Muse for
later. No instant response is required.

## Locked scope (2026-12-16)

- The dictated text lands in two places:
  - with Muse, as a todo/idea to review later;
  - in a local history inside the app.
- The flow runs on the Android Auto display. The phone remains locked
  with its screen off.
- Dictation language is auto-detected, preferring the user's device
  settings.
- Confirmation in the car is minimal: saved, nothing to read while
  driving.

Original UX sketch: one tap opens a super simple UI on the Android
Auto display, a second tap starts dictation. The distribution limits
below shape how close the first version can get to that sketch.

## Android Auto limitations

- Android Auto only allows approved app categories on the car screen
  (navigation, media, messaging, and similar). There is no arbitrary
  one-icon app category, and Google reviews what gets in. This is a
  safety gate against arbitrary UIs while driving.
- The idea therefore dresses as a messaging app: a conversation where
  voice reply is the dictation. Android Auto already provides the
  transcription.
- Templated messaging through the Car App Library would give a real
  launcher icon and a conversation UI in the car, closest to the
  original sketch, but it is in labs and only publishable to Play
  internal/closed testing tracks. Car App Library apps are also
  excluded from Android Auto's Unknown sources sideloading. This is
  route B, a possible future step.
- Media-category disguise (the category sideloaded video apps such as
  Fermata use, with a browse tree rendered by the Android Auto host)
  was considered and rejected for dictation: no Android Auto dictation
  UI, microphone capture with a locked phone needs a microphone
  foreground service, and audio focus would fight music/navigation.

## Technology

Native Kotlin. The app is small (one conversation, voice reply,
forwarding, local history), the Car App Library and notification APIs
are Kotlin-first, and a cross-platform UI layer adds binding friction
with no benefit at this size.

### Route A (first): messaging notification

- The app posts a `MessagingStyle` notification with a `RemoteInput`
  reply action.
- In the car, the driver taps reply and dictates; Android Auto
  transcribes and delivers the text to the app via `RemoteInput`.
- The app appends the text to local history and forwards it to Muse.
- Works sideloaded for non-root users, subject to the install-source
  filter below. No launcher icon or car UI; the flow starts from the
  notification.

### Root enhancement: LSPosed installer spoof

- Since Android 14, Unknown sources alone may not make a sideloaded
  app appear: Android Auto can hide apps not installed from a trusted
  store such as the Play Store.
- For rooted users, an optional LSPosed module reports the Play Store
  (`com.android.vending`) as the install source inside the Android
  Auto (gearhead) process only. This is the same general mechanism
  existing sideloaded Android Auto enablers use, and it avoids
  depending on third-party installer tools.
- Non-root users stay on the plain sideloaded notification route.
- Risk: Android Auto updates can change the install-source check, so
  the module needs re-verification after updates.

### Route B (future): templated messaging

- Car App Library templated messaging via a Play internal testing
  track: launcher icon, conversation UI, voice reply.
- Revisit only if starting from a notification proves annoying in
  daily use.

## Delivery channel into Muse

Not decided yet. Candidates include Muse Mail or another inbox that
Muse already watches. Requirements:

- Text arrives with a timestamp and enough context to file it as a
  todo/idea later.
- No instant reply is sent back to the car.
- Failures queue locally and retry; local history is the source of
  truth until delivery is confirmed.

## First steps

1. Spike: minimal Kotlin app that posts a `MessagingStyle`
   notification with `RemoteInput`; verify voice reply transcription
   arrives in the Desktop Head Unit (DHU) and in a real car with the
   phone locked and screen off.
2. Local history: store dictated entries (text, timestamp, delivery
   state) and show them in a simple phone UI.
3. Forwarding: implement the chosen delivery channel with offline
   queue and retry.
4. Optional LSPosed module: installer-source spoof scoped to the
   gearhead process; verify the app appears in Android Auto on a
   rooted device and that nothing else changes.
5. Daily-use trial: confirm the notification start is acceptable, or
   promote route B.

## Risks and open questions

- Install-source filtering may differ by Android/Android Auto version
  and OEM; verify on the target device early.
- Notification timing: the conversation notification must be present
  when the drive starts; decide when the app posts/refreshes it.
- Language auto-detection quality for mixed Spanish/English dictation.
- Delivery channel decision (see above).
