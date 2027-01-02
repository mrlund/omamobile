<!-- SPDX-License-Identifier: MIT -->
# dodge IMS (VoLTE through imsd)

Calls over IMS on the dodge modem, with the userspace IMS client `imsd`
(the `imsd` package, `net.catcrafts.IMS1` on the system bus) and the Phone
app through `omatel-agent`, which places a call over IMS while imsd is
registered and through ModemManager otherwise
([ADR 0001](../../../docs/adr/0001-ims-call-backend.md); the `omatel-agent` changes live in `omamobile/omatel`).

**Works.** Tested on 2026-12-04 on TDC's network: VoLTE outgoing, incoming
answered and incoming rejected, AMR-WB, automatic earpiece switching, the
microphone released after each call, and an unattended boot and register
on slot B (52 s, no failed unit). See
[ADR 0001](../../../docs/adr/0001-ims-call-backend.md) and
[ADR 0002](../../../docs/adr/0002-dodge-call-audio-profile.md).
Known gaps: the Phone app does not place emergency calls; speakerphone and mute need callaudiod; CSFB fallback, a modem
call with audio and a mid-call agent restart are not tested on the phone.

Everything here is inert unless both `/etc/omamobile/modem-probe.enable`
(the dodge modem, [../modem/README.md](../modem/README.md)) and
`/etc/omamobile/ims.enable` exist, and only on a kernel with ESP and
`xfrm_user` (fork kernel tag `dodge-v4-20261220` or later; the released kernels have
neither, and the units are then skipped). `install` copies the units and the resume helper, and enables nothing.

## Boot sequence (both flags, an IPsec-capable kernel)

Steps 1-7 are the modem's ([../modem/README.md](../modem/README.md)): the
MPSS, the SIM online, ModemManager and the internet bearer. Then:

8. `omamobile-ims-pdn.service` (oneshot, after ModemManager and
   `omamobile-modem-online`): imsd's `ims-pdn-up.sh` finds or creates the
   `ims` bearer through ModemManager, connects it on its own muxed netdev
   and routes the P-CSCF the network named in the PDN's PCO. Idempotent.
9. `imsd.service` with the drop-in `imsd-omamobile.conf`: registers (AKA
   through the SIM), then serves `net.catcrafts.IMS1`. It runs
   `ims-pdn-up.sh` again before each start, a no-op while the PDN is up,
   and restarts every 120 s after a failure.
10. `omatel-agent` (a user unit in the phone's session) follows imsd as it
    comes and goes: no ordering is needed. Calls go over IMS while imsd says
    registered, else through ModemManager (CSFB). The Phone app doesn't know
    which.

After sleep, `omamobile-ims-resume.service` runs `omamobile-ims-resume`.
It is wanted by `suspend.target`, `hibernate.target`, `hybrid-sleep.target`
and `suspend-then-hibernate.target`, which are reached after resume, and not
by `sleep.target`, which is reached before sleep. NetworkManager
1.58.1 disconnects every bearer of the modem when it puts the modem to
sleep, including the IMS bearer, and reconnects only its own internet
bearer. imsd does not watch the link, so it keeps saying registered while
the IMS interface is gone. If imsd is active and that interface is missing,
down, or no longer has the address in `/run/imsd.env`, the helper waits up
to 15 s for the modem to be registered, connecting or connected, checks the
interface again, and then restarts imsd, whose `ExecStartPre` runs
`ims-pdn-up.sh` again. Otherwise it does
nothing, including once NetworkManager stops dropping bearers it did not
connect. This needs ModemManager to keep the modem across suspend
(`--test-quick-suspend-resume`); without that, ModemManager drops the modem
and restarting imsd cannot bring the PDN back.

## The switch (not done by anything here)

Only with an `omatel-agent` that has the IMS backend (omamobile/omatel#21).
The packaged 0.2.4 doesn't: imsd would register and take incoming calls,
and the phone wouldn't ring for them.

```
touch /etc/omamobile/ims.enable
systemctl enable omamobile-ims-pdn.service imsd.service omamobile-ims-resume.service
```

Off: `systemctl disable --now imsd.service omamobile-ims-pdn.service omamobile-ims-resume.service` and
remove the flag. Disabling leaves the `ims` bearer up until the next boot
(or `mmcli -b <bearer> --disconnect`); the internet bearer is not touched.

## Call audio

imsd plays the far end to PipeWire's default sink and records the default
source. On dodge the earpiece is the card's `HiFi (Earpiece, Mic)` profile
under the speaker amp's cap (`../audio/ucm2/OnePlus/dodge/HiFi.conf`,
`SectionDevice."Earpiece"`). With an `omatel-agent` build that includes
the IMS backend and `OMATEL_CALL_PROFILE` support, plus
`omatel-call-audio.conf` (installed by `install` as a user-unit drop-in),
the agent switches to that profile on answer or dial (before imsd's media
starts) and puts the previous profile back after the last call, also when
imsd goes away or the agent restarts
([ADR 0002](../../../docs/adr/0002-dodge-call-audio-profile.md)). It sets
no volume. Off: remove
`/etc/systemd/user/omatel-agent.service.d/omamobile-call-audio.conf` and
`systemctl --user daemon-reload && systemctl --user restart omatel-agent`.
Works, as in the tested list above (ADR 0002).
