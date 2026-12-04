<!-- SPDX-License-Identifier: MIT -->
# ADR 0002: call audio on dodge, the card's earpiece profile switched by omatel-agent

- Status: proposed; **built and tested on the desktop only** (2026-12-04),
  not yet on the phone
- Scope: dodge with `device/dodge/ims` installed; any phone whose card has
  no Voice Call profile and that sets `OMATEL_CALL_PROFILE`. Nothing
  changes where callaudiod runs or the variable is unset.
- Extends [ADR 0001](0001-ims-call-backend.md), whose open consequence was
  that nothing routes call audio on dodge.

## Context

A call on dodge was heard and answered only after `HiFi (Earpiece, Mic)`
was chosen by hand (ADR 0001, "Tested"). The card has no Voice Call verb:
its UCM has one `HiFi` verb whose devices PipeWire turns into separate
profiles, `HiFi (Mic, Speaker)` (the default) and `HiFi (Earpiece, Mic)`
(`device/dodge/audio/ucm2/OnePlus/dodge/HiFi.conf:188-215`). The earpiece
device's own enable sequence sets the top amp to the cap the speaker uses
(Left Amp Volume 703, attenuation 320) and silences the bottom amp
(`HiFi.conf:23-28`, `:199-203`). imsd's media helper plays and records
PipeWire's defaults, so the active profile decides where an IMS call is
heard; for a modem call the DSP path needs the same mixer state.

What the documents name for routing:

- omatel: the agent talks to callaudiod "(route, mute)"
  (omatel v0.2.4 `docs/architecture.md:15`); "the agent then switches
  callaudiod to call mode, if callaudiod runs" (`:92-93`); call audio
  belongs to T4 (`:105-108`). The seam exists: `calls.rs:293` calls
  `audio::call_mode(true)` when a call first turns active and `:364`
  `call_mode(false)` when the last call has ended, for modem and IMS
  calls alike (both go through `calls::changed`/`calls::ended`); without
  callaudiod both return at once.
- `docs/TELEPHONY-APPS-PLAN.md:223` designs a "Voice Call" UCM verb
  and `:224` callaudiod as the routing client, which "switches the card to
  a 'Voice Call' profile through the PulseAudio API", with "a small
  `omamobile-call-audio` service with the same D-Bus surface" as the
  fallback if callaudiod doesn't fit; `:477` (accept, then callaudiod
  routes to the earpiece), `:516` (T4), `:650` (no callaudiod: routing
  recorded, `AudioRouting` false).

What the candidates do (read 2026-12-04):

- **callaudiod 0.1.99** (ALARM `extra/callaudiod` 0.1.99-3, not installed
  on the phone): its README opens "DO NOT USE - DEPRECATED & NO LONGER
  MAINTAINED" (`README.md:1`, `:11-13`, profile switching now upstream in
  WirePlumber). It skips a card unless one sink has both a speaker and an
  earpiece port (`src/cad-pulse.c:495-497`) and otherwise switches
  between profiles whose names start `HiFi` and `Voice Call`
  (`:505-509`, `:876-881`, `:1020-1033`). dodge has neither shape: one
  port per profile and no Voice Call profile.
- **WirePlumber 0.5.19** (on the phone): `device/find-voice-call-profile.lua`
  selects a profile whose name starts `Voice Call` (`:67`) while its
  `modem-manager` plugin reports a call (`:23-41`), and the stored or best
  profile again after it. It needs a Voice Call profile, and it follows
  ModemManager calls only: an IMS call through imsd never starts it.
- **A Voice Call verb in dodge's UCM**, as the plan designs, would serve
  WirePlumber for modem calls, but still not IMS calls, and it duplicates
  the `HiFi` devices for a card whose earpiece is already a working
  profile.

## Decision

Use the agent's existing seam. When callaudiod is not on the session bus
and `OMATEL_CALL_PROFILE` names a card profile, `audio::call_mode`
(omatel `apps/omatel-agent/src/audio.rs:102`, commit "agent: switch to the
device's call profile when callaudiod doesn't run") switches the card that
offers it to that profile with `pactl set-card-profile` (PipeWire's pulse
server, as the plan's `:224` routing client would) and puts the replaced
profile back after the last call:

- **On**: the first time a call turns active (`calls.rs:297`), and for a
  call that is already active when the agent first sees it (`calls.rs:115`
  modem, `:554` IMS: an agent restart in a call, or our own Dial racing
  its first state). Ringing doesn't switch.
- **Off**: when the last call has ended (`calls.rs:368`). imsd exiting or
  crashing ends its calls (`ims.rs:175-190`), so that restores too.
- **Crash-safe**: the replaced profile is written to
  `$XDG_RUNTIME_DIR/omatel/call-profile` before the switch and removed
  after the restore; a second call keeps the original. A restarted agent
  restores it if no call shows up within 5 s (`audio.rs:125`). A tmpfs
  file: a reboot needs nothing, WirePlumber restores its stored profile.
- A profile changed during the call (headphones plugged, the user) is
  left alone at the end.
- **No volume or mute is set.** The earpiece profile's UCM sequence sets
  the amps (cap unchanged: min_atten 320 / vol 703); the sinks keep the
  volumes WirePlumber stores for them (earpiece 0.70 today).

dodge sets the variable in a user-unit drop-in,
`device/dodge/ims/omatel-call-audio.conf`
(`Environment="OMATEL_CALL_PROFILE=HiFi (Earpiece, Mic)"`), which
`device/dodge/ims/install` puts in
`/etc/systemd/user/omatel-agent.service.d/`. The agent is D-Bus activated
through `SystemdService=omatel-agent.service`, so the drop-in applies.

## Alternatives

1. **callaudiod** (the documents' choice): deprecated upstream and
   doesn't handle dodge's card without a UCM change (above). Rejected for
   dodge; the agent still prefers it wherever it runs.
2. **A WirePlumber policy** (upstream's script, or a dodge Lua script):
   WirePlumber sees ModemManager calls, not imsd's; a stream-based rule
   (switch while imsd's `pw-play` runs) would miss modem calls, whose
   audio never passes through PipeWire, and switch late. Rejected.
3. **A separate `omamobile-call-audio` service** (the plan's fallback):
   it would need to follow ModemManager and imsd calls itself, which the
   agent already does. Rejected as more than is needed; the agent's
   backend-neutral call list is the one source of "a call is active".

## Consequences

- dodge calls use the earpiece without a manual step, for IMS and modem
  calls, and the speaker profile comes back afterwards.
- `libpulse` (`pactl`) is needed where the variable is set; it is on the
  phone (pipewire-pulse).
- Speaker mode during a call (`SetRoute`) and mute (`SetMute`) still need
  callaudiod; `AudioRouting` stays false on dodge.
- If PipeWire keeps a call's playback stream on the old sink after the
  switch, the far end would stay on the speaker profile's sink until the
  stream is re-created (`HiFi.conf:188-190`: a profile change takes
  effect when the next stream is set up). The first phone test checks
  this; the switch happens when the call turns active, about when imsd
  starts its media helper.
- Tested on the desktop: omatel `apps/omatel-agent/tests/call_audio.rs`
  (7 tests, a scripted `pactl`, the scripted ModemManager and imsd).
