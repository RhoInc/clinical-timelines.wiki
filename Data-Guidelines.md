# Data Guidelines
Data should be one record per event with these columns:

- `id_col`: _USUBJID_
- `event_col`: _DOMAIN_
- `stdt_col`: _STDT_

or
- `stdy_col`: _STDY_
- `endt_col`: _ENDT_

or
- `endy_col`: _ENDY_
- `seq_col`: _SEQ_

Timepoints (single day events) are distinguished from time intervals (multi-day events) in that the start day equals the end day.