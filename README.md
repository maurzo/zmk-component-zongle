### Zongle ZMK Module
This contains the zmk module definitions for Zongle, a super compact nRF52840 based dongle.

This branch is for the nRF52840 Zongle with ZMK v0.3.


### Usage in your ZMK config


#### Prerequisites
Add the following entries to your `config/west.yml`:
```diff
...
remotes:
+    - name: maurzo
+      url-base: https://github.com/maurzo
projects
+    - name: zmk-component-zongle
+      remote: maurzo
+      revision: v0.3-nrf52840
...
```

> **Note:** Match the `revision` to your dongle and ZMK version:
>
> | Dongle | ZMK v0.3 | ZMK main |
> |---|---|---|
> | nRF52840 | `v0.3-nrf52840` | `main` |
> | nRF52833 | `v0.3-nrf52833` | `v0.4-nrf52833` |

#### Configuring the dongle
```diff
include:
+   - board: zongle
+     shield: my_keeb_dongle

+   - board: zongle
+     shield: settings_reset
...
```
#### Bootloader
The firmware is linked to start at `0x1000`, so the bootloader must be flashed without a SoftDevice (the `_nosd.hex` image).

#### Recommendation for flashing new firmware
Add this combo ( change the key positions as you like ) to you keymap file to be 
able to enter bootloader mode on the dongle without having to press the physical button.    
Now by pressing the keys on the given positions simultaneously you can enter the bootloader mode.
```
        combos {
            compatible = "zmk,combos";
            // this allows for entering bootloader mode on the dongle with a key combo
            // otherwise one would have to press the very tiny reset button on the dongle
            reset{
                key-positions = <36 41>;
                timeout-ms = <100>;
                layers = <0>;
                bindings = <&bootloader>;
            };
```
