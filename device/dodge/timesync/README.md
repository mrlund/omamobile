<!-- SPDX-License-Identifier: MIT -->
# dodge clock

The phone's RTC reads about 1970-01-01 00:17 (it is not set). The kernel
copies the RTC into the system clock whenever the RTC driver registers
(`CONFIG_RTC_HCTOSYS=y`), and `rtc-pm8xxx` is a module that udev loads about
5 s into the boot, after systemd's PID 1 has started (about 3 s). So the clock
is put back to 1970 at about 5.0 s, and journald logs "Time jumped backwards,
rotating" at that moment. Journal lines stamped from then until the clock is
restored (about 380 on the boot checked) carry a 1970 date.

Who restores it: `systemd-timesyncd` is enabled and keeps
`/var/lib/systemd/timesync/clock`. Its stock unit is `After=systemd-resolved`
and `Before=sysinit.target`, so it starts about 5.5 s in (not after the
network), and at start it advances the clock to that file's timestamp ("System
clock time advanced to recorded timestamp"). systemd's PID 1 takes the same
step even earlier (`clock_apply_epoch()` at `src/core/main.c:3646`, v262), but
that is before the RTC driver loads, so it does not survive.

`omamobile-clock-load` is an early oneshot (`Before=sysinit.target`, ordered
before timesyncd) that sets the clock from the same file's mtime if the current
time is behind it. It never writes the RTC and never moves the clock backwards.
On the boot checked it ran at 5.40 s and timesyncd's own step came at 5.48 s,
so the unit moves the restore earlier by less than 0.1 s; the 1970 window is
the same either way. A boot without the unit has not been compared, and
`journalctl -b -u omamobile-clock-load` shows on any boot whether the clock was
still behind when it ran. Install on the phone with `./install` from this
directory.

`dodge-timesync.service` and `dodge-timesync.timer` are **host** user units
that can still push the time over USB; they are not installed on the phone.
