# Data Guidelines
Data should be one record per event with these columns:

- `id_col`: _USUBJID_
- `event_col`: _DOMAIN_
- `stdy_col`: _STDY_
- `endy_col`: _ENDY_
- `seq_col`: _SEQ_
- `site_col`: _SITE_
- `ongo_col`: _ONGO_

Single day events are distinguished in that the start day equals the end day.  Otherwise an event has a duration.