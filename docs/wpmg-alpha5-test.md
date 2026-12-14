# WPM G alpha 5 hardware test

For an ISG-connected WPM G only. This build never writes WPM G registers and
does not support the direct Genesis port. It requires Home Assistant 2026.12.0
or newer (the minimum in `hacs.json`).

## What changed since alpha 4

- New: compressor, DHW and external additional heater operating hours
  (disabled by default, enable them to compare with the display).
- The start delay is now a countdown in seconds ("Start delay remaining time")
  instead of an on/off status. The old status entity is removed on the first
  start.
- Compressor output stage and compressor speed are divided by 100, so 4165 %
  now reads 41.65 %.
- "Evaporation temperature in high pressure range" is now "Condensation
  temperature", and "Condensation temperature in low pressure range" is now
  "Evaporation temperature". Both keep their entity id and history.
- A block the controller refuses is no longer re-read from an earlier address.

## Install and roll back

1. Back up `/config/custom_components/stiebel_eltron_isg`.
2. Install the beta ZIP from the alpha 5 release, for example by replacing the
   directory's contents with `stiebel_eltron_isg.zip`.
3. Restart Home Assistant.
4. Keep your existing WPM G entry; its entities and settings carry over. For a
   new entry, select **WPM G (experimental, read-only)** in the setup form.
5. Enable any of the additional numeric and status entities you want to
   compare. The six original temperatures are enabled by default.

To roll back, restore the backed-up directory and restart Home Assistant. Alpha
4 does not know the new operating-hour and start-delay entities; they stay
unavailable until you remove them or install alpha 5 again.

## What to report

- Do the operating hours match the display page "Betriebszeit"?
- With the compressor running: does the compressor speed match the display,
  and is the output stage plausible?
- Does the start delay count down after the compressor stops?
- Do the values keep updating over several hours, and after a normal Home
  Assistant restart?
- Does the Home Assistant log contain a line from `pystiebeleltron` saying the
  controller does not serve a block (logged at info level, so enable info
  logging for `pystiebeleltron` before the restart), or a warning that it
  refused a block it answered before? Quote it. Entities of a block that is not
  served are unavailable.
- Download the integration diagnostics and inspect them for private
  information before sharing. They list the cached values, the optional blocks
  the library dropped, whether the last update succeeded and, if it failed, the
  exception class only. They make no Modbus request.

There are 59 numeric and 93 status or notification fields; see
[register coverage](wpmg-register-coverage.md).
