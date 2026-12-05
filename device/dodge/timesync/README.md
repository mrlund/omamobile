<!-- SPDX-License-Identifier: MIT -->
# dodge clock

The phone's RTC stays at 1970 (it is not battery-backed in a useful way).
`systemd-timesyncd` is enabled and keeps `/var/lib/systemd/timesync/clock`,
but the stock unit starts `After=systemd-resolved.service`, which is after
the network is up (about 50 s on a typical boot). Until then the system
clock is 1970: early journal lines get a 1970 timestamp and journald
vacuums them once the clock jumps (the journal sits at the size cap), and
EFS snapshots taken in that window used to be pruned by mtime.

`omamobile-clock-load` is an early oneshot (`Before=sysinit.target`) that
sets the clock from that clock file's mtime if the current time is behind
it. It never writes the RTC and never moves the clock backwards. Install
on the phone with `./install` from this directory.

systemd's PID 1 takes the same step at start (`clock_apply_epoch()` in
systemd's `src/core/clock-warp.c`, v262): it advances the clock to the mtime of
`/var/lib/systemd/timesync/clock` or `/usr/lib/clock-epoch`, whichever is
later, and logs "System time advanced to timestamp on ...". This unit is a
second chance, not a different method. `journalctl -b -u omamobile-clock-load`
says which case a boot was: "set the clock from the timesyncd clock file" means
the clock was still behind when the unit ran; "clock already ahead of the clock
file" means systemd got there first and the unit changed nothing. Whether the
1970 lines seen before the unit existed came from before PID 1 or from after
it has not been compared on a boot without the unit yet.

`dodge-timesync.service` and `dodge-timesync.timer` are **host** user units
that can still push the time over USB; they are not installed on the phone.
