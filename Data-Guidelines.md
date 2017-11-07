# Data Guidelines

Data should be one record per event with these columns:

id_col: USUBJID
event_col: DOMAIN
stdy_col: STDY
endy_col: ENDY
seq_col: SEQ
site_col: SITE
ongo_col: ONGO
Single day events are distinguished in that the start day equals the end day. Otherwise an event has a duration.