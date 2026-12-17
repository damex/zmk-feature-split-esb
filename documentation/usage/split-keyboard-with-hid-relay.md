# Split keyboard with HID relay

Left half is central, holds keymap.
On USB, it reports to own host.
Otherwise, it relays reports to dongle on USB.
Left pipe 0, right pipe 1, dongle pipe 2.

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
            dongle: peripheral_dongle {
                pipe = <2>;
                prefix = <0x5E>;
                weight = <1>;
                role = "relay";
            };
        };
    };
};
```

## Left half

Central. Holds keymap and matrix transform spanning both halves.
Own node takes `role = "self"`, so central skips it.

```dts
#include "esb_shared.dtsi"
&left { role = "self"; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y
CONFIG_ZMK_SPLIT_ESB_HID_RELAY=y
CONFIG_ESB_RX_FIFO_SIZE=32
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

## Dongle

Relay peripheral. Claims pipe 2, forwards HID reports to own USB.
Has no keys, so kscan and matrix transform are mocks.

```dts
#include "esb_shared.dtsi"
#include <dt-bindings/zmk/matrix_transform.h>
/ {
    chosen {
        zmk,kscan = &mock_kscan;
        zmk,matrix-transform = &mock_transform;
        zmk,esb-self = &dongle;
    };

    mock_kscan: mock_kscan_0 {
        compatible = "zmk,kscan-mock";
        columns = <0>;
        rows = <0>;
        events = <0>;
    };

    mock_transform: mock_transform {
        compatible = "zmk,matrix-transform";
        columns = <1>;
        rows = <1>;
        map = <RC(0,0)>;
    };
};
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ESB_HID_RELAY=y
CONFIG_ZMK_USB=n
```

## Lock indicators (optional)

Add to left half and dongle `.conf`.
Dongle's host lock indicators reach left half.

```conf
CONFIG_ZMK_HID_INDICATORS=y
```
