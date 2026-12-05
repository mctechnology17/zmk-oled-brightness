<!-- mc-follow-top:start -->
<div align="center">

  <a href="https://youtube.com/@mctechnology17">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mctechnology17/mctechnology17/blob/main/src/mctechnology_banner_dark.png?raw=true" />
      <img alt="MC Technology" width="420px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/mctechnology_banner_light.png?raw=true" />
    </picture>
  </a>
  <br>
  <a href="https://youtube.com/@mctechnology17"><img align="center" alt="MC Technology | YouTube" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/youtube.png" /></a>
  <a href="https://www.instagram.com/mctechnology17/"><img align="center" alt="MC Technology | Instagram" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/instagram.png" /></a>
  <a href="https://www.facebook.com/mctechnology17/"><img align="center" alt="MC Technology | Facebook" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/facebook.png" /></a>
  <a href="https://www.tiktok.com/@mctechnology17"><img align="center" alt="MC Technology | TikTok" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/tiktok.png" /></a>
  <a href="https://t.me/mctechnology17"><img align="center" alt="MC Technology | Telegram" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/telegram.png" /></a>
  <a href="https://discord.gg/7zs2fezBbv"><img align="center" alt="MC Technology | Discord" width="22px" src="https://github.com/mctechnology17/mctechnology17/blob/main/src/discord.png" /></a>

</div>
<!-- mc-follow-top:end -->

# ZMK OLED Brightness

Runtime brightness/contrast behaviors for ZMK display devices.

For standard Corne OLEDs using Zephyr's SSD1306 driver, brightness is handled as
display contrast. The SSD1306 driver implements `display_set_contrast()` and
returns `-ENOTSUP` for `display_set_brightness()`, so `&ol_brt` falls back to
contrast when no PWM backlight is configured.

For I2C SSD1306/SH1106 OLEDs, the module sends the same contrast command style
used by QMK: control byte `0x00`, command `0x81`, and value `0..255`. If that
direct I2C path is not available, it falls back to Zephyr's
`display_set_contrast()`.

For LCD/TFT displays with a physical backlight, enable
`CONFIG_ZMK_OLED_BRIGHTNESS_PWM_BACKLIGHT=y` and provide a `pwm-leds` child
labeled `disp_bl`. In that mode, `&ol_brt <0-100>` uses `led_set_brightness()`
like Prospector-style display backlights.

Example bindings:

```dts
&ol_con 0
&ol_cond
&ol_con 255
&ol_cons ZMK_OLED_CONTRAST_UP 16
&ol_cons ZMK_OLED_CONTRAST_DOWN 16
&ol_brt 50
&ol_brts ZMK_OLED_BRIGHTNESS_UP 10
&ol_brts ZMK_OLED_BRIGHTNESS_DOWN 10
&ol_pwr ZMK_OLED_POWER_TOGGLE
&ol_prof ZMK_OLED_POWER_PROFILE_LOW
```

`&ol_cond` uses `CONFIG_ZMK_OLED_BRIGHTNESS_DEFAULT`, which defaults to
Zephyr/ZMK's SSD1306 default contrast (`CONFIG_SSD1306_DEFAULT_CONTRAST`).

PWM backlight example:

```dts
/ {
    pwmleds {
        compatible = "pwm-leds";
        disp_bl: pwm_led_0 {
            pwms = <&pwm0 0 PWM_MSEC(1) PWM_POLARITY_NORMAL>;
        };
    };
};
```

Build module:

```sh
-DZMK_EXTRA_MODULES="/boards/zmk-config-modules-local/zmk-oled-brightness"
-DEXTRA_DTC_OVERLAY_FILE="/boards/zmk-config-modules-local/zmk-oled-brightness/examples/corne/oled_brightness.overlay"
```

See `examples/corne/oled_brightness.conf` and
`examples/corne/oled_brightness.keymap` for the config and keymap fragments
users should copy into their keyboard config.

## Brightness in percent (never 0)

With `CONFIG_ZMK_OLED_BRIGHTNESS_PERCENT=y`, `&ol_brt` and `&ol_brts` work in percent (1..100)
instead of raw contrast (0..255); the panel gets that percent of 255. A step goes to the next
multiple of its size, and under the smallest one comes `CONFIG_ZMK_OLED_BRIGHTNESS_PERCENT_MIN`
(default 1), never 0:

```
&ol_brts ZMK_OLED_BRIGHTNESS_DOWN 5    // 100 95 90 .. 10 5 1 DIM
&ol_brts ZMK_OLED_BRIGHTNESS_UP 5      // DIM 1 5 10 .. 95 100
```

DIM (`CONFIG_ZMK_OLED_BRIGHTNESS_PERCENT_DIM`, on by default; SSD1306 / SH1106 on I2C) is one
step under the lowest percent, kept as 0 ("0.1 %"): contrast 0 plus a short pre-charge and the
lowest VCOMH, the darkest the panel gives while still on (an SSD1306 is not put out by contrast 0).
How dark depends on the panel. Leaving DIM puts the panel's own pre-charge and VCOMH back.
Tried on a Corne with two 128x32 SSD1306 (05.12.2026): the difference to 1 % shows and the screen
still reads well indoors.

### No abrupt blackout any more

Without percent mode, a step of 16 out of 255 makes the screen jump, and at the bottom it seems
to go out. With it, lowering the brightness is smooth: 5 % at a time from 100 % down to 1 %, then
DIM, and the screen never goes out. At 1 % a 128x32 OLED takes about **+0.5-1 mA**, against about
**+3-6 mA** for the same screen at ZMK's normal brightness without this module.

## Battery life (approximations)

> **These numbers are approximations, not measurements.** They are worked out from typical
> currents (fictitious figures, not read on a meter). Each user should draw their own conclusions
> by trying the module on their own keyboard.

Assumed: a **110 mAh** battery in each half, nice!nano (nRF52840), a 128x32 SSD1306 OLED on each
half, ZMK v0.4 over Bluetooth. The screens were tried with **[zmk-nice-oled](https://github.com/mctechnology17/zmk-nice-oled)**.

| Setup | Battery, each half (approx.) |
|---|---|
| ZMK with this screen, without this module (normal brightness) | usually not even a week |
| zmk-oled-brightness at 1 % or DIM, with zmk-nice-oled | **2-3 weeks or more** \* |
| zmk-oled-brightness at 1 % or DIM, with ZMK's default status screen (no custom screen) | **about 2-4 weeks** \* |

\* With ZMK's idle on: the screen blanks while the keyboard is not used
(`CONFIG_ZMK_DISPLAY_BLANK_ON_IDLE`) and the board goes to sleep (`CONFIG_ZMK_SLEEP`).

Why the numbers move so much:

- An OLED draws current for every pixel that is on, and more the higher the contrast. Its
  controller and charge pump keep a few hundred µA whatever the contrast, so even DIM is not "no
  screen".
- ZMK alone (Bluetooth, no screen) averages about 0.1-0.3 mA on a central and well under 0.1 mA
  on a peripheral.
- A busy custom screen (animations, many pixels) wakes the processor and the I2C bus more often
  than ZMK's simple default screen: that is why the default screen lasts longer.

The easiest way to get your own number: write down the battery % of each half at the start and
at the end of a normal day, once at 1 % or DIM and once at full brightness.

## Versions, branches and tags

All my ZMK projects follow the same rules. The idea is that every project can be paired with ZMK in its different versions (v0.3, v0.4, ...), so you always know which branch or tag fits the ZMK version you use.

What to write as `revision:` in your `west.yml`:

| You want | `revision:` |
|---|---|
| The latest stable version | `main` |
| Stay on ZMK v0.3 | `zmk-v0.3` |
| The next ZMK (v0.4, Zephyr 4.1), in preparation | `zmk-v0.4` (this branch) |
| A fixed version that never changes | a tag, for example `v0.0.3` |

Branches:

- `main`: the stable version. It follows the newest ZMK version that the project supports. Today that is ZMK v0.3.
- `zmk-v0.3`: the line for ZMK v0.3. While `main` is on ZMK v0.3 both are the same. When `main` moves to a newer ZMK, this branch stays on ZMK v0.3 and keeps receiving fixes. The next lines are created the same way (`zmk-v0.4`, ...).
- `dev`: development. It can be broken at any time, do not use it for your keyboard.

Tags:

The third number of a tag is the ZMK version it is made for:

- `v0.0.3`: the common starting point of all my ZMK projects (Nov 18, 2026), for ZMK v0.3.
- `v0.0.3.1`, `v0.0.3.2`, ...: the next versions for ZMK v0.3, new features and fixes.
- `v0.0.4`, `v0.0.4.1`, ...: the versions for the next ZMK version (v0.4).
- A version that is still being tested carries a suffix, for example `v0.0.3.1-fix`.

Every release says which ZMK version it was tested with. The full list of changes is in [CHANGELOG.txt](CHANGELOG.txt).

## References and Thanks

This module was built after reviewing real ZMK display/backlight work from:

- Prospector ZMK module:
  https://github.com/carrefinho/prospector-zmk-module
  The `prospector_adapter/src/brightness.c` implementation showed the practical
  `pwm-leds` + `led_set_brightness()` path for physical LCD/TFT backlights.

- QMK Firmware:
  https://github.com/qmk/qmk_firmware
  The OLED driver under `drivers/oled/oled_driver.c` was the reference for the
  SSD1306/SH1106 contrast command path: command `0x81` followed by a `0..255`
  contrast value over I2C.

- RolioFirmware:
  https://github.com/MickiusMousius/RolioFirmware
  Its shield configuration uses ZMK backlight support with PWM-backed LEDs for
  display/backlight control.

- zmk-userspace:
  https://github.com/elpekenin/zmk-userspace
  Used by RolioFirmware and useful as a reference for extending ZMK behavior and
  hardware control patterns.

Thanks to those developers for publishing the projects that made this approach
easier to understand and adapt.

<!-- mc-follow:start -->
## Support this project

This is a personal project that I build in my free time. If it is useful to
you, the best way to help is to follow and subscribe:

[YouTube](https://youtube.com/@mctechnology17) · [Instagram](https://www.instagram.com/mctechnology17/) · [Facebook](https://www.facebook.com/mctechnology17/) · [TikTok](https://www.tiktok.com/@mctechnology17)

News and community: [Telegram](https://t.me/mctechnology17) · [Discord](https://discord.gg/7zs2fezBbv)

If you want to support it directly: [GitHub Sponsors](https://github.com/sponsors/mctechnology17) · [PayPal](https://www.paypal.me/mctechnology17)

I make videos about split keyboards, ZMK and open source (in Spanish, long
videos with English subtitles). Every follow and every subscription helps me a
lot and keeps me motivated to bring more to the open source community.

Thank you for every report and every issue: they make these projects better.
<!-- mc-follow:end -->
