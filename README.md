# USA PT Schedule

A static page (GitHub Pages) that shows the **Bookings** and **Schedule** tabs of the Sales Team Schedule sheet,
laid out exactly like the **Schedule** tab of the USA PT Gym Map (`Torin-Perkins/Interactible-gym-map`, as of Dec 3 2026):

- `style.css` is the gym map's stylesheet, copied unchanged; `index.html` uses the same markup and classes as its
  Schedule tab (`schedule.js` there).
- **Day view**: time runs down, one column per staff member, their shift shaded and each booking a block coloured by
  type (striped until the client confirms, ✓ when confirmed). Click a block for the client, flags and booking ID.
- **Week view**: per-person table of shifts, hours and bookings for each day, grouped by club.
- Filters: Company / Week / Club, AFMs & CSTs / FMs & Sr. FMs / Everyone, and name search. Tiles for sessions booked,
  upcoming confirmed, Fit Starts, Fit Starts confirmed and staff with bookings.

To refresh the look after the gym map changes, copy its `style.css` over this one.

## Data

The page loads the **Sales Team Schedule Database** Google Sheet automatically (`DEFAULT_SHEET` in `index.html`)
every time it opens, so it always shows the current tabs. Hit **Refresh** to pull again.
The sheet must stay shared as "Anyone with the link can view".

- Another sheet with the same tabs: open `?sheet=<SHEET_ID>` or paste its link under **Data source** (remembered in that browser).
- Offline: **Data source → Choose CSV files** and pick CSV exports of the `Bookings` and `Schedule` tabs.

Expected columns: Bookings — `Date, Start, End, Staff, Role, Booking Type, Client / Label, Flags, Club Grid(s), Booking ID`;
Schedule — `Date, Employee, Role, Shift Start, Shift End, Club (short)`.

## Publishing

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, pick the branch and `/ (root)`.
