# HID relay

A `role = "relay"` peripheral is a USB dongle for the split. Set
`CONFIG_ZMK_SPLIT_ESB_HID_RELAY=y` on it and on the central. Every HID report
change rides the ACK of the dongle's next poll, so
`ZMK_SPLIT_ESB_HID_RELAY_POLL_MS` sets the latency. A poll is one byte. The
central answers it in its radio interrupt. The dongle's keepalive and hop
decisions keep a half's pace. Queued changes pack into one
ACK, a burst lands in one poll. Every `ZMK_SPLIT_ESB_HID_RELAY_KEEPALIVE_MS` one
idle poll carries the current state, so a lost change heals. Other idle polls
carry nothing. The dongle forwards only reports that differ. USB polls at
1 ms on a relay dongle. Relay pipes get no ZMK commands.

The relay goes quiet while the central has a USB host of its own.
The dongle's host then sees every key and button released.
Its lock indicators show again once the central's USB is unplugged.
Unplugging the central's USB brings the relay back.

Host lock indicators (caps, num, scroll, compose, kana) go back up to the central,
so its widgets and the halves' beacon see them.
Set `CONFIG_ZMK_HID_INDICATORS=y` on the dongle and the central for that.

Pointer input (trackball, trackpad, mouse keys) relays too.
Put the relay pointer processor last in every input listener on the central,
ZMK's mouse key, move and scroll listeners included.
Motion and scroll cross to the dongle as running totals, and the dongle turns
them back into deltas once its USB endpoint takes them. A relay ACK the dongle
misses loses no counts, the next one carries them. A busy USB endpoint skips
motion the same way, so key changes never wait behind it on the dongle.
While the pointer moves, every relay ACK keeps room for the mouse report, so
motion never waits behind queued key changes. A gap past 8192 counts resyncs
the dongle's baseline, and so do mouse reports silent past twice
`idle-keepalive-ms`, as after a central restart.
Button changes queue like key changes, so a click shorter than one poll still reaches the host.
Set `CONFIG_ZMK_POINTING=y` on the dongle and the central.

```dts
/ {
    relay_pointer: relay_pointer {
        compatible = "zmk,input-processor-esb-relay-pointer";
        #input-processor-cells = <0>;
    };
};

&trackball_listener {
    input-processors = <&zip_xy_scaler 2 1>, <&relay_pointer>;
};

&mkp_input_listener {
    input-processors = <&relay_pointer>;
};
```
