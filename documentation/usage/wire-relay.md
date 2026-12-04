# Wire relay

One half runs ESB, other rides UART to it.
ESB half relays wire frames onto own ESB pipe.
Dongle sees a normal peripheral.

## Shared devicetree

Every device includes `esb_shared.dtsi`.

```dts
/ {
    esb_link {
        compatible = "zmk,split-esb";
        base-address = [E7 D3 9A 5C];
        peripherals {
            left: peripheral_left {
                pipe = <0>;
                prefix = <0x4B>;
                weight = <1>;
            };
            right: peripheral_right {
                pipe = <1>;
                prefix = <0xC3>;
                weight = <1>;
            };
        };
    };
};
```

## Dongle

Central. Holds keymap and matrix transform spanning both halves.

```dts
#include "esb_shared.dtsi"
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y
```

## Relay half

Peripheral on ESB. Wire central for the wire half.

```dts
#include "esb_shared.dtsi"
/ {
    chosen {
        zmk,esb-self = &left;
        zmk,esb-wire-peer = &right;
        zmk,esb-wire = &uart0;
    };
};
&uart0 { status = "okay"; current-speed = <460800>; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ESB_WIRE_RELAY=y
```

## Wire half

Peripheral on wire. No radio.

```dts
#include "esb_shared.dtsi"
/ {
    chosen {
        zmk,esb-self = &right;
        zmk,esb-wire = &uart0;
    };
};
&uart0 { status = "okay"; current-speed = <460800>; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ESB_PERIPHERAL_TRANSPORT_WIRE=y
```

## Wiring

### Full duplex

Two pins, TX + RX between halves.
`wire-mode` default, stock pinctrl on both sides.
Central commands (behaviors, HID indicators) reach wire half.

### Simplex

Single data pin, TRRS with one signal line.
`wire-mode = "simplex"` in the shared node.
Wire peer only sends, its receiver only listens, nothing travels back.
Wire side needs pinctrl override so its TX lands on the shared pin.
`nice_nano` defaults to TX=P0.06 and RX=P0.08.
Example puts wire on P0.08.

```dts
&uart0_default {
    group1 { psels = <NRF_PSEL(UART_RX, 0, 6)>; bias-pull-up; };
    group2 { psels = <NRF_PSEL(UART_TX, 0, 8)>; };
};
```
