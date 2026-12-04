<!-- SPDX-License-Identifier: MIT -->
# dodge IMS (VoLTE through imsd)

Calls over IMS on the dodge modem, with the userspace IMS client `imsd`
(the `imsd` package, `net.catcrafts.IMS1` on the system bus) and the Phone
app through `omatel-agent`, which places a call over IMS while imsd is
registered and through ModemManager otherwise
([ADR 0001](../../../docs/adr/0001-ims-call-backend.md)).

**Early, partly tested.** On 2026-12-04, on TDC's network, an outgoing
call from Phone, an incoming call answered and one rejected (busy) worked
over IMS with AMR-WB, with imsd started by hand on a RAM-booted IPsec
kernel. The boot path below then came up unattended on an installed
IPsec kernel (registered 52 s after boot, no failed unit); see
[ADR 0001](../../../docs/adr/0001-ims-call-backend.md) for what was and
wasn't covered.

Everything here is inert unless both `/etc/omamobile/modem-probe.enable`
(the dodge modem, [../modem/README.md](../modem/README.md)) and
`/etc/omamobile/ims.enable` exist, and only on a kernel with ESP and
`xfrm_user` (the ipsec1 build; the released kernels have neither, and the
units are then skipped). `install` copies the units and enables nothing.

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

## The switch (not done by anything here)

```
touch /etc/omamobile/ims.enable
systemctl enable omamobile-ims-pdn.service imsd.service
```

Off: `systemctl disable --now imsd.service omamobile-ims-pdn.service` and
remove the flag. Disabling leaves the `ims` bearer up until the next boot
(or `mmcli -b <bearer> --disconnect`); the internet bearer is not touched.

## Call audio

imsd plays the far end to PipeWire's default sink and records the default
source. On dodge the earpiece is the card's `HiFi (Earpiece, Mic)` profile
under the speaker amp's cap (`../audio/ucm2/OnePlus/dodge/HiFi.conf`,
`SectionDevice."Earpiece"`). With omatel-agent 0.2.4-4 or later and
`omatel-call-audio.conf` (installed by `install` as a user-unit drop-in),
the agent switches to that profile once a call (IMS or modem) is active
(on answer or dial, before imsd's media starts, from 0.2.4-5) and puts
the previous profile back after the last call, also when imsd goes away
or the agent restarts
([ADR 0002](../../../docs/adr/0002-dodge-call-audio-profile.md)). It sets
no volume. Off: remove
`/etc/systemd/user/omatel-agent.service.d/omamobile-call-audio.conf` and
`systemctl --user daemon-reload && systemctl --user restart omatel-agent`.
Early, partly tested: two incoming IMS calls on 2026-12-04 with 0.2.4-4
(the first silent, a race with imsd's media start); the same day, one
incoming IMS call with 0.2.4-5 was two-way from the start (ADR 0002).
