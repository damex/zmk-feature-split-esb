# Split keyboard

Both halves are peripherals, report to the dongle, never to each other. Key positions
ride the transport directly, no input-split. Left pipe 0, right pipe 1.

## Shared devicetree

Shared (`esb_shared.dtsi`):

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

Dongle (central): holds keymap and matrix transform spanning both halves, standard
ZMK split. Key positions deliver natively, no per-key listener.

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

Left half (peripheral): claim pipe 0, own kscan.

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

Right half (peripheral): claim pipe 1.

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
