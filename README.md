# seed_emielvangoor_toogit

Seed-data repository for the "Live Economic Calendar" indicator on Tesseract Pro.
Each `data/TOODEGREES_FOREX_FACTORY_SLOT_N.csv` row is one day
(`YYYYMMDDT,o,h,l,c,v`); the five values are digit-packed Forex Factory events
(`DCHHMMI%T`: day-of-week, currency, HHMM New York time, impact, event-title id),
placed on the row dated 7 days before the event. `999` = empty slot.
Generated from the public Forex Factory calendar feed.
