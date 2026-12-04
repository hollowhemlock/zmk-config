# Troubleshooting

## Right half lags or stalls before sending a key (wireless)

**Symptom:** keys on the right half (the split peripheral) occasionally hang
for a moment before the character appears. The left half is fine. Seen on
plain keys such as `I` on QWERTY, not just home-row mods or combos.

**Fix that worked (2026-12):** re-pair the keyboard with Windows while the
right half is off.

1. In Windows, open **Settings → Bluetooth & devices → Devices**, find the
   keyboard, and choose **⋯ → Remove device**.
2. Switch the **right half off**.
3. Pair the keyboard again from Windows with only the left half powered on.
   - If Windows doesn't see it, clear the current Bluetooth profile on the
     keyboard first: hold the Sys combo (`F`+`G` or `H`+`J`) and press the
     `Z` position (`&bt BT_CLR`), then pair again.
4. Once Windows shows it as connected, switch the right half back on.

### Already ruled out

These were checked before the fix above and did **not** resolve it:

- **Battery:** right half measured 4.07 V (healthy; a LiPo is ~4.2 V full,
  charge below ~3.6 V).
- **Re-pairing the two halves:** flashing `settings_reset` to both halves,
  then the normal firmware. `just build cradio` builds the reset image too;
  it lands in `firmware/settings_reset-nice_nano_v2.uf2`.
- **Keymap timing:** on QWERTY, `I` is a plain key; its only delay is the
  `star` combo window (35 ms), too short to feel like a hang. Home-row mods
  (`J K L '`) do send on release, so a stall limited to those keys is
  expected behavior rather than this problem.

### If it comes back

- Move the left half (or its cable) away from USB 3 ports, hubs and drives,
  and keep the two halves in line of sight.
- Untried firmware option: `CONFIG_ZMK_BLE_EXPERIMENTAL_CONN=y` in
  `config/cradio.conf` switches the radio to the slower, more
  interference-tolerant 1M PHY (see `zmk/app/Kconfig`). Reflash both halves.
- The split link timing (`ZMK_SPLIT_BLE_PREF_INT` = 6, i.e. 7.5 ms) is
  already at its fastest default; tuning it is unlikely to help.
