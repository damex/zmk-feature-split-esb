# Mouse

Mouse reports to one dongle on pipe 0.
Mouse motion rides one `zmk,input-split` as input events.

## Shared devicetree

Every device includes `esb_shared.dtsi`.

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

Central. Enables mouse listener.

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

Peripheral. Claims pipe 0, binds sensor.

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

Add to `esb_shared.dtsi`.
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
