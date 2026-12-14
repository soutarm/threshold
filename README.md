# Threshold Hearing Test

A browser hearing test that plays pure tones to each ear and plots the results on an audiogram.

- Tone levels follow the ISO 226 equal-loudness contours (the modern Fletcher Munson curves).
- Levels are corrected for the frequency response of the headphones or speakers in use, detected from the browser where possible or chosen from a list.
- Optional age and sex add the typical range for that age (ISO 7029 medians; the spread is approximate).
- Results can be shared as an anonymised link, kept in a local history with optional sleep notes, and retested one tone at a time.
- Includes a tone generator with equal-loudness and device corrections.

Everything runs in the browser. Results and history are stored only in your browser's local storage.

This is not a clinical hearing test. The system is uncalibrated, so results are relative hearing levels that show the shape of your hearing and differences between ears.

## Data credits

- Equal-loudness contours: ISO 226:2003. Age norms: ISO 7029 medians.
- Beyerdynamic DT 990 Pro profile: measurement by oratory1990, via [AutoEQ](https://github.com/jaakkopasanen/AutoEq) (MIT licence), compared with AutoEQ's "Diffuse field GRAS KEMAR" target, which is also used to compensate uploaded raw headphone measurements.
- Other device profiles are approximate averages for each device type.

Custom devices can be added from a frequency response file (CSV or TXT with frequency in Hz and level in dB, such as AutoEQ result files or Room EQ Wizard exports). They are stored only in your browser.
