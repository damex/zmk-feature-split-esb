# Split keyboard

Both halves report to one dongle, never to each other.
Left pipe 0, right pipe 1.
Key positions ride the transport directly, no input-split.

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

Central. Holds keymap and matrix transform spanning both halves, standard ZMK split.
Key positions deliver natively, no per-key listener.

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

## Left half

Peripheral. Claims pipe 0, owns kscan.

```dts
#include "esb_shared.dtsi"
/ { chosen { zmk,esb-self = &left; }; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
```

## Right half

Peripheral. Claims pipe 1.

```dts
#include "esb_shared.dtsi"
/ { chosen { zmk,esb-self = &right; }; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
```
