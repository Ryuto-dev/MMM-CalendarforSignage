# MMM-CalendarforSignage

**English** | [日本語](README.ja.md)

A [MagicMirror²](https://magicmirror.builders/) module that brings the feeling of the family wall
calendar in the living room to a screen: it reads shared **iCal (.ics)** feeds and draws them as a
full-screen calendar built to be read from across the room, like a digital signage panel.

It was written from scratch for one purpose: keeping a Full HD monitor on the wall as an
**always-on family calendar**, inspired by
[MMM-CalendarExt3](https://github.com/MMRIZE/MMM-CalendarExt3) and
[MMM-MyGCalendar](https://github.com/johnster000/MMM-MyGCalendar).

- **Full-screen only** — designed for `position: "fullscreen_below"` / `"fullscreen_above"`
- **iCal (.ics) URL** as the data source (Google Calendar public or private URL, iCloud, Outlook, …)
- **Large text, high contrast, simple modern design** for a wall calendar viewed from 2–3 m away
- **Month grid** plus a sidebar with a **clock**, **today's events**, **upcoming events** and a
  **calendar colour legend**

![Layout preview](screenshot.png)

---

## Concept

This module is not meant to be touched (there is no touch UI, no modals). Like a paper calendar on
the wall, it is simply **always there**, so a glance tells you what is happening today, this week and
for the rest of the family.

- A large month grid showing where today is and what the week holds
- A side panel with the clock, today's events and the next few days at a glance
- One colour per calendar (family member or purpose), with a legend

---

## Requirements

- MagicMirror² (any recent version)
- Node.js — the same runtime MagicMirror² itself uses
- [`node-ical`](https://www.npmjs.com/package/node-ical), installed with `npm install`

---

## Installation

```bash
cd ~/MagicMirror/modules
git clone https://github.com/Ryuto-dev/MMM-CalendarforSignage.git
cd MMM-CalendarforSignage
npm install
```

## Update

```bash
cd ~/MagicMirror/modules/MMM-CalendarforSignage
git pull
npm install
```

Then **restart MagicMirror²** so the updated `node_helper.js` is loaded; reloading the mirror page
alone is not enough.

---

## Getting an iCal (.ics) URL (Google Calendar example)

1. Open [Google Calendar](https://calendar.google.com)
2. Open the target calendar's **⋮ → Settings and sharing**
3. Scroll down to **"Integrate calendar"**
4. Copy the **"Public URL to this calendar"** (iCal format) if the calendar is public, otherwise the
   **"Secret address in iCal format"**:
   ```
   https://calendar.google.com/calendar/ical/xxxx%40group.calendar.google.com/private-xxxxxxxx/basic.ics
   ```
5. Paste it into `url` in `config.js`

> **Note:** a secret iCal address works like a password. Do not share it with anyone else, and do not
> commit it to a public repository.

Any other calendar service (iCloud, Outlook, …) works the same way as long as it can export an iCal
URL.

---

## Configuration

Register the module in the `modules` array of `config/config.js`, **always with a full-screen
position**:

```javascript
{
  module: "MMM-CalendarforSignage",
  position: "fullscreen_below", // "fullscreen_above" also works; other positions are not supported
  config: {
    calendars: [
      {
        name: "Family",
        url: "https://calendar.google.com/calendar/ical/xxxx%40group.calendar.google.com/private-xxxx/basic.ics",
        color: "#5B9DFF"
      },
      {
        name: "Dad",
        url: "https://calendar.google.com/calendar/ical/father%40example.com/private-xxxx/basic.ics",
        color: "#33B679"
      }
    ],
    locale: "en-GB",
    sidebarPosition: "right",
    upcomingDays: 5,
    maxEventsPerDay: 4,
    theme: "dark",
    colorRules: [
      { keyword: "Birthday", color: "#E91E63" },
      { keyword: "Bin|Rubbish|Garbage", color: "#8E24AA" }
    ]
  }
}
```

A full sample configuration is in [`example/config.sample.js`](example/config.sample.js) (the comments
there are in Japanese).

### Options

| Option | Default | Description |
| --- | --- | --- |
| `calendars` | `[]` | Array of `{ name, url, color }` — the iCal sources to display. |
| `updateInterval` | `600000` (10 min) | How often the iCal feeds are fetched again (ms). |
| `viewMode` | `"month"` | `"month"` (month grid, classic) or `"2weeks"` (large two-week view). Existing configs without this key keep the month view. |
| `twoWeekDays` | `14` | Number of days shown in two-week mode (14 by default). |
| `weekStartsOnMonday` | `false` | `true` lays out the month grid with Monday as the first column. |
| `sidebarPosition` | `"right"` | Side of the clock / event panel: `"left"` or `"right"`. |
| `upcomingDays` | `5` | Number of days (after today) listed in the "upcoming events" panel. |
| `maxEventsPerDay` | `4` | Maximum events per day cell; the rest collapse into a `+N` badge. Default for both view modes. |
| `maxEventsPerDayTwoWeeks` | `null` | Events per day cell in two-week mode only. When `null`, `maxEventsPerDay` is used (backwards compatible). |
| `showLegend` | `true` | Show the per-calendar colour legend. |
| `showSeconds` | `false` | Show seconds on the clock. |
| `theme` | `"dark"` | `"dark"` or `"light"`. |
| `colorRules` | `[]` | Override the colour by title keyword: `[{ keyword, color }]`. |
| `locale` | `"ja-JP"` | Locale used for date and time formatting (set e.g. `"en-GB"` for English). |
| `fadeSpeed` | `800` | Fade speed when the data refreshes (ms). |
| `debug` | `false` | Reserved for extra diagnostics in the browser console (not used yet). |

### Two-week mode

A large-format view aimed at a 28-inch Full HD screen watched from about 3 m. The features and layout
stay the same as the month view; only the displayed period changes — this week (top row) and next week
(bottom row), starting on Sunday — with larger type and bigger cells.

```javascript
{
  module: "MMM-CalendarforSignage",
  position: "fullscreen_below",
  config: {
    calendars: [ /* same as the month view */ ],
    viewMode: "2weeks",   // add only this; everything else is optional and backwards compatible
    // twoWeekDays: 14,              // only if you want a different number of days
    // maxEventsPerDayTwoWeeks: 6,   // only to show more events per cell in two-week mode
  }
}
```

- Configs without `viewMode` keep the month view, unchanged (backwards compatible).
- Spelling variants such as `"2week"`, `"twoweeks"` and `"twoWeeks"` are accepted as `2weeks`.
- The header shows the period plus a badge (`今週・来週` for 14 days, or `N日間` for another length).
- Two-week mode always starts on Sunday so it stays aligned with the weekday header
  (`weekStartsOnMonday` only affects the month view).
- Event chips in two-week mode are cards with "start time – end time" and a title of up to two lines,
  so roughly 10–12 characters stay readable; the month view keeps its single-line chips.

### `colorRules`

iCal feeds (Google Calendar exports in particular) often carry no per-event colour, so you can
override the colour of an event by matching its **title with a regular expression (case-insensitive)**.
Rules are evaluated from top to bottom and the first match wins.

Colour priority: **the iCal `COLOR` property** (on sources that provide it) → **a matching
`colorRules` entry** → **the calendar's default colour (`calendars[].color`)**.

---

## Screen layout

```
┌──────────────────────────────────────────┬─────────────────┐
│                                          │ 14:32           │
│              September 2026              │ Mon, Sep 7      │
│   Sun  Mon  Tue  Wed  Thu  Fri  Sat      │─────────────────│
│  ┌───┬───┬───┬───┬───┬───┬───┐           │ Today           │
│  │   │   │   │ 1 │ 2 │ 3 │ 4 │           │ • 10:00 Checkup │
│  ├───┼───┼───┼───┼───┼───┼───┤           │─────────────────│
│  │ 5 │ 6 │ *7│ 8 │ 9 │ 10│ 11│           │ Upcoming        │
│  ├───┼───┼───┼───┼───┼───┼───┤           │ 9/8 (Tue)       │
│  │ 12│ 13│ 14│ 15│ 16│ 17│ 18│           │ • Bin day       │
│  └───┴───┴───┴───┴───┴───┴───┘           │                 │
│                                          │─────────────────│
│                                          │ ● Family        │
│                                          │ ● Dad           │
└──────────────────────────────────────────┴─────────────────┘
```

`*` marks today (highlighted in the real UI).

- **Main**: the month grid. Today's cell is highlighted and each cell shows its events as chips.
- **Side**: clock / today's events / upcoming events (further days are abbreviated) / calendar
  legend.

`sidebarPosition: "left"` mirrors the layout.

> **Interface language:** dates and times are formatted with the `locale` option, but a few labels are
> currently Japanese only: the weekday header (`日 月 火 …`), the panel headings (`今日の予定`,
> `直近の予定`, …) and the `日` day suffix in the two-week header. The diagram above shows them in
> English for readability.

---

## Credits

Inspired by [MMM-CalendarExt3](https://github.com/MMRIZE/MMM-CalendarExt3) and
[MMM-MyGCalendar](https://github.com/johnster000/MMM-MyGCalendar).

## License

[MIT](LICENSE)
