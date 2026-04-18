# Keychron K8 Version 2 — Custom QMK Keymap Build Notes

This directory contains my custom QMK keymap for:

- **Keyboard:** `keychron/k8_version_2/ansi/rgb`
- **Keymap:** `pavel_hyper`

This keymap is built against the **Keychron QMK fork** for the K8 Version 2 target.

## What this keymap does

- `F1-F12` are on the **base layer**
- media keys are on the **Fn layer**
- `Caps Lock` is:
  - **tap** → `Caps Lock`
  - **hold** → `NAV` layer
- on the `NAV` layer:
  - `H / J / K / L` → arrow keys
  - `F` → `Escape`
- all other keys on `NAV` are transparent, so normal modifiers like `Shift`, `Ctrl`, `Option`, and `Command` continue to work from the active base layer

## 1. Update the repository and submodules

Run this from the root of the repository before building:

```bash
git pull --rebase
git submodule update --init --recursive
```

## 2. Set build variables

```bash
export KB=keychron/k8_version_2/ansi/rgb
export KM=pavel_hyper
```

## 3. Create a new keymap directory

You do not need this for normal work on this keymap, but if you want to create another one from scratch:

```bash
qmk new-keymap -kb "$KB" -km "$KM"
```

## 4. Files to edit

```text
keyboards/keychron/k8_version_2/ansi/rgb/keymaps/pavel_hyper/config.h
keyboards/keychron/k8_version_2/ansi/rgb/keymaps/pavel_hyper/keymap.c
keyboards/keychron/k8_version_2/ansi/rgb/keymaps/pavel_hyper/rules.mk
keyboards/keychron/k8_version_2/ansi/rgb/keymaps/pavel_hyper/README.md
```

## 5. Sanity-check the environment

```bash
qmk doctor
```

## 6. Lint the keymap

```bash
qmk lint -kb "$KB" -km "$KM" --strict
```

## 7. Compile the firmware

```bash
qmk compile -kb "$KB" -km "$KM"
```

If something looks stale after changing build options, clean and rebuild:

```bash
make clean
qmk compile -kb "$KB" -km "$KM"
```

## 8. Where to find the compiled firmware

QMK copies the compiled firmware into the root `qmk_firmware` directory.

For this keymap, the output will usually be:

```text
keychron_k8_version_2_ansi_rgb_pavel_hyper.bin
```

In general, look for a file named like:

```text
<keyboard>_<keymap>.bin
```

## 9. Flash with QMK Toolbox

QMK Toolbox is the recommended GUI path for flashing a local firmware file.

### Flash sequence

1. Move the keyboard to **Cable / Wired** mode.
2. Open **QMK Toolbox**.
3. Load the compiled `.bin` firmware file.
4. Put the keyboard into bootloader / DFU mode:
   - either hold **Esc** while plugging in the cable,
   - or use the **reset button under the space bar** while connecting the cable.
5. Wait for the bootloader device to appear.
6. Click **Flash**.
7. Do **not** disconnect the keyboard while flashing.
8. After flashing, reconnect if needed and test the keymap.

## 10. Recovery / reset notes

### Factory reset

```text
Fn + J + Z (hold for 4 seconds)
```

### Re-enter bootloader

Use either of these:

- switch to **Cable** mode, then hold **Esc** while plugging in the USB cable
- or press the **reset button under the space bar** while connecting

## 11. My normal workflow

```bash
export KB=keychron/k8_version_2/ansi/rgb
export KM=pavel_hyper

git pull --rebase
git submodule update --init --recursive

qmk doctor
qmk lint -kb "$KB" -km "$KM" --strict
qmk compile -kb "$KB" -km "$KM"
```

## 12. Reference make command (but it may fail due to missing libs in $PATH)

Equivalent build command:

```bash
make keychron/k8_version_2/ansi/rgb:pavel_hyper
```
