# Meridian Orrery - ESP32 Solar System with Working Moon

![The finished orrery: eight planet rings and a zodiac ring around a pearl Sun on a round printed base](images/cover.jpg)

A desk-sized orrery that shows where all eight planets and the Moon really are today. The planets sit on nested printed rings around a pearl Sun. A single geared stepper turns the innermost ring, and small tabs on each ring catch the next one, so the motor can sweep the whole solar system round, find its zero point with a magnet and a reed switch, and then drop each planet off in its correct place with a short back-and-forth dance. A small gear on the Earth ring carries the Moon round the Earth. An ESP32-C3 works out the positions itself from a DS3231 clock, with no internet needed, and repeats the sequence once a day. Optional upgrades let you tap the Sun to make it move, or control it from a phone over its own Wi-Fi.

Remix of [The Meridian Orrery](https://www.instructables.com/Meridian-Orrery/) by illusionmanager, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository: the two sketches `meridian_orrery-instructable.ino` and `meridian_orrery_web_instr.ino` in `source/upstream/files/`, the ring artwork in `source/upstream/images/`, and the 14 print files in `print-files/`.

A desk orrery that shows where the eight planets and the Moon really are. Each planet is a pearl pin on its own printed
ring, and the rings sit in grooves around a pearl Sun. One small geared stepper motor turns the innermost (Mercury) ring.
Every ring has a small tab on the inside and one on the outside, so as Mercury turns it catches Venus, Venus catches
Earth, and so on, until the whole solar system and the zodiac ring move together. A magnet under the Saturn ring passes
over a reed switch in the base and gives the motor an exact zero point. From there the motor turns back and forth: it
drops Neptune at its position, reverses to drop Uranus, and works inwards until every planet is in place. The Moon is a
small steel ball on a 6-tooth gear that runs inside a 66-tooth ring on the Earth ring, so it goes round the Earth eleven
times for each turn of the Earth ring. An ESP32-C3 works out all positions itself from a DS3231 clock, with no internet,
and repeats the sequence once a day.

Design: The Meridian Orrery by illusionmanager, CC BY-NC-SA 4.0 — https://www.instructables.com/Meridian-Orrery/ .
This guide and parts list were written by Hawkridge; the print files and sketches are unchanged. This remix has not been
built and tested by Hawkridge yet.

### What you need

The Bill of Material lists every part with a link. In short:

- An ESP32-C3 Super Mini board (USB-C), without soldered headers.
- A GM1218-10BY micro stepper motor with worm gearbox (2-phase, 4 wires, 3 mm output shaft). Choose the **1:603**
  ratio. A 1:236 version also works and moves faster, but it is only just strong enough and needs very smooth rings.
- A TMC2209 stepper driver module (StepStick size, STEP/DIR pins).
- A small DS3231 clock module with a coin cell (the 5-pin "for Raspberry Pi" board: +, D, C, NC, -).
- A normally open glass reed switch (2 x 14 mm or smaller) and a small neodymium magnet, 2 mm across (2 x 5 mm, or two
  2 x 2 mm stacked).
- Pearl ball head pins in several colours (planets and Sun) and a 2 mm (or 1.5 mm) steel ball (the Moon).
- Three M3 x 10 mm self-tapping pan head screws for the bottom lid.
- 26 AWG silicone wire, a USB-A to USB-C data cable and a 5 V USB wall charger.
- PLA (about 150 g, plus a little of a second colour for the Saturn ring), super glue (cyanoacrylate), hot glue and
  sandpaper (or emery cloth) in 150, 240, 320 and 400 grit.
- Optional: a TTP223 touch sensor module for the "tap the Sun" upgrade.
- Tools: a 3D printer, a soldering iron, side cutters, a small file, tweezers, and a computer with the Arduino IDE.

### 1. Install the software and test the electronics first

Test the board, driver, clock and motor on the bench before anything is glued into the base.

1. Install the Arduino IDE (version 2) from https://www.arduino.cc/en/software .
2. Open **File > Preferences** and add this line to **Additional boards manager URLs**:
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
   Then open **Tools > Board > Boards Manager**, search for **esp32** by Espressif Systems and install it.
3. Open **Tools > Manage Libraries**, search for **RTClib** by Adafruit and install it (accept its dependencies).
4. Download the sketch `meridian_orrery-instructable.ino` from the GitHub repository (folder
   `source/upstream/files/`) and open it. The Arduino IDE asks to put it in a folder of the same name: say yes.
5. Near the top of the sketch, check the motor ratio. The line `#define STEPS_PER_DEGREE 33.52681` is for the 1:603
   motor. If you bought the 1:236 motor, put `//` in front of that line and remove the `//` in front of
   `#define STEPS_PER_DEGREE 13.11944`.
6. Plug the ESP32-C3 in with the USB data cable. Select **Tools > Board > esp32 > ESP32C3 Dev Module**, set
   **Tools > USB CDC On Boot** to **Enabled**, and pick the board's port.
7. Do the wiring in step 3 below with the parts loose on the bench, then click **Upload**.
8. Open **Tools > Serial Monitor** at **115200** baud. The orrery starts its first sequence straight away. Type `h` and
   press Enter for the list of commands.

If the upload fails, hold the **BOOT** button on the ESP32-C3, tap **RST**, release **BOOT** and upload again.

#### Serial commands

| Command | What it does |
|---|---|
| `h` or `?` | Show the command list. |
| `d` | Show the date and time in the clock. |
| `dDD-MM-YYYY HH:MM` | Set date and time, for example `d21-03-2027 18:30`. |
| `dDD-MM-YYYY` or `dHH:MM` | Set only the date or only the time. |
| `r` | Reset: turn clockwise until the magnet is found, then move to the zero position. |
| `s` | Set all planets and the Moon for the current date and time. |
| `p` | Print the planet angles and Moon phase for now. |
| a number, e.g. `5` or `-30` | Turn the Mercury ring by that many degrees. |

#### Bench test

- Type `d`. When the clock module is new, the sketch sets it to the time the sketch was compiled. If the time is wrong,
  set it with `dDD-MM-YYYY HH:MM`. The coin cell keeps it from then on.
- Type `r`. The motor must turn **clockwise** (seen from above, motor shaft up). If it turns the other way, swap the
  two lines `#define CLOCKWISE HIGH` and `#define COUNTERCLOCKWISE LOW` (so CLOCKWISE becomes LOW and
  COUNTERCLOCKWISE becomes HIGH) and upload again.
- Hold the magnet against the reed switch during the `r` turn: the Serial Monitor prints `zero detected`.
- If the motor hums but does not turn, raise `#define PULSE_TIME 58` to `100` and upload again.

### 2. Print and sand the parts

Print in PLA. The parts in the print files:

| File | Part | Notes |
|---|---|---|
| bottom_plate.stl | Top plate of the base with the ring grooves | Glued to the electronics base later. |
| electronics2.stl | Electronics base | Holds motor, boards and reed switch. |
| bottom-lid.stl | Bottom lid | Three counterbored screw holes. |
| mercury.stl | Centre (Mercury) ring with motor hub | Has its own built-in support inside the shaft hole: break it out carefully. |
| venus.stl, earth.stl | Venus and Earth rings | Print at 100 % infill so they sit well in their grooves. |
| mars.stl, jupiter.stl, saturn.stl, uranus.stl, neptune.stl | Outer planet rings | Support only under the small tabs. |
| zodiac.stl | Outer zodiac ring | Needs support. 0.16 mm layers, 0.22 mm first layer. |
| saturn-rings.stl | Saturn's ring | Print in a second colour. |
| gear6.stl | Moon gear (6 teeth) | 0.2 mm nozzle, or 0.33 mm line width with a 0.4 mm nozzle. |

Print tips from the original design:

- Print the planet rings and the zodiac ring in their file orientation and turn on ironing for a clean top surface.
- Make sure the slicer does not put the Z seam on the small tabs: a seam there weakens them.
- The Earth ring needs extra support in the hole for the Moon gear. Clean that hole up with a small file afterwards.
- Set the initial layer horizontal expansion (elephant foot compensation) to about -0.3 mm.

Then sand. The rings must run very smoothly, so this is the longest step. Sand the rings and the grooves with 150,
240, 320 and finally 400 grit, and remove every trace of Z seam and elephant foot. Test each ring in its groove: give it
a push and it should turn by itself for at least two full turns. If it stops sooner, keep sanding.

### 3. Wiring

Remove the pin headers from the DS3231 module and the TMC2209 driver (or buy them without) so everything lies flat in
the base. Solder short 26 AWG wires directly to the pads. Leave the reed switch wires long enough to reach the right-hand
screw pillar of the base.

| From | To | Notes |
|---|---|---|
| ESP32-C3 GPIO1 | TMC2209 DIR | |
| ESP32-C3 GPIO2 | TMC2209 STEP | |
| ESP32-C3 GPIO3 | TMC2209 EN | Low = motor on, the sketch switches it off between moves. |
| ESP32-C3 3.3V | TMC2209 VDD | Logic supply of the driver. |
| ESP32-C3 5V | TMC2209 VM | Motor supply, straight from USB. |
| ESP32-C3 GND | TMC2209 GND (both pins) | |
| TMC2209 1A, 1B, 2A, 2B | Stepper motor wires | One coil on 1A/1B, the other on 2A/2B. |
| ESP32-C3 GPIO8 | DS3231 D (SDA) | |
| ESP32-C3 GPIO9 | DS3231 C (SCL) | |
| ESP32-C3 3.3V | DS3231 + | |
| ESP32-C3 GND | DS3231 - | NC stays free. |
| ESP32-C3 3.3V | Reed switch, one lead | |
| ESP32-C3 GPIO10 | Reed switch, other lead | The sketch uses the internal pull-down. |

Leave the TMC2209 pins MS1, MS2, UART and NC unconnected. With MS1 and MS2 open the driver runs at 8 microsteps, which is
what the sketch expects (`MICRO_STEPS 8`).

The motor wire colours vary between batches. To find a coil pair, measure with a multimeter: the two wires of one coil
show a few tens of ohms between them, wires of different coils show no connection. If the motor only shakes, swap the
two wires of one coil.

The driver's small potentiometer sets the motor current. Turn it fully **counter-clockwise** for the most current: this
tiny motor at 5 V cannot draw more than its coils allow.

### 4. Assemble the base

1. Push the motor shaft up through the centre hole of the bottom plate from below; this lines the bottom plate and the
   electronics base up. Then glue the bottom plate onto the electronics base with a few small drops of super glue.
2. Lay the reed switch in the small slot on top of the right-hand screw pillar (the one under the screw hole). Bend its
   leads carefully close to the end, never at the glass.
3. Fit the ESP32-C3 so its USB-C socket lines up with the opening in the side wall.
4. Run the bench test again (`r` and `s`). When everything works, fix the motor, the boards and the reed switch with
   hot glue.
5. Put the bottom lid on and fix it with three M3 x 10 mm self-tapping screws. They cut their own thread in the plastic;
   do not overtighten them. A screw with a washer head may sit on top of the 6 mm recess instead of inside it; that is fine.

### 5. Planets, Moon and Sun

1. Cut eight pearl pins to about 7 mm below the head and glue each one into the small hole on top of its ring with a
   drop of super glue on the underside. Pick colours you like; the original uses a large white pearl for the Sun.
2. Saturn: slide the printed Saturn ring over its pin before gluing, and add a drop of glue at the back.
3. The magnet goes into the hole in the bottom of the Saturn ring. The hole is 2.5 mm wide and about 5.5 mm deep: use a
   2 x 5 mm cylinder magnet, or stack two 2 x 2 mm magnets, and fix it with a drop of super glue.
4. Earth and Moon: glue the steel ball onto the side of a dark blue pin; that ball is the Moon. File the opening for the
   Moon gear smooth. The pin goes through the top hole of the Earth ring, through the 6-tooth gear and into the shallow
   hole below. **Do not glue the gear to the pin**: it is a friction fit, so you can set the Moon later. Check that the
   gear turns freely and easily in its groove; open the hole with a small drill if it binds.
5. Put the Sun pin in the centre of the Mercury hub.

### 6. Put it together and calibrate the Moon

1. Fit the rings from the inside out. Put each ring in with the side with the tabs going in first. You may need to turn
   the zodiac ring a little before it drops into place.
2. Send `r`. The motor turns clockwise, picks up all the rings and the zodiac ring, and after about six turns or less the
   Serial Monitor prints `zero detected`.
3. When the reset has finished, hold the Earth ring still and turn the Moon on its friction fit until it points straight
   at the Sun (New Moon).
4. Send `s`: the orrery sets all planets and the Moon for the current date and time.

Without the magnet and reed switch the planets still work, but the Moon is no longer correct. To recalibrate later
without a computer, wait for a full or new Moon, hold the Earth ring and turn the Moon to the real phase.

### 7. Daily use

Power the orrery from the 5 V USB charger and the USB cable. At every start it runs the full sequence, which takes a few
minutes. After that it repeats the sequence once a day when the clock reaches 12:00 (noon). In between, the motor is
switched off and the orrery is silent.

The sketch treats the clock time as the time for its planet calculation. Set the clock to your local time; the
difference to universal time only shifts the Moon by about half a degree per hour of time zone.

### 8. Decoration

The original rings carry engraved planet and zodiac names with tick marks every 10 degrees; the artwork is in the GitHub
repository (`source/upstream/images/step07-01-FII7TE2MODBIVU5.png` and `step07-02-FFHDRRVMODBIVUW.png`, scaled to a
120 mm square). Without a laser you can paint, use small stickers or print labels. To find the right places, send `r`:
when it stops, every planet sits on the line between Aries and Pisces (the March equinox, 0 degrees). Then send `-10`
again and again and mark each 10 degree step.

### 9. Optional upgrade: tap the Sun

With a TTP223 touch sensor you can start the sequence by touching the Sun.

1. Use a metal Sun (a metal stud earring or a metal-head pin) instead of a pearl.
2. Wire the TTP223: VCC to 3.3V, GND to GND, signal (I/O) to GPIO4.
3. Run a thin wire from the sensor's touch pad to one of the brass pillars of the motor gearbox. The Sun pin touches the
   motor shaft, so the Sun becomes the touch button.

The same sketch supports this: a short tap (under half a second) runs the sequence.

### 10. Optional upgrade: control it from your phone

The second sketch, `meridian_orrery_web_instr.ino`, adds a small web page. It works with or without the touch sensor.

1. Open it and remove the `//` in front of `#define HAS_WEBSERVER` near the top.
2. **Set a user name and password**: fill in `#define WEB_USERNAME "..."` and `#define WEB_PASSWORD "..."`. If you
   leave them empty, anyone in Wi-Fi range can move or reset your orrery.
3. Check the motor ratio and direction settings as in step 1, then upload.
4. On your phone, join the Wi-Fi network **Meridian Orrery** (it has no internet; that is normal) and open
   `http://192.168.4.4`. The page shows what the orrery is doing, can reset it, and can show the sky for any date you
   choose. Firefox handles the date picker better than Chrome for distant years.

### Troubleshooting

- **Couldn't find RTC** in the Serial Monitor: check the D (GPIO8) and C (GPIO9) wires and the 3.3V/GND wires of the
  clock module.
- **Motor hums or stutters**: raise `PULSE_TIME` (try 100), turn the driver potentiometer fully counter-clockwise, use a
  good 5 V charger and a short USB cable. Sand any ring that does not spin freely.
- **Motor runs the wrong way on `r`**: swap the CLOCKWISE and COUNTERCLOCKWISE values (step 1).
- **No `zero detected`**: the magnet must be in the Saturn ring and the reed switch in the slot on the right-hand pillar.
  Check the reed switch with a multimeter while you hold the magnet next to it.
- **A planet lands slightly off**: if Neptune is not exactly on the Aries/Pisces line after `r`, adjust
  `ZODIAC_OFFSET` (0 to 359) in the sketch. The comments at the top of the sketch explain how to fine-tune the
  `engage` values for each ring.
- **Rings get stuck while being pushed**: sand the ring and its groove again and make sure the tabs have no seam or
  stringing.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-meridian-orrery-esp32-planetarium/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=meridian-orrery-esp32-planetarium)
- [Bill of Material (PDF)](docs/Meridian%20Orrery%20-%20ESP32%20Solar%20System%20with%20Working%20Moon%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Meridian%20Orrery%20-%20ESP32%20Solar%20System%20with%20Working%20Moon%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 14 print files (STL): base plate, electronics base and lid, the eight planet rings, the zodiac ring, the Saturn ring and the Moon gear, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`EFHGYTUMNGJWQ1Y, modified 2026-07-07`): the STL files and both sketches in `files/`, and the author's photos and ring artwork in `images/`. Unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: illusionmanager, The Meridian Orrery - https://www.instructables.com/Meridian-Orrery/ (Instructable `EFHGYTUMNGJWQ1Y, modified 2026-07-07`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, sketches and photos were published by illusionmanager under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The RTClib library (Adafruit) is installed from the Arduino Library Manager and is not included.

Changes in this repository: a new build guide (upload and bench test first, printing and sanding, a wiring table checked against the sketch, assembly, Moon calibration, daily use, the optional touch and web upgrades, troubleshooting) and a Bill of Material with current US-available parts that names the motor type and ratio, the lid screws and the magnet and ball sizes. Print files and sketches unchanged.
