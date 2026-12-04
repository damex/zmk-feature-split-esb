# Channel hopping

List two or more channels in `hop-channels` and the link hops between them, stepping
off a channel that degrades. The central drives the hop: it counts a served
peripheral's window bad when motion goes missing or arrives weaker than
`rssi-floor-dbm`, and a weighted vote across peripherals (`hop-threshold`) moves the
whole link to the next channel. A peripheral that loses the central sweeps the full
list until the central answers. One channel is a fixed link, no hopping.
Every peripheral must carry the central's list, so flash them as a set.

A few channels (the anchors) are never masked, so the hop always keeps them.
Omit `hop-anchors` and the engine spreads three of them evenly
across `hop-channels`, so a custom pool still gets frequency-diverse anchors.
`hop-anchors` overrides that pick, and every entry must appear in `hop-channels`.
The engine can never mask an anchor, so pick channels clear of local WiFi.
AFH drops the other channels when they perform badly.

The central seeds its boot mask before the radio starts: the mask learned last
session (persisted to settings under `esb_hop/mask`) plus an ambient energy sweep
over the pool, anchors exempt. A rebooted dongle lands off busy spectrum at once.
Stale entries heal through the retest ladder.

A peripheral resumes its last-acked channel from retained RAM after a reboot or
wake, so the first keystroke does not pay for a sweep. On a degrading uplink it
steps to the next unmasked channel, steps back once if the new one stays silent,
and only then enters the full sweep. A window counts as degrading when its acked
packets average more than two attempts, so one slow packet in a busy window does
not. Lossy-codes packets go without ACK and report one attempt whatever the
channel, so the average leaves them out.

The peripheral also adapts its retransmit budget to delivery cost: an attempts EWMA
scales the count between 2 and `retransmit-count`, so a clean link keeps low tail
latency and a dirty one spends the whole ceiling. `zmk_split_esb_status` exposes the
EWMA (`attempts_ewma_x10`, 10 = first-try delivery) for widgets.

Beacon and mask update ride a per-pipe latch, not the command queue. Newest value
overwrites the pending one. A peripheral back from a gap reads the live epoch, never a
stale backlog. Commands keep the queue, `reply-queue-depth` deep.
