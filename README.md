# Bookings grid view

A static page (GitHub Pages) that shows the **Bookings** tab of the sales-team schedule sheet as a calendar grid:
one row per staff member, each booking as a block coloured by booking type, on top of the person's scheduled shift
from the **Schedule** tab.

- **Day view**: time ruler across the top; blocks show the client or label and the time. Click a block for full details.
- **Week view**: each person × each day, with a booking count per day; click a day heading to open it.
- Filters: week, club, booking type (click the legend), sort order, and a "Hide client names" switch for screen sharing.
- Striped blocks are Fit Starts not yet confirmed; a red outline means two bookings overlap for the same person.

## Data

The page loads the **Sales Team Schedule Database** Google Sheet automatically (`DEFAULT_SHEET` in `index.html`)
every time it opens, so it always shows the current tabs. Hit **Refresh** to pull again.
The sheet must stay shared as "Anyone with the link can view".

- Another sheet with the same tabs: open `?sheet=<SHEET_ID>` or paste its link under **Data source** (remembered in that browser).
- Offline: **Data source → Choose CSV files** and pick CSV exports of the `Bookings` and `Schedule` tabs.

Expected columns: Bookings — `Date, Start, End, Staff, Role, Booking Type, Client / Label, Flags, Club Grid(s), Booking ID`;
Schedule — `Date, Employee, Role, Shift Start, Shift End, Club (short)`.

Styling matches the USA PT Gym Map (navy bar, striped title band, red accents, Big Shoulders Display / Barlow).

## Publishing

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, pick the branch and `/ (root)`.
