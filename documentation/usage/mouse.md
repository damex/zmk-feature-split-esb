# Mouse

Pointer motion: input events, routed by one `zmk,input-split` per pipe.

## Shared devicetree

Shared (`esb_shared.dtsi`), every device:

```dts
/ {
    esb_link {
        compatible = "zmk,split-esb";
        base-address = [E7 D3 9A 5C];
        peripherals {
            mouse: peripheral_mouse {
                pipe = <0>;
                prefix = <0x4B>;
                weight = <1>;
            };
        };
    };

    split_inputs {
        #address-cells = <1>;
        #size-cells = <0>;
        mouse_split: mouse_split@0 {
            compatible = "zmk,input-split";
            reg = <0>;
        };
    };

    mouse_listener: mouse_listener {
        compatible = "zmk,input-listener";
        status = "disabled";
        device = <&mouse_split>;
    };
};
```

## Dongle

Dongle (central): enable listener.

```dts
#include "esb_shared.dtsi"
&mouse_listener { status = "okay"; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y
CONFIG_ZMK_POINTING=y
```

## Mouse

Mouse (peripheral): claim pipe, bind sensor.

```dts
#include "esb_shared.dtsi"
/ { chosen { zmk,esb-self = &mouse; }; };
&mouse_split { device = <&your_sensor>; };
```

`.conf`:

```conf
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_BLE=n
CONFIG_ZMK_SPLIT_WIRED=n
CONFIG_ZMK_SPLIT_ESB=y
CONFIG_ESB_MAX_PAYLOAD_LENGTH=48
CONFIG_ZMK_POINTING=y
```

## Lossy motion (optional)

In `esb_shared.dtsi`.
Motion goes without ACK.
Motion from a dropped packet arrives with the next one.

```dts
#include <zephyr/dt-bindings/input/input-event-codes.h>
/ {
    esb_link {
        lossy-codes = <INPUT_EV_REL INPUT_REL_X>, <INPUT_EV_REL INPUT_REL_Y>;
    };
};
```
