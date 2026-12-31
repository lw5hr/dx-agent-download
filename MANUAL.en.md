# DX Agent — User manual

*Version 0.4.21 · Made by Diego – LW5HR · Collaborators: **Javi – LU5FF** (QA Product Advocate), Franco – LU2PWY, Juan Pablo – LU9HVR, Gustavo – LU7HW, Daniel – LU1HLH · [Versión en castellano](MANUAL.es.md)*

DX Agent watches the DX cluster and the Reverse Beacon Network (RBN), checks every station
spotted against your log, and tells you when one you still need is on the air: a new country,
a new band or mode, a DXpedition that adds something, or a station on your watchlist. It runs
on your PC and you use it from your web browser.

Contents:

1. [What you need](#1-what-you-need)
2. [Install and open it](#2-install-and-open-it)
3. [First setup](#3-first-setup)
4. [The screen](#4-the-screen)
5. [Alerts](#5-alerts)
6. [Tune the radio and pass the call to your logger](#6-tune-the-radio-and-pass-the-call-to-your-logger)
7. [Let DX Agent see your QSOs at once](#7-let-dx-agent-see-your-qsos-at-once)
8. [DXpeditions](#8-dxpeditions)
9. [Activations: POTA, SOTA, IOTA...](#9-activations-pota-sota-iota)
10. [The map](#10-the-map)
11. [CQ DX Marathon](#11-cq-dx-marathon)
12. [LoTW](#12-lotw)
13. [DX Agent's logbook](#13-dx-agents-logbook)
14. [Updating to a new version](#14-updating-to-a-new-version)
15. [Common problems](#15-common-problems)
16. [Help and contact](#16-help-and-contact)

---

## 1. What you need

- **Windows 10 or 11, Linux (x86_64) or a Mac (Apple Silicon or Intel).** The package brings
  everything it needs (Python included): nothing to install.
- **An internet connection**, for the spots and the DXpedition, country and LoTW lists.
- **Your log**, in one of two ways:
  - an **ADIF** file your logging program writes: Log4OM's backups, for example, or an ADIF
    export from any other logger;
  - or your **LoTW** account, if you have no ADIF file: DX Agent downloads every QSO you
    uploaded there;
  - or nothing yet, if you're starting from scratch: DX Agent creates a new log for you
    (section 3);
  - or **DX Agent's logbook**: DX Agent keeps your log itself, uploads it to LoTW,
    Club Log and QRZ.com, and downloads your LoTW and QRZ.com confirmations (section 13).
- Optional: your **LoTW password**, so DX Agent knows what you have confirmed even when your
  logger isn't synced with LoTW.

## 2. Install and open it

**The easiest way on Windows: the installer** (from 1.0.0). Download the latest
`dx-agent-<version>-win64-setup.exe` from the
[Releases](https://github.com/lw5hr/dx-agent-download/releases/latest) page (on
[the download page](https://lw5hr.github.io/dx-agent-download/) the button already gives it to you
on Windows) and open it. It installs DX Agent for your user, without administrator rights, in
`%LOCALAPPDATA%\Programs\DX Agent`, and puts it in the Start menu (and on the desktop, if you tick
it). While installing you pick the web panel alone or also the **desktop window**, a beta: a program
of its own beside the panel, with its own manual ([DOCUMENTATION-QT.md](docs/DOCUMENTATION-QT.md)).
The installer isn't code-signed yet: when Windows says "Windows protected your PC", click **More
info → Run anyway**. Opening it again updates that copy, or adds or removes the window. Uninstalling
it from Settings → Apps removes the program and leaves your log and settings (section 14).

**Without installing anything**, with the zip:

1. Download the latest `dx-agent-<version>-win64.zip` from the same
   [Releases](https://github.com/lw5hr/dx-agent-download/releases/latest) page. That list holds
   the installer, the packages for each system and two files that only check the download
   (`SHA256SUMS` and `SHA256SUMS.sig`). On Windows you want the one that says `win64.zip`
   (`win64-qt.zip` is the same with the desktop window, which the installer already brings); the
   `.tar.gz` ones are for Linux and Mac.
2. Unzip it wherever you like, for example in `Documents`. Your settings and data aren't kept
   there but in a folder of your own that every version uses (section 14): the program's folder
   can be replaced or deleted.
3. Double-click **start-dx-agent.bat**. The dashboard opens in your browser at
   **http://localhost:8073**.
4. Optional: double-click **create-shortcut.bat** once. It makes **DX Agent.lnk** in the same
   folder, the same launcher with DX Agent's icon, to pin to the taskbar or copy to the desktop.
   Run it again if you move the folder.

If Windows shows a security warning the first time (the file came from the internet), choose
the option to run it (**Run**, or **More info → Run anyway**). To avoid it: before unzipping,
right-click the zip → **Properties** → tick **Unblock** → OK.

**How it runs:** without a window. While it runs, double-clicking start-dx-agent.bat again just
opens the dashboard (a newer version you open stops the old one and takes its place). To close it, use the **Stop** button at the top right of the dashboard. To
see what it is doing, use **start-dx-agent-console.bat**, which runs it in a console window.

You can bookmark the dashboard: `http://localhost:8073`. Out of the box only your PC can open it;
to open it from the phone or another computer of your network turn on **Local network** (Settings →
Other), and to move the radio, the WinKey and the keyer from there, **Move the station from the
network** in the same card with a PIN of 4 to 8 digits, set on the station's PC (section 6).

### On Linux

1. Download the latest `dx-agent-<version>-linux-x86_64.tar.gz` from the same
   [Releases](https://github.com/lw5hr/dx-agent-download/releases/latest) page.
2. Unpack it into a folder of yours and start it:

   ```sh
   tar -xzf dx-agent-<version>-linux-x86_64.tar.gz
   cd dx-agent
   ./start-dx-agent.sh
   ```

   The dashboard opens in your browser at **http://localhost:8073**, as on Windows.
   `./start-dx-agent-console.sh` runs it in the terminal, to see what it does.

### On a Mac

1. Download the latest `dx-agent-<version>-macos.tar.gz` from the same
   [Releases](https://github.com/lw5hr/dx-agent-download/releases/latest) page. It works on
   every Mac, Apple Silicon (M1, M2...) or Intel.
2. Double-click it to unpack it, and move the `dx-agent` folder wherever you like, for example
   Documents.
3. Double-click **start-dx-agent.command** in it. The dashboard opens in your browser at
   **http://localhost:8073**, as on Windows.

The first time, macOS says it can't open it, because it isn't signed by Apple. Open **System
Settings → Privacy & Security**, scroll down to the message about start-dx-agent.command, click
**Open Anyway** and confirm; then double-click it again. From then on a double-click is enough.
Or, in Terminal:

```sh
cd ~/Documents/dx-agent
xattr -dr com.apple.quarantine .
./start-dx-agent.command
```

Pop-ups go to the Mac's Notification Center (macOS may ask for permission the first time).

Log4OM, N1MM, DXLog.net and OmniRig are Windows programs: reading Log4OM's database and tuning
through them only work on Windows. The rest is the same on Linux and on a Mac (the UDP QSOs from
WSJT-X, tuning through flrig, Hamlib or TCI... included).

## 3. First setup

The first time, the dashboard shows a yellow bar, because it doesn't know where your log is
yet. Click **Settings** (top right) and fill in:

1. **Station**
   - **Callsign:** yours. It is used to log in to the cluster and the RBN.
   - **Your log:** an ADIF file, **LoTW only (no ADIF file)**, or **Start from scratch (a new
     log)**: DX Agent creates an empty log, `data\<CALL>.adi` in your DX Agent folder, and adds to it the QSOs your
     programs send it as you log them (WSJT-X, N1MM... see section 7). When you start using a
     logger, import that file there and choose ADIF file. Or **DX Agent's logbook**,
     to keep your log in DX Agent (section 13).
   - **ADIF log:** click **Browse…** and pick the file. If you pick a dated Log4OM backup
     (`W1ABC_20261016_124613_backup.adi`), DX Agent turns it into `…/W1ABC_*_backup.adi`, so the
     newest backup is always used. **Test** shows which file it found and how many QSOs it has.
   - **Grid square:** yours (FN31, GF05pr...). Empty = taken from your log. It is used for the
     map, the beam heading and "near you".
   - **Your other callsigns** (optional; a contest call, say): **+ Add a callsign**, the call
     and its log: an ADIF file, or Log4OM's database itself (the `.SQLite` file, nothing to
     export). Alerts, DXCC and WAZ count all your callsigns together; the picker in the header
     can show just one.
2. **LoTW** (optional): your LoTW username and password, then **Test login**. The password is
   stored encrypted for your Windows user (on Linux and a Mac, readable only by you), never as
   plain text.
3. **Alerts:** which alert types you want, on which bands and modes. The defaults are a good
   start.
4. **Propagation:** your power, your antenna (its shape, height and catalogue gain, band by band if
   you have more than one) and the noise where you are, for VOACAP's predictions; and the VHF openings on 6 m and 2 m (section 5).
5. **Radio:** the program that controls your radio (see section 6). If you don't
   want DX Agent to move your radio, leave it off.
6. Click **Save and apply**. No restart needed: within seconds it reads your log again (the top
   says "Reading your log…") and connects to the spot sources.

If something is wrong (an invalid callsign, no band picked...), a list appears in red next to
the button, and nothing is saved until it's fixed.

The settings are in tabs: Station, Log (only with DX Agent's logbook), LoTW, Alerts,
Propagation, Marathon, Spot sources, Radio and Other. Saving keeps what you changed by hand in
`config.toml` and the page doesn't show.

**API for other programs** (Settings → Other), off out of the box: another program can read the
list as the dashboard shows it, with its filters, the alerts, the log and the awards, and load, edit
and upload QSOs, at `/api/v1`. Each program gets its own token, to only read, also write, or, from
another PC, move the radio and the WinKey (scope `station`, with **Local network** and **Move the
station from the network** on); every request is logged in `data\api.log`.

**Anonymous usage** (Settings → Other), off out of the box: the dashboard asks once, above the list.
If you say yes, DX Agent sends one ping a day with the version and the system, and nothing else: no
callsign, log, settings, country or grid square.

The dashboard follows your browser's language; the **EN/ES/PT/FR/IT** button in the header switches
it: English, Spanish, Portuguese (Brazil), French (France) or Italian.

## 4. The screen

![The alert list, with Hide confirmed](images/list.en.png)

**Header:** your callsign (with several, a picker: **All**, or one alone to see what that one
still needs); one pill per spot source (green = connected, amber = connecting,
red = down): Cluster, RBN CW, RBN FT8, and PSKReporter, WSJT-X, TCI and VHF when you use them. **A
click on a source's pill** leaves only the stations that source heard (another click, or **Clear
filters**, shows them all again). The **DXpeditions** pill ("48 · 6 on the air": how many are
within their dates and how many were spotted in the last 15 minutes; a click opens their tab);
the **propagation** pill (NOAA's **SFI · SN · A · K** and the three **G · R · S** scales, which light up
during a storm: grey at 0, amber at 1 or 2, red from 3 up, and the whole pill turns red when G is 1 or
more —an R or an S stays in its number—; hover it for a card with the last days as charts —the SFI of four, the SN of ten,
the A and the Kp of the last 24 hours, each in its own colour—, today's forecast with the chance of a
radio blackout under them, a table saying what each scale is —geomagnetic, radio blackout, radiation—
and what it reads now, and another with the ideal and critical thresholds of SFI, K and A; the top
line, with each value's age, turns green when every index is inside the good range; at its right,
**From your area, last 30 min**: band by continent, which continents the receivers near you heard in
the last half hour, the greener the more receivers, which helps pick a band; a click on the
pill pins the card —with a blue border— to read it or copy the numbers, and another click, a click
elsewhere or Escape closes it); your log's totals: QSOs in blue, countries worked in amber, confirmed in green; icon buttons
(hover one to see what it does): **About** ⓘ, **Settings** ⚙, **EN/ES/PT/FR/IT**, **Theme** (a menu with
a preview of each: Auto, Light, Dark, High contrast dark and light, Solarized dark and light,
Nord, Dracula, Sepia, Flexoki paper, Flexoki ink and Night), **Sound** (a beep for the important alerts, off by default), **Full
screen** (four corners; the **F** key too, F or Esc to leave) and **Stop**, in red; the UTC
clock. **About** tells what DX Agent is, who made it and its collaborators, and has the links to
support it, to the website, to this manual and to report a problem. On a narrower window the
pills go on a second line, and the chevron after them folds them to their status dots. While DX
Agent downloads one of the files it keeps up to date (the country list, Super Check Partial, the
sunspot number, the ionosondes...), a small pill next to the version says which: **CTY**, **SCP**,
**eSSN**, **Iono** and so on. Downloads over in a blink are never shown.

**Classic or Transceiver.** The Theme menu also picks the panel's look, above the themes.
**Classic** is the one this manual describes, and the default. **Transceiver** turns the header into
a front panel with the radio, the UTC clock and the space weather; a strip under it shows the last
alert that beeps (the arrow opens the last 20); the filters go compact, each band and mode with its
spot count and an activity bar, **You need** with each alert type's three-letter code (the whole name
on hover), and **More filters**, beside the search, opens a menu with the rest; the station panel gains
a **Propagation** tab; and the buttons at the top and the List, Map, Log and Bandmap tabs each have a
colour and an icon. Filters, alerts and actions are the same in both looks. The details are in the
[documentation](docs/DOCUMENTATION.md).

**Filters**, above the list, in three rows:

- buttons for **alert type** (only the types turned on in Settings), **band** and **mode** (none
  ticked = everything shows). Each option says how many stations it would show, with the other
  filters as they are: with 20 m picked, the modes say how many on 20 m. Besides **CW**, **PHONE**
  and **DIGI**, the modes have **FT8**, **FT4** and **RTTY**, each one on its own (Settings →
  **Digital modes in the filters**, on by default); the group is still what alerts;
- **Continent** (AF, AN, AS, EU, NA, OC, SA): keeps the stations
  from the continents picked, to stay with where your antenna points. Your own call spotted
  always shows;
- **Activity:** only POTA, SOTA, IOTA... activations (section 9);
- **Near you only:** only stations heard by someone near you. It only hides the others: they still alert. The
  setting **Only alert when heard near you** (Settings → Alerts) is different: with it, a station heard only far away
  never alerts, and where few receivers are near you the list stays almost empty (the dashboard then says how many
  didn't alert). Usually the filter is what you want. What your own WSJT-X decodes always counts as near
  (section 7);
- **Hide confirmed:** hides what you already have confirmed on that band and mode;
- **Only LoTW:** only stations that uploaded to LoTW in the last 12 months, and every DXpedition,
  LoTW announced or not;
- a **search** box for a callsign, a country or a grid square (**FN**, **FN42**: the stations whose spot
  carries a square inside it);
- **Clear filters** shows everything again. Your browser remembers the filters.
- **⚙** (next to Clear filters, or Settings → **Filters above the list**): which of Band, Mode, the search box,
  Continent, Near you only, Hide confirmed, Only LoTW and Activity show. A hidden one is turned off. The alert types,
  bands and modes are the ones you alert on (Settings → Alerts). After **Save** the page updates in place, no reload.
- **Fold the filters:** the chevron next to **List** / **Map** folds them to one line that says what
  is picked ("FILTERS 20m · CW", highlighted while a filter is on), for more room for the list;
  the search, Clear filters, the count and Clear list stay. Your browser remembers it.

**The alert list:** one row per alert, newest on top, coloured by type. Columns: UTC time,
alert type, callsign, frequency, band, mode, country, **what you need**, LoTW, **VOACAP** (the
chance of a QSO this hour, section 5), **near you** and who heard it. **What you need** takes one
line, its whole text in the tooltip, so the table fits the screen. **A right click on a header**
picks the columns shown (the callsign always stays), and the browser remembers the choice. New rows flash. When the station is spotted again on the same band and mode, its
row updates (time, frequency, who heard it, ×N): it shows where the station is now. Rows fade 10
and 30 minutes after the station's last spot there. An FT8 mode can add `F/H?` or `SuperFox?`: a
clue that the station runs Fox/Hound or SuperFox (a spotter said so, your WSJT-X decoded a composite
message, or several decodes came with the same signal readings), not a confirmation; hover it to
see which, and it goes 15 minutes after the last clue.

**Clear list** (in red, top right): empties the list, after asking. Whatever is still on the air
alerts again at its next spot. **One station only:** the **✕** next to its call (it shows with the
mouse on the row), or a right click on the row → **Remove from the list**. In the same menu,
**Never alert on this call** puts it on the Ignore list without going through Settings: its rows on
every band leave the list at once and it doesn't alert again, whatever the feed (see **Ignore**
below).

**Pin a station:** the **anchor** next to the ✕ keeps it in the list on that band however long ago
it was spotted: neither **Take out of the list after**, nor Clear list, nor restarting DX Agent
takes it out. Its anchor answers the first click. It goes on top whatever the order; sorted by
frequency, it stays in its band, in its place by frequency. Its anchor is always in sight (in the
skin's colour), and it stays on the radio's panadapter too. It leaves when you work it on that band
after pinning it (a QSO from before doesn't count), with its ✕, or with another click on its anchor.

**Sort by a column:** click a column's header to sort the list by it: by frequency, by band, by
mode (CW, phone and digital together), by country... **Alert** and **What you need** put the
most wanted first, **LoTW** the latest uploads first. Click again for the other way round, and a
third time for newest on top again. An arrow shows the order. **Sorted by frequency**, each band
opens with its own line, in the band's colour and with its name, so its stations stay together and
the end of one is seen without reading the column; the other orders have no lines. New alerts go
into their place, and the browser remembers the order.

**The bandmap strip:** with a radio set up, a narrow strip at the right of the list shows that
radio's band around the VFO, as DXLog's bandmap: the stations spotted in the last 30 minutes, one
per call at its latest frequency, each in its alert's colour in the list (grey when it made none)
and fading as it ages. It doesn't show with no radio, nor in a window narrower than 1000 px. The
wheel zooms (4 to 128 px per kHz), a drag moves along the band and the strip stops following the
VFO for 15 seconds (◎ brings it back at once); the » button folds it to a 30 px rail with the whole
band, and a click on the rail opens it there. **CW**, **SSB** and **DIGI** put that mode's stations
in one label per stretch ("FT8 · 37") that opens with a click; the funnel keeps only the stations
the list shows, with all its filters but the band's; **a click on a station** selects it in the list
and tunes the radio, and **a click on the scale** at the left takes the radio to that frequency (the
nearest tick, the mode left as it is). With two radios there are two strips, one per radio, each with its own zoom and
band, and a click tunes that radio.
On both looks, Classic and Transceiver, **Bandmap**, beside List, Map and Log, gives the strip the list's whole
place: CW and SSB on one lane and the digital modes on another, each station with its mode, country,
what you need, VOACAP and the spot's comment.

**On the right, the Station tab:** clicking a row (on the call or on the frequency) opens the
station:

- a card with the call, its country, zones and **Most Wanted** rank on Club Log, and the **☆**
  star in its corner, which adds the call to your watchlist (**★** while it is on it);
- both **beam headings**, large, each with its compass and distance: the short path in blue,
  the long path in orange. Under each one, VOACAP's chance by that way on the band and mode picked,
  and when a later hour of the next 24 is clearly better by it ("34% at 21Z");
- the band × mode grid of its country: green **C** = confirmed, amber **W** = worked, grey =
  missing. **Hover a C or W** for the QSOs that made it (call, date, mode, ✓ when confirmed):
  you see at once whether that 20 m QSO was this DXpedition or another station years ago;
- **where it's on the air now**, in that same grid: a **ring** on each band and mode where it was
  spotted in the last 15 minutes, coloured by VOACAP's chance this hour on that band and mode
  (green from 50%, yellow from 10%, grey below; dotted when VOACAP has no figure), and a dot ●
  over the band. The cell of the
  **latest spot blinks**: that's where the station is now; the others keep a steady ring, and
  the blinking moves when it's spotted on another band. A DXpedition on several bands at
  once (S9R, say) shows a ring on each, with the latest one blinking. Hover a ringed cell
  for when, where and who spotted it (any cell also shows this hour's chance and the next 24 hours
  in a strip); **click it to tune there** (with a radio set up, section 6). With no spot for 15 minutes, the ring goes. A ring on
  an empty cell: it's on the air on a band you need;
- whether you worked that exact call, its LoTW status and, for a DXpedition, its details; if your
  log puts QSOs of that call in another country (their DXCC field), a warning says so and how to fix
  it, since they count for that other country;
- when the station said its grid locator on the air (your WSJT-X, RBN's FT8/FT4), its **grid
  square** and where you stand with it on the band it was spotted on: "Grid DN39 · 20 m: NEW
  GRID", or confirmed, and the other bands you worked it on. The band × mode grid above is the
  country's; this line is the square's;
- **the path**: whether your signal gets to the station's area and its signal gets to yours,
  from what was measured in the last 15 minutes (section 5);
- **Propagation (VOACAP)**: the next 24 hours by band, for CW, SSB, FT8, FT4 or RTTY, this hour
  marked; hover a square for its figures (section 5);
- with the CQ DX Marathon on, what it adds to the Marathon (section 11);
- for a station on a **POTA park or SOTA summit**, a card with what pota.app or SOTA say about
  it: name, type and place, how many activations and QSOs, who activated it first, its latest
  activations, whether **you** worked it and on which bands (or "New for you"), and links;
- **Who hears it**, the receivers nearest to you first, and **Check PSKReporter (FT8/FT4)** (or,
  with PSKReporter live, the receivers as they report it: section 5). Its summary is for the band
  of the station's path: heard on 20 m (your own WSJT-X too) says nothing about 17 m, so it says
  "On 17m, no reports in the last 15 minutes. Heard near you on 20m." The list below keeps every
  band's reports, each with its band;
- **Show only** this call, **Ventanas** (the Ventanas tab on this station's country, even one you
  already have), **Spot it** (below), its **Latest spots**, and
  links to QRZ.com, HamQTH and DXWatch. **Latest spots** and **Who hears it** are pills: hover one
  to see what it lists;
- a strip of **icons at its right**, one per section: a click hides that section for every
  station, another shows it again. Your browser remembers which.

WWFF, IOTA and COTA references get a card too, as POTA and SOTA.

**Spot it** (the antenna button) posts a DX spot of the station on the DX cluster DX Agent is
logged in to, as your callsign: `DX 14025.0 3Y0K up 2`, say. It opens a small form with the
frequency of the row you clicked (you can change it) and a comment (up to 30 plain characters),
and asks you to confirm. Then it says whether the cluster took it: **posted** when the cluster
sends it back, **sent** when it doesn't (W3LPL, for example), or what the cluster answered if it
refused it. At most one spot every 30 seconds; with the cluster off or down the button is grey.

![The Station tab, with a DXpedition on the air](images/station.en.png)

![On the air: C5R on three bands at once, ringed; two of them, 60 m and 12 m digital, you still need](images/grid-onair.en.png)

**The DXpeditions tab:** see section 8. **The Marathon tab:** see section 11. Clicking a country
on the map shows that country in the Station tab (section 10).

**Fold the panel:** the chevron right of the tabs folds the panel on the right to a strip of
their icons, with the DXpeditions on the air and the Marathon score still showing; a click on an
icon opens it at that tab. While it is folded, hovering over a row of the list shows that
station's card: its country, status and band × mode grid. Your browser remembers it.

**List / Map / Log:** to the left of the filters, switches between the list, the map (section 10)
and, with DX Agent's logbook, your log (section 13). With the logbook, the **console** to log QSOs,
with your radio and the WinKey, sits under all three (section 13).

## 5. Alerts

| On the dashboard | What it means | By default |
|------------------|---------------|------------|
| **ATNO** | A country you never worked | on, with a Windows pop-up |
| **DXPED NEED** | An active DXpedition that adds a country, band or mode | on |
| **DXPED CFM** | A DXpedition from a country worked but not confirmed on that band or mode | on |
| **DXPED HAVE** | A DXpedition you already have confirmed on that band and mode (grey) | on |
| **NEW BAND** | Country worked, but not on this band | on |
| **NEW MODE** | Country worked, but not in this mode (CW, phone, digital) | on |
| **WATCHLIST** | A call on your watchlist | on |
| **NEW SLOT** | Country not worked on this band and mode combination | off |
| **NEW GRID** | A grid square not worked on this band, any mode (VUCC, FFMA). Only spots that say the locator can alert: your WSJT-X's decodes and RBN's FT8/FT4 (section 10). A station worked on that band in the last 24 hours doesn't alert, and a QSO with no grid square (Fox/Hound) takes the one its spots said, or the one of your QSOs with that station on that band within 6 hours when they all give the same | off |
| **NEW PREFIX** | A prefix you have never worked, on any band or mode, as the CQ WPX award counts them (LU1ABC: LU1; N8BJQ/KH9: KH9). Far fewer than NEW CALL | off |
| **NEW CALL** | This exact call isn't in your log (lots of alerts) | off |
| **ACTIVITY** | A POTA, SOTA, WWFF, IOTA or COTA activation at a reference you haven't worked on that band (section 9) | off |
| **MARATHON** | A country or CQ zone you haven't worked yet in the CQ DX Marathon (section 11) | on, while you follow the Marathon |
| **YOU'RE HEARD** | Your own call spotted, on any band and mode, by the cluster, the RBN or, with PSKReporter live, a PSKReporter receiver: the row is highlighted in pink and says how far away and in which country the receiver is ("heard 8,912 km away, in United States"). Click it for every receiver that heard you, on the map too, with an arc in the colour of the band it heard you on; the mouse over a receiver gives its report. On the map it is a layer: the stations the other filters leave stay | on |
| **50 MHz**, **144 MHz** | 6 m or 2 m open around you (see VHF openings, below); highlighted in green | off |
| **ITS HOUR** | At the top of each UTC hour, a country you need that is usually heard near you at that hour (see Ventanas, below) | on |

- **Notices at the top right:** the alerts at your pop-up level (Settings → Windows pop-ups; by
  default ATNO only), every VHF opening, a 2 m duct and a DXpedition coming on the air also show at
  the top right of the dashboard, one under the other. Each stays 2 minutes (not while the mouse is
  on it), with its ✕ and **Close all**; a click takes you to the alert's row, its station's panel
  open.
- **What you need** says exactly what the station adds: "new band", "17m DIGI never worked",
  "grid EN52 never worked on 6m", "entity not confirmed", or "have it".
- **Confirmed** means LoTW or paper QSL, as in the ARRL's DXCC (eQSL doesn't count). Only the
  current entities count: a deleted one that old QSOs carry (85 Netherlands Antilles, as LoTW
  reports it) is in no total, the header's worked and confirmed either.
- **LoTW** says whether the station uploads to LoTW (and its last upload), whether the
  DXpedition announced LoTW, or "no LoTW".
- **Near you:** green **● 732 km · 7 dB** = heard by a receiver within your "near" radius (1,500
  km by default); in grey, the distance to the nearest receiver; **—** = nobody reported it in
  the last 15 minutes. Before the distance, **the path**, from what was measured in the last 15
  minutes on that band: **⇄** (green) both ways, **→** (green) your signal was reported near the
  station, **←** (amber) the station gets here but your signal hasn't been reported there yet, a
  faint **·** nothing measured yet. It is a measurement, not a prediction: the more you transmit
  (a few CQs on FT8), the more it knows. The Station tab says it in words.
- The same alert isn't repeated for 15 minutes (change it in Settings), not even after saving
  Settings or opening DX Agent again: the station is listed again as it is spotted, but doesn't
  pop up or beep a second time.
- **RBN alerts: wait for a second skimmer** (Settings → Alerts, on by default): a station heard by
  one RBN skimmer only alerts once another skimmer, or someone on the cluster or PSKReporter,
  hears it too (a few minutes at most), so a skimmer's busted call (P9DX as an ATNO) doesn't
  alert. Cluster spots, posted by people, and active DXpeditions alert at once. Off: they all
  alert at once, marked **?**.
- **Single modes** (Settings → Alerts → **Modes**): under the three groups there is a row of modes
  per category (**Phone**, **Digital**, **Digital voice**) and an **Other** box. A group with modes
  picked alerts only on those; one with none picked alerts on all its modes. With FT8 and FT4
  picked, an RTTY spot doesn't alert, and CW and phone stay as they were. A spot that doesn't say
  its mode goes by its group. D-STAR, C4FM, DMR and FreeDV count as phone, as DXCC counts them.
- **Count each mode on its own** (Settings → Alerts → **Modes**, off by default): NEW MODE and
  NEW SLOT count by mode (FT8, RTTY, SSB...) and not by group (CW, phone, digital). A country
  worked only in FT8 on 15 m alerts again on RTTY on 15 m: NEW MODE if you never worked it in
  RTTY, NEW SLOT if you did on another band. A spot that doesn't say its mode goes by its group.
  Awards, statistics, the Marathon and Ventanas still count by group. The Station tab's grid shows
  an SSB row under PHONE and a row for FT8, FT4 and RTTY (and any other mode the country has
  worked) under DIGI, each counting only its own QSOs; with the option off it stays by group.
- **An alert type turned off in Settings also leaves the list:** an alert only for it goes, and
  one with another reason shows that one (NEW BAND rather than NEW CALL).
- An alert can be of several types: a NEW BAND that is a new grid square too shows under the
  **NEW GRID** filter, and with that filter picked the row says NEW GRID.
- Settings → Alerts also has **Keep only the latest row of each station** (same call,
  band and mode, on any frequency of the band: a DXpedition that moved a few kHz is still one row) and **Take out of the list after** N minutes without a spot (0 = never):
  both off by default. A station that left the list comes back as soon as it is spotted again, even
  before it alerts again.
- The list keeps the last 500 alerts. When it's full, NEW CALL ones leave first; the others
  stay at least an hour. With every one of them one that matters (the RBN can bring 50 NEW BANDs a
  minute on FT8), DXpeditions and watchlist calls are the last to go.
- When you work the station, its alerts in the list change by themselves: a NEW SLOT you worked
  isn't one any more (nor under that filter), and an alert that adds nothing now shows as
  **WORKED**, in grey. A DXpedition too: worked on that band and mode it shows as WORKED; on
  another band or mode it still alerts.
- **Windows pop-ups** are shown for ATNO only by default; in Settings you can turn them on for
  more types. Clicking one opens the dashboard at that station.

**Watchlist:** calls you always want to hear about, even if they add nothing. Wildcards work,
for example `VP8*`. Edit it in Settings or with the ☆ in the Station tab; following a call with the ☆ turns its alerts
already in the list into **WATCHLIST**, and unfollowing it takes out the ones that were there only
for that. **Ignore** does the
opposite: those calls never alert (nor in ITS HOUR), and a right click on a row → **Never alert on this call** adds
one without opening Settings. In the filters, **WATCHLIST** with another type shows only the
calls you follow that are also that type: **WATCHLIST** + **NEW SLOT** is your watchlist on a band
and mode you still need.

**Several clusters at once:** in Settings → Spot sources, **Connect at once to** sets how many
servers of your list DX Agent connects to at the same time (1 by default, up to 10). It connects to
the first ones and keeps the rest as spares: if one drops, it takes a spare. With more than one you
get the spots a single cluster doesn't pass on, and a spot that comes in through two clusters is
taken once. The **Cluster** pill shows connected if any of them is, with its servers in the
tooltip, and **Spot** sends your spot through the first one connected.

**PSKReporter live:** in Settings → Spot sources → **PSKReporter** you can pick **When you ask**
(one query every 5 minutes, with the Station tab's button; the default) or **Live (MQTT)**:
PSKReporter's reports as they arrive, with no limit, for the station open in the Station tab and
the digital alerts in the list. Their receivers count for "near you" and the map without a button,
and a **PSKReporter** pill in the header shows the connection. It needs your grid square. With
**Only alert when heard near you**, a digital station kept back for being heard only far away
alerts as soon as a PSKReporter receiver near you reports it on that band. Your own calls are
followed too: each receiver that reports you is a **YOU'RE HEARD** row, with its SNR and distance.

### How DX Agent decides to alert

A spot goes through two sets of filters. DX Agent's decide whether it **is** an alert: if it
doesn't pass them, there is no row, no pop-up and no sound. The dashboard's only decide which
alerts you **see** in the list and on the map: what they hide is kept, and shows as soon as you
change the filter. That is why the Windows pop-up doesn't depend on the dashboard's filters, and
the sound and the notice at the top right do.

![Figure 1: from the spot to the screen](images/alerts-flow.en.svg)

*Figure 1: from the spot to the screen.* Ventanas (ITS HOUR) and the VHF openings don't go through
the gates: each has settings of its own (below). PSKReporter makes no alerts by itself. It tells
whether a station is heard near you, and confirms what only one skimmer heard.

**The gates.** Every spot goes through these questions, in this order. At the first one it doesn't
pass, there is no alert. Only your own call skips the others.

![Figure 2: the gates, when a spot is an alert](images/alerts-gates.en.svg)

*Figure 2: the gates.* In grey, the spot is dropped. In amber, it waits for another receiver to
confirm it:

- **Heard by one skimmer only** (with **RBN alerts: wait for a second skimmer** on): it alerts
  when another skimmer, or someone on the cluster or PSKReporter, hears it within 10 minutes. An
  active DXpedition doesn't wait. Off, it alerts at once, marked **?**.
- **Heard only far away** (with **Only alert when heard near you**): it alerts with the next spot
  from someone near you. On digital, with PSKReporter live, it alerts as soon as a receiver near
  you reports it.

A DXpedition you already have confirmed on that band and mode only alerts (DXPED HAVE, in grey)
with **DXpeditions you already have: Still show them**. Each gate shows its key in `config.toml`;
the table at the end says where to change it in Settings.

**The same alert.** For **Don't repeat for** (15 minutes by default), an alert isn't repeated.
What counts as "the same" depends on why it alerted:

| It alerted for | It is the same when these match |
|----------------|---------------------------------|
| ATNO, NEW BAND, NEW MODE, NEW SLOT | The country, band and mode: one US station on 20 m CW is enough, the second doesn't sound |
| DXPED, WATCHLIST, NEW CALL, YOU'RE HEARD, ITS HOUR | The call, band and mode |
| NEW GRID, NEW PREFIX | The grid square or prefix, and the band |
| MARATHON | The country or CQ zone, band and mode |

If it alerted for several reasons at once, it keeps quiet only while all of them are within that
time. **Clear list** forgets what alerted too: what is still on the air alerts again at its next
spot.

**The dashboard's filters.** An alert that reaches the dashboard shows if it passes every filter
picked, all at once:

![Figure 3: the dashboard's filters](images/alerts-page.en.svg)

*Figure 3: the dashboard's filters.* An alert from before DX Agent was opened again is listed, but
with no sound or notice. The map uses the same filters as the list: one marker per station.

| Filter | What it shows |
|--------|---------------|
| **Band**, **Mode** | Those bands and modes (CW, phone, digital) |
| **Alert type** (ATNO, NEW BAND…) | Those types. Only the ones ticked in **Alert me for** appear. WATCHLIST with another type: the calls you follow that are that type too |
| **50-144 MHz** | The VHF openings, and their paths on the map |
| **Search** | A call or a country, also by its name in the dashboard's language ("Estados Unidos", "Japon", accents or not), or a grid square the spot carries (FN, FN42) |
| **Only** *call* | One station; TF/X and X/TF count as the same |
| **Continent** | The stations on that continent |
| **Activity** | Activations: POTA, SOTA, WWFF, IOTA… |
| **Hide confirmed** | What you don't have confirmed yet on that band and mode |
| **Near you only** | What a receiver within your "near you" distance heard |
| **Only LoTW** | Stations that uploaded to LoTW in the last 12 months, and every DXpedition, LoTW announced or not |
| A header **pill** (cluster, RBN, PSKReporter, WSJT-X, VHF) | Only what that feed heard. With **VHF**, only the openings, with their paths on the map |

YOU'RE HEARD and the openings aren't filtered by continent, confirmed, near you or LoTW, as they
are about you, not about a station. YOU'RE HEARD also passes any pill. Pinned alerts are always on
top. **Keep only the latest row of each station** and **Take out of the list after** (Settings →
Alerts) only change the list.

**Where each one is changed:**

| In Settings | In `config.toml` | What it changes |
|-------------|------------------|-----------------|
| **Alert me for** | `[alerts] alert_on` | Which reasons are alerts |
| **Bands**, **Modes** | `[alerts] bands`, `modes` | The band and mode gates |
| **Watchlist**, **Ignore** | `[alerts] watchlist`, `ignore` | Calls that always or never alert (`*` works) |
| **Cluster spotters from**, **Only skimmers in** | `[cluster] spotter_continents`, `[rbn] spotter_continents` | The spotter gate, one for the cluster and one for the RBN |
| **RBN alerts: wait for a second skimmer** | `[alerts] rbn_confirm` | The second-skimmer gate |
| **Only alert when heard near you**, **"Near you" means within** | `[alerts] near_only`, `near_km` | The near-you gate, and the distance of the **Near you only** filter |
| **Don't repeat for** | `[alerts] cooldown_minutes` | The last gate |
| **Windows pop-ups** | `[alerts] desktop`, `notify_max_priority` | Whether pop-ups show, and for which alerts (the notice at the top right too) |
| **Your own call** | `[alerts] self_spots` | YOU'RE HEARD |
| **Ventanas**, **CQ DX Marathon**, **VHF openings** | `[windows]`, `[marathon]`, `[vhf]` | Their own alerts: ITS HOUR, MARATHON, 50 MHz and 144 MHz |

### The prediction: VOACAP

The path says what is measured; **VOACAP** says what to expect: the month's median ionosphere at
that hour, between you and the station, both ways (your signal there and theirs here). It is
built in (VE3NEA's DVOACAP, in Python: nothing to install). It needs your grid square. In **Settings → Propagation** set your power, your
antenna and the noise where you are (residential, rural or quiet). The antenna is its shape
(horizontal or vertical), its height above ground (for a vertical, its base: 0 when it stands on the
ground) and its catalogue gain, the free-space one: a dipole or a quarter-wave vertical about 2 dBi,
a 3-element Yagi about 8. With more than one antenna, each band can have its own. VOACAP picks the
ray your antenna can work at and counts its gain at that angle, so the height matters: a dipole
10 m up radiates upwards on 80 m and at 15 degrees on 10 m. Out of the box it is a horizontal dipole
10 m up. Your antenna counts both ways; the other station is taken to
run your power with an isotropic antenna, as not everyone you call has a big one.

- The **VOACAP** column in the list: the chance of a QSO on the row's band and mode this hour,
  green from 50%, amber from 10%; hover it for the SNR each way and the MUF. For FT8 and FT4 it
  also gives the SNR as WSJT-X reports it, to compare with the reports you get. VOACAP stops at
  30 MHz: nothing on 6 m and up. Beside the percentage, a green **● air** says that in the last half
  hour receivers near you heard that zone on that band, or a station within 1,000 km of it: the band
  is open towards there, whatever VOACAP says. Its absence doesn't mean closed: maybe nobody there
  was transmitting.
  **A dash instead of a percentage** on 160, 80 and 60 m from 7,000 km and on 40 m from 12,000 km:
  there VOACAP called closed what was heard 97 to 100 % of the time, so the list gives no figure
  (the tooltip says why) and the Station tab, Windows and the phone's forecast leave that band out
  for those distances.
- **Propagation (VOACAP)** in the Station tab: the next 24 hours by band, this hour marked, for
  CW, SSB, FT8, FT4 or RTTY.
- **Short path or long path:** it works out both, the direct one and the one the other way round
  the world, and shows the better: beside the percentage the list says **SP** (short path) or **LP**
  (long path, highlighted, from 10%: below that it isn't advice to turn the antenna). By the long path, the Station tab stripes that hour, and hovering shows the distance and where to point the antenna (from
  South America, Japan on 15 m at dusk, say). In the Station tab's **Beam**, each path shows its own chance;
  the one better now is highlighted and the other one faint. When the long path runs along the grey
  line it isn't dimmed, and a note says to try it even if VOACAP prefers the short one. The long
  path's prediction is rougher.

**Where it comes from: the sunspot number.** VOACAP doesn't invent the ionosphere: it takes it from
a month's maps made for a sunspot number, and that number is what moves it. More sunspots, and the
foF2 and the MUF go up and the high bands give a better chance; fewer, the other way round, and the
low bands hold better. That is why DX Agent uses today's and not the month's:

- **KC2G's effective one** ([prop.kc2g.com](https://prop.kc2g.com/), by Andrew Rodland, KC2G, from
  GIRO's ionosondes): the one that best fits what the world's ionosondes measure today, asked once
  an hour. After a storm the prediction drops with the bands.
- **NOAA's, as a fallback:** if KC2G has had none for 6 hours, or with **Settings → Propagation →
  Sunspot number** off, it is the last month NOAA has observed, downloaded once a day. It lags a
  month, but it is what was measured, not the cycle's smoothed prediction.

**The ionosondes: today's ionosphere.** With **Settings → Propagation → Ionosondes** on (it is, out
of the box), DX Agent reads the ionosondes KC2G publishes (GIRO, INGV, Australia's BoM and others)
every 15 minutes and uses them inside the prediction, for every one it makes: the list's VOACAP
column, the Station tab's 24 hours, the Ventanas tab and the 6 m F2.

- **A sunspot number per zone**, the one that makes the maps give the foF2 and the MUF the stations
  around that path measure.
- **A correction of the foF2** at the first hop (near you) and at the last one (near the station).
  It counts more east to west than north to south and never crosses the equatorial anomaly.
- A measurement weighs less with age: an hour and a half old it is worth half, and past six hours it
  isn't used. The correction **fades forwards**: three hours ahead half of it is left.
- **With no ionosonde near a path**, the prediction is as before: the maps with KC2G's effective
  number, or NOAA's when there is none either.
- **Each prediction says where it comes from**, in the list's tooltip and the Station tab:
  "VOACAP + Tucumán, 12 min ago" or "sunspot number 92 (KC2G eSSN)", with each station's credit; a
  large correction too ("foF2 30% below the median near Tucumán").
- On 6 m, an ionosonde within 500 km of you measuring a high foEs warns that 6 m may open by Es.
- It is turned off in **Settings → Propagation → Ionosondes**.

**VOACAP against the air says how often it is right.** In the Station tab, beside the prediction,
what happened in the last hour ("VOACAP said 20 m at 15% toward JA; 6 receivers near you heard
it"). Only the path between you and the station counts: the receivers near you that heard it, or,
when it was only heard far away, the ones on that same band that report everything they decode;
then the band still counts as open if another station within 1,000 km of it was heard near you
(VOACAP predicts for a region, not for one station). Only receivers that report everything can call
a band closed: the RBN skimmers, and PSKReporter's receivers near you, which DX Agent takes by grid
square on a connection of its own (`near_receivers` in `[propagation]`, on out of the box; the
radius shrinks where there are many receivers). A cluster spotter spots what they choose, so their
silence proves nothing. With nothing to compare, the line doesn't show: a quiet band is not a closed
one.

Under the 24-hour grid, folded (a click on its title opens it, and the browser remembers it), the
last 30 days, band by band: **right** (it called it open and it was
heard near you, or closed and nothing came through), **short** (it called it closed and it was heard
near you: try the band even when it says closed), **optimistic** (it called it open and it was only
heard far away, with enough of your receivers on it: don't trust it when it calls it open) and
**hours** (the cases behind the row: with a few, the percentage means little). Under it, **By UTC
hour**, the greener the more often it was right at that hour. Hovering a column, the strip or the
"?" beside the title explains all of it. The table is every zone of the list added up, not the
chosen station, and it compares the prediction the app shows, ionosondes included.

It is still a prediction: on a given day the band can be better or worse; the path, when something
was measured, says what is happening now.

### VHF openings: 6 m and 2 m

**Settings → Propagation → VHF openings** watches PSKReporter's live reports and puts a **50 MHz**
or **144 MHz** alert in the list when the band opens around you. It needs your grid square. Two
ways, each turned on by itself:

- **Stations near you hearing far ones:** several stations near you hear several stations in one
  place (a country, a continent or a grid field). Good where there are active stations around you.
- **Stations hearing you:** several far stations in one place report you. Only while you transmit
  (FT8, FT4, CW...); good where no one else is on.

What you need says it ("open to Japan: 3 near you hear 2"). An opening alerts once; its row
follows it and says "closed" when the reports stop. The **VHF** pill counts the openings open now.
Every number (how many stations, how far, for how long) is a setting.

- **What it probably is:** each row starts with its kind: Es, multi-hop Es, F2, TEP (evening or
  afternoon), tropo, aurora or meteor scatter, by the band, the distance, whether the path crosses
  the geomagnetic equator, the Kp and the month's sunspots. A label only: it doesn't decide whether
  it alerts.
- **Space weather:** the **VHF** pill shows NOAA's Kp, A index and solar flux, the Kp in red during
  a storm (Kp 5 or more). **☄ MS** blinks within two days of one of the ten main meteor showers'
  peak.
- **A row leaves the list** 45 minutes after its last report (a tropo one, 60), fading meanwhile; a
  pinned one stays.
- **On the map**, with the **50-144 MHz** filter or the **VHF** pill on: each opening's latest paths
  in its colour, the points where the Es bounces grouped into clouds, and tropo as a wide corridor.
  Without either they aren't drawn, so they don't cover the DX map.
- **2 m tropo from the forecast** (turned on by itself): once an hour, Open-Meteo's forecast for
  your QTH and 24 points around it says where there is a duct before the band is heard. A duct over
  you, or at two points of one bearing, alerts once (a Windows pop-up, the sound and a notice) and
  the pill shows **≋ TROPO**; at one point only it is a possible one, **≋ TROPO?** in yellow, with
  no sound. One against the ground and thin (over the sea in the afternoon) is no use on 2 m: shown,
  never told. With the **VHF** pill on, the map shows the points and a line from your QTH to each
  duct ("NE 400 km").

### Ventanas: when each country you need is heard

The **Ventanas** tab counts, by UTC hour, band and mode, on how many days each country you still
need was heard near you: the spots from the cluster, the RBN, PSKReporter and your WSJT-X heard within
your "near you" distance.

- **One row per country,** with its 24 hours as a line of bars and its Club Log **Most Wanted** rank.
  **Order:** A–Z, Most Wanted or This hour. A country with a spot in the last 15 minutes is green.
- **Click a country** for every band and mode hour by hour: solid where it was heard, faint where
  VOACAP predicts it. The heard hours show at once and VOACAP's fill in a moment later.
- **The ITS HOUR alert:** at the top of each UTC hour, the country you need that is heard the most at
  that hour, if it was heard on 2 days or more (within the last 45). It takes a few days of counting;
  until then, filtering by ITS HOUR says why the list is empty. Set up in Settings → Ventanas.
- **The hours DX Agent was closed** are filled from the RBN's daily archive: one file a day,
  downloaded one at a time with a pause between them, and counted by the same rules as live. A
  fresh installation fills the last 45 days. The archive has CW and RTTY, no FT8 or FT4, and
  today's hours are only filled tomorrow.

## 6. Tune the radio and pass the call to your logger

With a radio set up (Settings → **Radio (Tune button)**), clicking an alert's **frequency** has
your program move the radio there, and the station opens on the right. A **Tune** button also
shows in the console, after the radios (section 13): beside them when it fits, and a button per
slice or radio on a line of its own under them (the console grows taller, never wider). With DX
Agent's logbook off there is no console, and the button is in the Station tab. A message at the
top right says whether it worked.

**Controls**, beside the console's latest QSOs, opens the active radio's receive controls through
TCI or Hamlib: the filter (drag its edges or use the wheel), volume, AGC, squelch, RIT and XIT, NB,
NR, ANF, the VFO lock, the mode and the antenna. What your radio can't move by CAT is greyed out, and
its tooltip says why; while the radio transmits, the band keys and lists are greyed out too. The L/R
balance has a centre mark, and a double-click centres it. With AetherSDR v26.12.4 or newer, the AGC
takes only Off, Med and Fast over TCI: Slow can't be set from DX Agent, and it says so. On the Transceiver look, **Log a QSO** and **Controls** are two tabs that take
the console's room in turns, so the controls add no height and the list keeps its rows.

| Program | What to do in the program | Mode too? |
|---------|---------------------------|-----------|
| **Log4OM 2** | Settings → Software integration → Connections → turn on **Remote control** (port 2241) | yes, when Log4OM uses OmniRig |
| **N1MM Logger+** | Config → Configure Ports… → **Broadcast Data**: tick **Radio** and add `127.0.0.1:12065` (DX Agent's UDP port) | no |
| **DXLog.net** | Options → Broadcast: **Radio** to DX Agent's UDP port, with **Use N1MM QSO format** | no |
| **OmniRig** | pick OmniRig's rig 1 or 2 in DX Agent | yes |
| **Hamlib (rigctld)**, the one to start with | have rigctld running, or let DX Agent start it (below) | yes |
| **flrig** | its XML-RPC server (port 12345); to tune, **Tune through flrig** in DX Agent (see below) | yes |
| **DXLab Commander** | Config → General → **Net Serv** → **TCP Network Service** running (Base Port 52000, it listens on 52002) | yes |
| **TCI** (AetherSDR for FlexRadio, ExpertSDR, Thetis) | AetherSDR: Settings → **Autostart TCI with AetherSDR** (or **Enable** in its TCI applet, port 50001) | yes |

- **Hamlib, the one to start with.** It tunes, sets the mode and the split, and reads the radio
  back for the console under the list: frequency, mode, TX, split and S-meter. If rigctld gets out
  of step with the radio (an impossible frequency, every read), DX Agent keeps the last good reading
  and starts rigctld again by itself.
  - **Its `rigctld` must be running.** Tick **Start rigctld with DX Agent** and type its arguments:
    your radio's model, its COM port and its speed, for example `-m 3068 -r COM7 -s 19200` for an
    IC-9100 (`rigctl -l` lists the models). DX Agent starts rigctld with itself and closes it when it
    stops, and adds `-C cache_timeout=0` so the PTT is read from the radio (if you start rigctld
    yourself, add it to its arguments). Hamlib 4.7 overrides it as it opens the radio, so DX Agent
    turns the cache off with `\set_cache 0` on the rigctld it starts.
  - **Use Hamlib's latest stable release** (<https://github.com/Hamlib/Hamlib/releases>). With
    4.5.4 the TS-590 didn't take the filter width and took seconds to answer. Each release installs
    into a folder with its number: after updating, fix the path to `rigctld.exe` in the PATH or in
    **rigctld program**, or DX Agent won't find it.
  - **When rigctld answers late**, as a Kenwood does while Hamlib asks again, the last reading stays
    for up to 15 seconds while DX Agent connects again. After a filter width change, DX Agent reads
    it back from the radio and tells you when the radio didn't take it.
  - **A COM port takes one program at a time**, so that radio can't be on OmniRig as well.
- **Two radios.** Settings → Radio has a **Radio 2** under Radio 1, with its own program, address
  and name.
  - **Only one of the two can be on TCI.** Two on Hamlib need a rigctld each, on its own port.
  - **The active radio** is the one you last tuned or transmitted on, or the one you click in the
    console, on its name or its frequency (section 13). The alert list's frequencies tune it, and Tune, in the console, has a
    button for each radio.
  - **Both on N1MM or DXLog.net (SO2R):** each radio gets its own radio number.

- **With Log4OM, the callsign is filled in too**, in its QSO window, ready to log. If you typed a
  call there yourself, Log4OM keeps yours.
- **With Log4OM, the mode** changes through OmniRig, the program Log4OM uses to control the
  radio: with **Also set the mode** ticked, DX Agent uses the OmniRig rig that is on-line and
  Log4OM follows it. If Log4OM controls your radio another way, only the frequency changes.
- **Radios that need their data mode for FT8** (an IC-9100 in USB-D, for example): put the
  radio in USB-D once. From then on, clicking FT8/FT4 spots moves only the frequency and leaves
  USB-D on. A phone spot switches to USB or LSB, and the next FT8 spot stays in USB: put USB-D
  back by hand. The same goes for CW: a radio in CW or CW-R keeps it.
- **FlexRadio with AetherSDR (TCI), in testing:** Tune moves the slice that transmits (the TX
  slice; until DX Agent knows which one, the one with the focus) and sets the mode (CW, USB/LSB,
  RTTY, DIGU for FT8). With two or more slices open, Tune has a button per slice:
  its letter and where it is now (the console's buttons say what they tune in their tooltip); the
  TX slice is marked **TX**, and the one the list's frequencies tune stands out (in split, the one
  that listens; the TX slice's button is greyed out). Choosing a slice there tunes it but doesn't
  give it the focus or TX in AetherSDR: AetherSDR doesn't let another program change them. To
  work on another slice, give it TX in AetherSDR and DX Agent follows. With the logbook on, the
  buttons are for the station in the form: clear the form and they go. With **Show the alerts on the radio's panadapter (TCI)** (on
  by default), each station of the list shows on AetherSDR's panadapter in its colour, with its
  headline and country; it moves when the station changes frequency and leaves when it's no
  longer spotted. Every alert goes, those of the band the radio is on first; when you change band
  they are sorted again. A station you then work leaves the panadapter, or stays in grey with
  **Leave the stations you then work on the panadapter, in grey**. A click on one tunes there and
  opens it in DX Agent's Station tab. A **TCI** pill in the header shows the connection and how
  many alerts are on the panadapter; a click on it leaves in the list the alerts on the
  panadapter. If you open AetherSDR after DX Agent, Tune connects right then. Tested with
  AetherSDR's demo radio; if you use it with a Flex, tell us how it went in
  [issue #10](https://github.com/lw5hr/dx-agent-download/issues/10).
- **Never while you transmit.** Before each change of frequency, band, mode or VFO, DX Agent checks
  that the radio is receiving; if it transmits, or the program can't say, it doesn't move it. With
  Log4OM, frequency and mode go through OmniRig; without OmniRig it doesn't tune. It isn't an
  absolute interlock: transmission can start between the check and the command.
  - **N1MM and DXLog.net** say every 10 seconds whether the radio transmits, through the same UDP
    port they send QSOs to (tick **Radio** in their broadcast, above). With no word in the last 30
    seconds, or the program closed, it doesn't tune. Only the frequency changes: set the mode in the
    program. Mind: if you start transmitting outside the program (foot switch, paddle), they still
    say the radio receives.
  - **flrig** reads the radio (band, mode, both VFOs and split) for the console. To tune and switch
    VFOs, set **Tune through flrig** to **Yes, with flrig's PTT checked before each command**
    (Settings → Radio; it shows with a radio on flrig). Do it only if flrig has its PTT input set up
    (by CAT or the serial port, as WSJT-X needs): each command goes after flrig says the radio
    receives. By default flrig only reads. After each Tune the radio is read at once, without
    waiting for its next poll.
  - **DXLab Commander** reads the radio over the same TCP it is tuned through: frequency, mode,
    split and PTT, and before each Tune it asks whether it is transmitting (`CmdSendTx`). Commander
    needs **Config → General → Net Serv → TCP Network Service** running, Base Port 52000 by default,
    which listens on 52002, DX Agent's default port. If Windows reserved that range for Hyper-V or
    WSL, Commander says the port is in use although nothing is listening: change the Base Port to
    45000 (it listens on 45002) and set that port in DX Agent. Commander's UDP service is not used
    for this.
  - **When Commander doesn't report the PTT:** it doesn't for every radio. The radio is read all
    the same, but no Tune goes out unless **Tune when Commander doesn't report the PTT** (Settings →
    Radio) says Yes. When Commander says the radio transmits, it is never tuned. After each Tune
    the radio is read at once, without waiting for the next poll.
  - **The radio box with Commander** shows the frequency with the wheel on each digit, the band and
    mode lists, and in split one more line for VFO B with the transmitting frequency, which the wheel
    moves too; the wheel moves one VFO only. A spot that says where it listens, or the SPLIT button,
    puts the radio in split (first where it listens, with the mode, then where you transmit), and the
    next Tune without split ends it. Out of split there is no B line, because Commander says
    nothing about the other VFO. No S-meter either: Commander doesn't share it.
  - **Starting Commander with DX Agent:** with **Start DXLab Commander with DX Agent** ticked
    (Settings → Radio), DX Agent opens it at start when it isn't running and closes it on exit, and
    leaves alone the one you opened. Its program is set there too; empty is
    `C:\DXLab\Commander\CI-V Commander.exe`.
- **Split:** when a station's spots say where it listens (**UP 5**, **UP 1-3**, **QSX
  14.205**...), Tune puts the radio in split, and the message says it ("split: TX 14026.0 kHz"):
  AetherSDR opens a second slice that transmits there (TCI); through OmniRig and Hamlib, where the
  station listens goes to VFO B, and the radio keeps listening on VFO A. **UP** alone goes up 1 kHz on CW and RTTY, 5 on phone (you can
  change it). While you transmit, the frequency DX Agent shows is still the receiving one.
  The next Tune to a station without split ends it, whoever set it (WSJT-X or you too).
  Not on FT8 and FT4. Settings → Radio → **Split when the spot says so**, on by default.
  With AetherSDR, the slice that transmits takes the mode of the one that listens, and there is
  one split at a time: a split on another slice ends the first. Each split needs a free slice (a
  FLEX-6400 has 2, a 6600 4); with all of them open, AetherSDR can't open it and the split stays off.
- **Not while transmitting (TCI):** a Tune while the radio is on the air doesn't move it, nor
  give WSJT-X a new call. Settings → Radio → **While transmitting**: don't tune (the default), tune
  when the transmission ends, or tune anyway. DX Agent never keys the radio.
- **WSJT-X:** tick **Also send the call to WSJT-X** in DX Agent, and in WSJT-X tick Settings →
  Reporting → **Accept UDP requests**. Clicking an FT8/FT4 spot puts the radio on the FT8/FT4
  frequency, fills in **DX Call** and **DX Grid**, and moves the audio to the station's
  frequency; you click **Enable Tx**. With TCI, WSJT-X's slice is the one that moves, so WSJT-X
  follows a band change. The call goes straight to WSJT-X, where its Status comes from, in a blink
  (no PowerShell behind it); and if the radio is already on that dial and in that mode, it isn't
  moved at all: only WSJT-X gets the station. With WSJT-X closed the radio still tunes, and a notice says WSJT-X didn't get the station.

## 7. Let DX Agent see your QSOs at once

DX Agent reads your log file at start and whenever it changes. But many loggers write that file
only now and then (Log4OM makes a backup every so often), and meanwhile a station you just
worked keeps alerting. To avoid that, your logger can tell DX Agent each QSO as you save it:

- **Log4OM 2: nothing to do.** DX Agent reads the new QSOs straight from Log4OM's database,
  every 10 seconds.
- **Other loggers, over UDP:** in your logger, add the destination `127.0.0.1`, port `12065`,
  next to the ones you already have. That port is in Settings → Other → **UDP port for logged
  QSOs**, under "Check the log file every". It isn't the dashboard's port (8073) nor the radio's
  (TCI's 50001, say): don't mix them up.

| Logger | Where |
|--------|-------|
| **N1MM Logger+** | Config → Configure Ports… → **Broadcast Data**: tick **Contacts** and add `127.0.0.1:12065` |
| **DXLog.net** | Options → Configure network: QSO broadcast `127.0.0.1:12065`; Options → Broadcast: QSO and **Use N1MM QSO format** |
| **HRD Logbook** | Tools → Configure → QSO Forwarding → **UDP Send**: `127.0.0.1`, port `12065` (not tested with HRD yet) |
| **WSJT-X / JTDX** | for their QSOs, usually not needed: your logger gets them and passes them on to DX Agent. Needed for what they decode (below) |

- **Loggers without UDP** (DXKeeper, Logger32, N3FJP...): if they write an ADIF file as you log
  (or export one automatically), add that file in Settings as a second log file, under the
  main one.

When a new QSO comes in, the alerts already listed update by themselves and stop saying "new
band" once you've worked it. QSOs received over UDP are kept until your log has them: closing
DX Agent before that doesn't lose them.

### What your WSJT-X decodes

If WSJT-X (or JTDX) sends its messages to DX Agent, each station you decode is one more spot, like
a cluster one: if it's something you want (a new country, a new band, your watchlist...) it shows
in the list even if no one spotted it. It counts as heard **0 km from you**, so the **Near you
only** filter always shows it. The row says your call, the SNR and the message (WSJT-X), and a
**WSJT-X** pill in the header shows the decodes coming in.

It comes on the same port as the QSOs. WSJT-X sends to one destination (Settings → Reporting → UDP
Server), so if another program already uses it (Log4OM, JTAlert, GridTracker):

- **a multicast group:** in WSJT-X, UDP Server `239.255.0.1`, port `2237`; in DX Agent,
  Settings → Other → **UDP port for logged QSOs** `2237` and, next to it, the multicast group
  `239.255.0.1`. DX Agent and the programs that join groups (GridTracker, JTAlert) hear it at
  once;
- or **the program that already gets it forwards it** to `127.0.0.1:12065` (JTAlert and
  GridTracker can resend WSJT-X's messages).

The station you call in WSJT-X (a double click on its decode) opens in DX Agent's Station tab:
what you have of its country, the path, VOACAP... Its row in the alert list comes into sight and
flashes, and the map goes to it (if it was out of view) and marks it with a halo, even when it gave
no alert of its own. The same when you pick a station on the map, on the panadapter or in the
lookup box. Decodes of the period in which you change band
don't count on the new band.

## 8. DXpeditions

![The DXpeditions tab](images/dxpeditions.en.png)

The **DXpeditions** tab shows the active ones and those starting in the next 30 days,
gathered from NG3K, 425 DX News, Club Log and DXQSL's DX Calendar. The ones DXQSL announces without
dates are listed apart, under **No date announced**: they don't alert or show on the map until a
source gives their dates.

- Each card says what it adds: **ATNO**, **Not confirmed**, or how many bands you have (for
  example "3 of 10 bands").
- **ON THE AIR** (green frame) = spotted in the last 15 minutes, with its frequency (click to
  tune).
- **Order:** **On the air** (the ones transmitting first), **Most Wanted** (the most wanted
  country on Club Log first) or **Date**.
- **only needed** hides the ones you have on most bands (those on the air still show).
- **List or Timeline**, at the top: the timeline has one row per DXpedition by date, from a week ago
  to 30 days ahead, coloured by what you need (red a new one, amber not confirmed, turquoise fewer
  than half your bands, violet half or more, grey all of them), with a legend whose click hides or
  shows each status. A click on a bar opens its grid. **« 60 days** widens the panel and shows 60
  days; the timeline has its own order.
- **When one ends:** once its announced end date has passed, DX Agent reads the sources again
  before taking it off the list. If one of them extended it, it stays with the new date.
- When you open a DXpedition that uploads its log to Club Log, DX Agent looks for your call in
  their log: it shows the bands and modes you're in, and warns you if a QSO of yours isn't in
  theirs.
- **LIVE:** a station that is uploading its log to Club Log right now shows a line with the UTC
  time of its last QSO and how long ago it was; a click opens its livestream. The Station tab's
  **Log on Club Log** box shows the same line for any live station, DXpedition or not. If they are
  uploading now, a QSO of yours missing from their log is worth checking; if their log hasn't
  moved for hours, they may not have uploaded it yet. When a QSO is logged with a live station,
  DX Agent listens to its stream for 15 minutes and tells you when a new record appears with the
  same callsign, band, mode and frequency; it works from the panel and for QSOs received over UDP
  from WSJT-X and other loggers. The stream carries no date or time per QSO, so only the records
  that appear after the watch starts are compared.
- **One that hasn't started yet** also shows its box in the Station tab, with its dates and
  **starts in 17 days** (or **starts tomorrow**). It doesn't alert until it starts.

## 9. Activations: POTA, SOTA, IOTA...

![Activity: any activation, with new references](images/activity.en.png)

The **Activity** menu (next to the mode filters) shows only activations: **POTA, SOTA, IOTA,
WWFF, BOTA, COTA** (castles), **LOTA** (lighthouses), **TOTA, ROTA, JOTA, YOTA** and **EME**, with
how many stations are on in the last hour. Its first option, **none**, turns the Activity filter
off.

- With an activity picked, the list also shows its spots that made no alert (**SPOT** rows),
  such as a park in a country you already have. One row per station, band and mode (the latest
  spot, **×N** how many), grey if it adds nothing, in colour if it still adds something.
- Each row shows the reference (`POTA US-5584`, `SOTA W7A/MN-001`...). Hover over it for the
  park's or summit's name, and for summits their altitude and points.
- **NEW REF:** with an activity picked, a summit, park, island or castle you haven't worked
  **on that band** is marked new, even if you have the country confirmed. DX Agent knows what
  you worked from the references in your log and from your QSOs with activators it saw on the
  air (since you started using it).
- **ACTIVITY alert:** in Settings → Alerts → **Activations** you pick the programs that alert:
  POTA, SOTA, WWFF, IOTA and COTA (none by default). With one picked, a reference you haven't
  worked on that band is an **ACTIVITY** alert, priority 5, even if you already have the country;
  once you work it, it turns WORKED. It follows **Only alert when heard near you**, and the **Near
  you only** filter also keeps the grey rows heard near you. To get it on Telegram, pick
  **Activity** in its types and set the level to 5: the message names the reference.
- On the map, with an activity picked, summits are mountains and parks are pine trees, at their
  real location: red if you haven't worked that reference, amber worked, green confirmed. With no
  activity picked they are a dot like any other station.
- **The References tab** (it shows while an activity is picked): every summit, park, island and
  castle you worked (POTA, SOTA, WWFF, IOTA, WCA), program by program: how many worked, confirmed
  and confirmed by paper QSL, and each one with its name and place, the bands, **C** confirmed /
  **W** worked and your latest QSO. You can see all of them, the confirmed ones, those with a
  **QSL** (paper card) or the unconfirmed ones. Click one for **your QSOs with it** (call, date,
  band, mode, ✓ confirmed in LoTW, ✓ QSL by card) and, for POTA or SOTA, its card. *Confirmed* means the QSO is confirmed in LoTW or by QSL;
  each program's own credit is on its site (pota.app, sotadata, wwff.co).

## 10. The map

![The map: alerts, DXpeditions, the night and your QTH](images/map.en.png)

Click **Map** (next to **List**). The filters work the same as in the list.

- **Dots:** alerts, coloured by type. **Diamonds:** active DXpeditions (green frame = on the
  air). **Mountains and pine trees:** summits and parks. **Blue dot:** your QTH.
- A dot fades 10 minutes after the station's last spot and more after 30: a faded dot is where
  it was, not where it is. Hover it to see how long ago.
- The shaded area is where it's night (its edge is the grey line). **Night (greyline)**, in the
  **Layers** menu, turns it off.
- **Save the map as a PDF** (the button beside the map's controls, or Ctrl+P) saves it exactly as
  shown; the desktop window has **Save PDF…** in its map bar.
- Picking a station draws the path from your QTH, with heading and distance, and the receivers
  that heard it.
- **Click a country** (or near a small island): the Station tab shows it as a lookup does: its
  card, the beam headings to its centre, its status and grid.
- Mouse wheel or **+ / −** to zoom (down to 2° across; the azimuthal map to 64×), drag to move, **⟲** for the whole world. Dragging east or
  west goes round the world (past the Pacific, the map continues on the other side).
- **Rectangular / Azimuthal** (the first menu in the map's bar): the azimuthal map is centred on
  your grid square, so the short path to any station is a straight line from the centre: its
  beam heading is the angle, north up, and its distance the radius, with circles every 2,500 km.
  Under the mouse, a dashed line says the heading and distance to that point. Everything else
  (DXCC, WAZ, WITUZ, Grids, the alerts, the night) works as on the rectangular map. It needs your grid
  square.
- **Globe** (the same menu): the Earth as a sphere centred on your grid square, which you turn by
  dragging; the wheel and **+ / −** zoom around its centre and **⟲** centres it on you again. It
  draws only the side facing you, with a graticule every 30° instead of the circles. The layers and
  menus are the azimuthal map's (DXCC, WAZ, WITUZ, Grids, APRS, References, the alerts, the station
  picked with its great-circle path, and the greyline across the sphere). While it turns, the fills,
  squares, prefixes, APRS and references are left out and come back when you let go. It needs your
  grid square.
- **DXCC** (top left) paints each entity by your award standing: green = confirmed, amber =
  worked, red = missing. Pick Mixed, Phone, CW, Digital, one band, Satellite or the Challenge.
- **WAZ** paints the 40 CQ zones the same way, with its variants (by mode, by band, 5BWAZ...).
- **WITUZ** paints the ITU zones by the RSGB's Worked ITU Zones: WITUZ (70 of the 75 zones on
  80-10 m), 5BWITUZ, WARC and Top Band with their classes, or Mixed, Phone, CW and Digital by band.
  Confirmed by LoTW or a paper QSL (no eQSL).
- **WAS** paints the 50 US states by your standing: green confirmed (LoTW or a paper QSL), amber
  worked. Pick Mixed, Phone, CW or Digital, and a band. The state is the one your logger saved
  with the QSO.
- With one band (or mode) picked in the filters above, DXCC and WAZ paint that band ("12 m
  (filter)"), unless you picked one in their own menus.
- **Grids** (in the same menu as DXCC and WAZ): the Maidenhead grid, as GridTracker shows it.
  The 324 fields (FN, GF...) with their names and, zoomed in, the squares (FN31) with theirs. The
  squares you worked are painted: green confirmed, amber worked. Pick the mode (Mixed, Phone, CW,
  Digital or Satellite) and the band: **6 m** for FFMA, one band for VUCC. The summary says how
  many squares are confirmed, worked, and in how many fields. It follows VUCC's rules: confirmed
  means LoTW or a paper QSL (not eQSL), and repeaters and internet links never count. The square
  is the one your logger saved with the QSO (and each one in VUCC_GRIDS, for a station on a line
  or a corner); a QSO saved without a locator counts for no square.
- **On the air** (in the Grids view, ticked by default): the stations heard with a locator in the
  last 15 minutes, alert or not, in their square: those your WSJT-X decodes and RBN's FT8/FT4
  spots, on the bands and modes you alert on. Outlined **red**: a square you haven't worked on
  that station's band; green: one you have. Click one to open it in the Station tab, with its
  frequency and the beam heading to its square.
- Hover a square for what you have there in the band and mode picked (each band, its modes, ✓
  confirmed) and who is on the air in it.
- **References** (next to DXCC / WAZ): your POTA parks and SOTA summits, green confirmed, amber
  worked. Click one for its card, its beam heading and distance, and your QSOs with it, in the
  Station tab.
- **DXpeditions** (next to DXCC / WAZ / References): which diamonds show: those **on the air**
  (the default), those **needed**, **all** the active ones, or **no**. The station open in the
  Station tab always shows.
- Several DXpeditions at the same place (four at Koror, Palau, say) sit on a small ring around
  it, so each one can be clicked.
- **Fold:** the bar at the top (DXCC / WAZ / Grids and their menus) and the legend at the bottom
  each have a chevron that folds them to one line, to give the map more room. The browser
  remembers it.
- **The heading box** (the station picked, its beam, the long path and the distance) sits at the
  right of that bar, or under it when the map is too narrow.
- **Layers** (the button under the zoom): **Admin-1**, the boundaries of provinces, states and
  regions (Natural Earth, 1:10m), **Time zones**, **Night (greyline)**, and the **CQ** or **ITU**
  zone lines, one or the other, over any view. Admin-1 starts off, downloads 21 MB the first time you turn it on and shows from 6× in;
  not on the azimuthal map. The browser remembers each layer.
- **Time zones** draws the zones' lines and, in each region with room for it, the local time now
  with its offset (UTC−3, UTC+5:30), in grey where it is night. It is standard time, without
  daylight saving. Under it, **In colour** paints the map like a printed time zone map: the same
  colour is the same time. Turn it off to keep only the lines. The layer comes with the program:
  nothing is downloaded. On land the zones are © OpenStreetMap contributors (ODbL).
- **APRS** (2 m): the APRS network around you, within 400 km: **■ iGates**, **▲ digipeaters** and
  **● fixed stations**, and a thin line from a station to the iGate that heard it directly in the
  last 10 minutes, grey below 150 km and brighter from 150, 300 and 600 km. On a normal day the
  lines are short; in an opening the long ones show up. Turn it on in Settings → Propagation
  (VOACAP), in the VHF card, with the **APRS** box (it needs your callsign and grid square); the
  connection to APRS-IS is read only, nothing is sent. The **APRS** menu on the map's bar hides
  the layer, shows the infrastructure or adds the mobiles. LoRa APRS is left out.

![The Grids view: the squares you worked and confirmed, and the stations on the air in their square](images/grids.en.png)

## 11. CQ DX Marathon

The [CQ DX Marathon](https://dxmarathon.com) scores one point for each country and one for each
CQ zone you work: in the year (January 1 to December 31) or in the **Sprint**, ten days in
October. To follow it: Settings → **CQ DX Marathon** → **Track the countries and CQ zones I
work**; pick the year or the Sprint (with its dates), the modes your entry counts (all, one, or
**Classic**: CW and SSB) and, if you have several callsigns, which ones count (up to 2, as the
rules allow). A UK call with no region letter (G0ABC, M3QRS) counts as England, as the 2027 rules say.

- **The Marathon tab** (next to DXpeditions) shows the period, your score (countries + zones),
  the 40 CQ zones (green = worked) and the countries: **Worked**, with the QSO that counts (click
  it to open the station), or **Missing**, with a search box. The tab's number is your score.
- **Filters:** at the top of the tab, **Mode** (all, CW, Phone, Digital or Classic) and **Band**.
  The score, the countries and the zones follow the one you pick. It only changes what you see, not
  the alerts or the modes that count in Settings.
- **Your place on the [public leaderboard](https://entry.dxmarathon.com/leaderboard)**, under the
  filters, with the day you uploaded your entry. When your log already adds up to more, it tells you
  to upload it again. With a filter other than your entry's mode, it shows the place you would get
  there, an estimate marked with ≈. The list is downloaded at most once an hour, only while you look
  at the tab, and nothing of yours is sent.
- **MARATHON alert** (purple): a station that adds a country or a zone, even in a country you
  have confirmed for DXCC. Country and zone alerts can be turned off separately. The MARATHON
  filter and the tab only show while you follow the Marathon.
- **Countries:** the CQ DX Countries List: the DXCC entities plus Sicily (IT9), African Italy
  (IG9/IH9), Shetland (GM/s), European Turkey (TA1), Bear Island (JW/b) and 4U1VIC.
- **Zones:** the QSO's zone in your log, else the call's. A US, Canadian or Russian station can
  be in another zone than its call says.
- **The Marathon's lists:** DX Agent downloads the lists the Marathon publishes once a day
  ([dxmarathon.com](https://dxmarathon.com/resources/data-formats/)): valid calls and their notes,
  Zone 2, Antarctica, Shetland, bad spots and invalid operations.
  - **Where the station is:** in spots and the Station tab the list wins, on the dates it gives
    (VY0ZOO in zone 2, a KC4 in Antarctica). For a QSO in your log, the zone and country your logger
    saved come first; the list fills in what's missing.
  - **A bad spot** that day gets a red **✗** in the alert list; hover it for the right call when the
    list gives it. An invalid operation is marked the same way, and doesn't count for the Marathon.
  - **A verified call** gets a green **✓**: the call itself (not a prefix) that the list of good
    calls vouches for that day, such as a resident, a DXpedition within its dates, or a station in
    Antarctica, Zone 2 or Shetland. It shows in the alert list, in the QSO form beside the country
    (the note in the tooltip) and in the Station tab, whose box says **Verified by the DX
    Marathon**. When the list also calls it bad, the ✗ wins.
  - **The Station tab** shows the call's **DX Marathon notes**, current ones first. Notes on a whole
    prefix (`GB*`, `TC1*`) are only shown.
- DX Agent doesn't submit your entry. **Export ADIF for the entry**, on the Marathon tab, writes a
  file with the QSOs of the year or the Sprint; upload it at
  [entry.dxmarathon.com](https://entry.dxmarathon.com). QSOs missing the country, CQ zone or region
  get them filled in by the Marathon's rules.

## 12. LoTW

- **Who uploads to LoTW:** DX Agent downloads the ARRL's public list every day and shows, in
  each alert, whether the station uploads to LoTW. No password needed.
- **Your confirmations:** with your LoTW username and password (Settings → LoTW → **Download my
  LoTW confirmations**), DX Agent downloads your confirmed QSLs every 12 hours, so "confirmed"
  stays current even if your logger isn't synced. The first download can take a few minutes; if
  LoTW is busy or doesn't answer, DX Agent tries again by itself every 10 minutes and carries on
  where it stopped.
- **LoTW as your log:** with no ADIF file, choose Settings → Station → **Your log** → **LoTW
  only (no ADIF file)**. Only what you uploaded to LoTW counts.
- **Several callsigns:** one LoTW account with every callsign's certificate is enough: each
  callsign takes its own confirmations.
- **Uploading to LoTW** from DX Agent: with DX Agent's logbook (section 13).

## 13. DX Agent's logbook

DX Agent can keep your log itself, instead of reading your logger's file: Settings → Station →
**Your log** → **DX Agent's logbook**. Its options are in Settings → **Log**.

- **Each of your callsigns has its own logbook**, with every field of every QSO. They never mix
  (each uploads as its callsign); alerts, DXCC and WAZ still count them together.
- **Import your logger's ADIF once:** Settings → Log → **Import ADIF…**, or **Import QSOs…** in
  the Log view's **Actions** tab (with All, you pick which callsign). Only that callsign's QSOs go in,
  a QSO already there is skipped, and one the file brings twice (same call, minute, band and mode)
  goes in once. A backup is made first, and one every day (the last 10, in
  `data\backups`). With more than one callsign, when the file brings QSOs that don't say which one
  made them (no STATION_CALLSIGN), they are shown grouped by operator before the import and you pick
  which logbook each group goes to, or to leave it out.
- **QSOs under the wrong callsign:** the Log view filters by operator and station, and **Move to:**
  takes the QSOs shown to another of your callsigns, with a backup first. Its bar is off by default:
  turn on **Move to another callsign** in Settings → Log.
- **Empty…**, beside each callsign in Settings → Log, deletes all its QSOs after asking, with a
  backup first (import it and they come back). The other, synced copy deletes them too. For a
  callsign other than your main one, it also offers to remove it from your callsigns.
- **To go back to a backup**, import its `.zip` the same way: the QSOs that are missing come back
  in.
- **Backups in the cloud:** Settings → Log → **Backups** picks the folder (**Browse…**, or the
  **OneDrive**, **Google Drive** or **Dropbox** buttons if they're on your PC), how many hours apart
  and how many to keep. In a OneDrive, Google Drive or Dropbox folder, its program uploads them to
  the cloud. **Back up now** makes one at once. If the folder isn't there (the drive isn't
  connected), the backup goes to `data\backups`.
- **New QSOs** come in over UDP from your programs, as before (WSJT-X, N1MM, Log4OM... section 7),
  with DXCC, country, zones and continent added, or from the **console** under the list. QSOs
  imported without a name, QTH or grid square get them from your callbook.

**The console**, docked at the bottom under the list, the map and the Log view, the same in all
three, so the spots stay in sight while you log:
- **On top, your radios** (more below), and after them **Tune**, for the station you picked.
- **Under them, the form** on one line: call, kHz, band, mode, the reports and **Log QSO**.
  **Show details** opens the rest: your call, date and time, name, QTH, grid square, references and
  comment.
- **At the right, the WinKey's messages**, when you have one (more below).
- **Log a QSO**, at its top left, folds it to the radios alone, in any view, so the list gets the
  room; a click opens it again. The browser remembers how you left the console and its details;
  editing a QSO opens both.
- **Last QSO**, at the end of the form's line, says the one you just logged; its **✎** opens it in
  the form to correct it, wherever you are.
- **Recent QSOs**, a tab above the form in List and Map: the last QSOs you logged (5, or 1 to 8 with
  its picker), each with its **✎** to correct it and its **✕** to delete it, without going to the
  Log view. It shows the log of the form's **Station**. Its right half, **With**, shows your QSOs
  with the station in the form: how many and how many confirmed, the bands you worked it on (solid
  the confirmed ones), and each QSO with its reports, LoTW / QSL / eQSL and its **✎**. A station you
  never worked says **New**; **and N more** opens the Log view with all of that call's QSOs. With
  a narrow console the two halves stack.
- **The List button**, while you are in the Log view, counts the spots that came in, in the colour
  of the most wanted, until you go back to the list.
- On a narrower screen, the fields and the WinKey's column get narrower.

**The QSO form** fills itself when you pick a station in the list or
on the map (the call, its grid square, the park or summit), with the frequency and mode your radio
is on (through OmniRig, Hamlib or TCI). **In split**, a **TX kHz (split)** box shows beside kHz with
where you transmit; if the radio doesn't say it, it takes the kHz you listen on. You can type a
frequency there, or how far up or down it is, as a pileup says it (`+1`, `up 1.5`, `dn 2`). The QSO
is logged where you transmitted and where you received. The date and time follow
the clock until you type them, so the QSO is logged at the time you save it. Typing a frequency
stops following the radio until the next station; picking a mode stops following only the radio's
mode, and the frequency still follows it. A call typed by hand
shows its station once you stop typing, in the Station tab too (without changing tabs). **QSY:** a
frequency in kHz in the call field (`14025`, `7012.5`) and Enter tunes the active radio there,
logging nothing. **Esc** in the call clears it, and what DX Agent filled for
that station. **Log QSO** (there or in the Station tab) saves it and says what it adds to your log
("new band"). The RST is filled for you: 59 on phone, 599 on CW. With more than one callsign,
**Your call** picks which logbook it goes into. It also has **Name**, **QTH**, grid square,
**References** (park, summit, island) and **Comment**; **Now** sets the date and time to this
moment and takes the radio's frequency and mode again, and **Clear** empties the form. Beside **Call** you see the station's country, in red for an
ATNO, with the DX Marathon's ✓ or ✗ when its list says so. **Tab** goes Call → RST sent → RST
received → **Log QSO** (Shift+Tab back); in the call box, Super Check Partial's suggestion takes
Tab first. Its station shows in the side panel's **Actions** tab:
callbook, the **earlier QSOs** with it, and **This call**, a table of the bands and modes you
worked it on (**✓** green confirmed, amber worked, **NEW** a band and mode still new for its
country; never phone on 30 m, which has none).

**Super Check Partial.** As you type the call in the console, the calls that match show above it,
over the list's last rows:
- **Those on the air first:** the one spotted on your frequency (with a green dot), then those on
  that band, then those on others. Then those in your log, marked **worked**, and last those in
  supercheckpartial.com's file, the one contest loggers use, marked **SCP**. Those in both have both
  marks.
- **Each in its colour**, that of what it adds, as in the list (an ATNO in red).
- **With the call empty** it shows who is spotted on your frequency.
- **Tab** completes the station on your frequency when it is the only one starting with what you
  typed (the rest of it shows faint in the box). **Alt+1** to **Alt+9**, or a click, pick the others.
  A `?` stands for any one character.
- **Did you mean** shows when someone on the band is one character off a whole call you typed by
  hand: not one picked from the list or the map, not while you're still typing it, and not when the
  call you typed is spotted on that band itself. **Not seen** shows when it is nowhere, and **your
  callsign** when it is one of yours.
- **In green:** the whole call, when it exists (`K1TTT`, say, which is in Super Check Partial).
- **Settings → Log → Super Check Partial** picks what it suggests (spotted, worked before, Super
  Check Partial, or only one), which modes' spots count (without digital, FT8 and FT4 don't fill the
  list), the minutes and kHz of "on the air" and "on your frequency", how many spotted at most (5,
  so the list doesn't get long), Tab and Did you mean. **Update
  now** downloads the file at once.
- **Esc** or **Alt+W** clear the call. **Ctrl+W**, other loggers' key, closes the tab in a browser:
  with a call typed and not saved, it asks first.

**The radios**, on top of the console, show your radio the way AetherSDR shows a slice. In the list
and the map, each VFO or slice is a tile, side by side (more than fit go to a line below). In the
Log view, with room to spare, the radio keeps its whole window, in a column at the console's left,
a line between it and the form. With the console folded, the Log view shows the same strip of
radios as the list and the map.
- **The VFO the form follows** is large, with its letter in its colour (A cyan, B magenta, C green,
  D yellow), **TX** on the one it transmits on (filled red while it does), **SPLIT**, and its band
  and mode.
- **SPLIT is a button:** a click puts the radio in split (transmitting on its other VFO in the same
  mode) and another click ends it, back on VFO A. VFO B (the TX slice, on a Flex through TCI) goes
  up from where you listen as for a spot that says "UP" alone: 1 kHz on CW, RTTY and data, 5 kHz on
  phone (Settings → Radio); down if up leaves the band. The knob or the wheel moves it after. Beside it,
  how far you transmit from where you listen: **▲2.5** up, **▼3.0** down, **±0.0** the same,
  following the knob. On a radio without targetable VFOs (an IC-9100 and other Icoms) DX Agent
  can't read VFO B: the offset is the one DX Agent set, so move it from DX Agent.
- **The mouse wheel over a digit** moves that frequency by the digit's value: the TX one in split
  (within the band), and the big one where you listen, without touching the split. The number
  changes at once and the radio follows when the wheel stops.
- **On TCI and Hamlib, an S-meter** shows beside the frequency.
- **The other VFO**, or AetherSDR's other slices, show beside it (in the Log view, under it).
  Tiles one over the other line up in columns: letter, frequency, band, mode, S-meter, then TX
  and SPLIT.
- **On AetherSDR each other slice has its own controls:** the wheel on its digits and its band and
  mode lists change that slice alone, without touching the split or the form. The split's TX slice
  has the wheel (within the band) and the mode, not the band.
- **In split through Hamlib or flrig, VFO B has its own mode list**, to transmit in another mode
  than A's. No band: B is on A's band. Going into split, B already takes A's mode.
- **A click on the other VFO puts the radio on it**, through Hamlib, or OmniRig where the
  radio's file allows it (a TS-590 does, an IC-9100 doesn't). Through Hamlib, DX Agent reads both
  VFOs once when it connects (a blink on the radio's display), and then that VFO shows where the
  VFO was the last time the radio was on it; **in split** it reads it from the radio as you work,
  so it follows the knob.
- **The band and the mode are lists that change them on the radio.** A band takes it back where it
  last was on it, in its mode then; the first time, to CW, SSB or FT8 by the mode it is in. A mode
  (CW, LSB, USB, DATA, RTTY) keeps the frequency.
- **With two radios** they show side by side, with the active one's name in colour; a click on the
  other one makes it the active one.

**CW with WinKey:** if you have a K1EL WinKeyer (WK2 or WK3), turn it on in Settings → Radio →
**CW with WinKey**, with its port and speed (**Test** says whether it finds it). A column shows at
the console's right, with the speed on top, a button per message you set, three a row, and
**Stop** at the bottom, beside what is going out:

- **Out of the box:** **CQ** (`CQ DE {MYCALL} K`), **5NN** (`{CALL} 5NN`), **TU** and **73**.
  `{MYCALL}` is the callsign you work as and `{CALL}` the station in the form. You edit them in the
  same Settings, up to 12.
- **Each message has its key**, **F1** to **F10** or none (F11 and F12 stay with the browser), and it sends it in the list, the map or
  the Log view, also while typing in the form and with the console folded. Out of the box, F1 to
  F4; a new one takes the first free. **Stop**, or **Esc** in the console or while something goes
  out, cuts at once.
- **The button of the message going out stays lit** until the WinKey says it ended (the one you
  pressed, or the one queued behind it if you pressed another).
- **Under the buttons** you see the message going out, its call filled in ("9X5KM 5NN"), each character
  lighting up as the WinKey sends it.
- **The speed** changes right there: **−** and **+** beside the WPM, by 1, or **PgDn** and **PgUp** in
  the form, by 2. It changes at once, also in the middle of a message, and is kept.
- With no call in the form, a message with `{CALL}` isn't sent.
- Without the WinKey on in Settings, the column doesn't show.

**LU5FF's CW / Voice Keyer 1.0.3:** the Windows package brings Javi – LU5FF's keyer in its `keyer`
folder, now in 1.0.3. In Settings → Radio → **Who sends the CW** pick **DX Agent's WinKey**, **The external
keyer** or **None**. With **None**, DX Agent sends no CW and the console shows neither box. With the keyer, the WinKey column gives way to a box with **Open the keyer** (Alt+K), which
starts it or brings its window to the front, only from the station's PC. The 1.0.1 adds TX by slice
and split on demand in AetherSDR, a recorder of voice memories with the microphone or the loopback,
a mirror of DX Agent's log, the **Normal**, **Compact** and **Very compact** views, free text in
CW, a **TONE** button and a TCI command window. The 1.0.2 makes its band map faster, reads and
drives OmniRig directly, keeps its dialogs in front with **Always on top**, warns about the voice
recorder's level and errors, and puts a brake on TX frequency jumps. The 1.0.3 shares the picked station with DX Agent: the one
you pick in the list or on the map goes to its QSO form (with the name and QTH from your callbooks
and the grid square), and the one you pick or type in the keyer shows up in the dashboard; it also
hides the TCI options when the radio isn't on TCI.

**ESM (Enter Sends Message)**, as in N1MM, off by default: turn it on with the **ESM** button in the
WinKey column, in Settings, or by typing `ESMON` (`ESMOF` turns it off) in the call field and Enter.
It needs messages on F1, F2 and F3. On, Enter steps through the QSO:
- **With no call**, it sends the CQ (F1).
- **With the call**, it sends the report (F2) and the cursor goes to the received RST, with the
  mode's 599 selected: in a contest the report is always that one, so call → Enter → Enter logs
  the QSO. Another report is typed over it.
- **In the received RST**, empty sends **?** for a repeat; with the report typed (or **F3** from any
  field), it logs the QSO and only then sends the TU (F3). If it isn't logged, no TU goes out.
- Beside the button it says what Enter will do (CQ, 5NN, ?, TU + log). Editing a QSO, Enter saves as
  always.

**Callbooks:** name, QTH and grid square from **QRZ.com**, **HamQTH** or **QRZCQ**, with your own
account on each (Settings → Log). **Ask first** picks the one asked first: HamQTH, say, if you have
no QRZ.com subscription.

**The Log view** (next to List and Map): your log at full height, the console under it, newest
first, 25 QSOs a page (or more), with a search by call (a **×** inside the box empties it and brings the whole log back), a sort by
any column (click its header), and filters in the side panel's **Actions** tab (shown only in the
Log view), one under another: **Band**, **Mode** (CW, phone,
digital, FT8, FT4, RTTY), **Country**, **Date** (from and to), **LoTW** (confirmed, the last
download, uploaded not confirmed, not uploaded), **Club Log** (uploaded, to upload again, rejected,
not uploaded), **QSL card** (received, sent not received, none) and **DXCC** (**New country,
unconfirmed**: QSOs worked and not confirmed in a country where you have none confirmed). A click picks a choice and
another click takes it off; each says how many QSOs it would show with the other filters as they
are (with 20m picked, the modes say how many on 20m). The country is found by its name (as your log
writes it: "Spain") or by a prefix (`LU`, `VP8`, `3Y`, `LU5`). **Clear filters** takes them off.
A strip of icons at the tab's right goes to each part, with a dot on those that have a filter on.
Each part of the tab folds with a click on its title, and the browser remembers how you left it; an
icon on the strip opens a folded part and takes you to it.

The **LoTW** and **CL** columns say where each QSO stands: in LoTW, **✓** confirmed and **↑**
uploaded; in Club Log, **↑** uploaded, **↻** to upload again (you edited it) and **✗** rejected (the
reason, with the mouse on it). The **QSL** column says your paper cards: **✓B** received by the
bureau, **✓D** direct, **↑** sent; a click on it opens that QSO's card.

**Paper QSL cards**, in the **QSL cards** part of the Actions tab:
- Pick **Received** or **Sent**, type the call on the card: your QSOs with it show (any band, mode
  and logbook; `JE3CYH` also finds `BW/JE3CYH`).
- Tick the ones the card confirms, pick **Bureau** or **Direct** and the day, and press **Enter** or
  **Mark received** (or sent). The call empties for the next card.
- **Take back** unmarks them. A QSO picked or edited in the list brings the section to it, with
  its card as it is, to correct it.
- The awards count a card at once (DXCC, WAZ, WAS, grids). A card received on a QSO already
  uploaded to Club Log is sent again with it (Club Log counts paper QSLs).

**Mark as uploaded**: each row has a checkbox, and the bar marks the ticked QSOs (or, with none
ticked, all those the search and filters show) as already uploaded to LoTW, Club Log or QRZ.com,
sending nothing: for QSOs that service already has, as with a log imported from a logger that had
uploaded them. It also clears that service's rejection. A log exported from Club Log comes in marked
as already uploaded there. This bar and **Duplicates** are turned on in Settings → Log; both are
off out of the box.

**Duplicates**, also in the Actions tab (closed until you click its title), lists the QSOs your log
has more than once: same call, minute and band. Those that also share the mode are the same QSO
saved twice; in another mode they are two QSOs (a DXpedition worked on SSB and on CW) and stay.
- The **✕** deletes the one you pick, with the same confirmation as the row's.
- **Fix all** keeps one per group (the one already uploaded to LoTW, Club Log or QRZ; if none, the
  most complete) and deletes the others. It says how many first.
- Deleted QSOs are kept aside in the logbook, and aren't deleted from LoTW, Club Log or QRZ.com.

**Export ADIF**, beside **Import QSOs…** in the Actions tab, saves the QSOs the log shows, with its
search and filters as they are (none: the whole log; **All**: every callsign's logbook together),
oldest first, with every field each QSO has, as `DXAgent-<CALL>-<date>-<time>.adi` in your browser's
downloads.

**Fill from the callbook**, in the same bar, completes the QSOs the log shows that lack a name, QTH
or grid square (and their state and county on the way), without overwriting anything. It first uses
what your other QSOs with the same callsign already say, with no lookup; the rest are asked to your
callbook accounts, once per callsign and with a one-second pause, in the background. Before starting
it says how many QSOs and callsigns there are; while it runs, the jobs' box shows the progress and a
**Stop** button, and at the end how many were filled, how many came from your own log and how many
callsigns no callbook knows. A callbook that refuses the login (QRZCQ without Premium, for one) is
left out and the others go on. If it ends while you are in another view, the result shows when you
come back to the Log. The desktop window has the same button.

**A click on a QSO opens it right there**, over its row, with all its fields: **Save changes** (or Enter)
changes it without leaving the view, **Delete** deletes it once you confirm, and Esc or a click
outside leaves it as it was. **RX kHz** and **TX kHz** say where you listened and where you
transmitted, here and in the console's ✎: out of split they move together, so fixing a typo doesn't
make a split, and two different ones save the QSO in split. Name, QTH and grid it lacks are filled from your callbook, marked, and
saved only with Save changes. **✎**, a double click or **Edit this QSO** edit it in the console (**Save
changes**), and **✕** deletes it once you confirm. **With several callsigns**, the **Log** filter in
the Actions tab picks which to see with a chip per callsign, without changing the header (which also
changes alerts, DXCC and WAZ). A deleted QSO is kept aside in the
logbook, in case it was a mistake, and it isn't deleted from LoTW, QRZ.com or Club Log.

**Uploads and downloads**, in the Actions tab, each with how many QSOs will go and a progress box
under the buttons. A box that went well closes by itself after a minute (not while the pointer is
on it); a red one stays until you close it. Each button shows only once its service is set up:

- **Upload to LoTW:** DX Agent runs **TQSL**, which signs the QSOs with your certificate and uploads
  them. TQSL must be installed, with your certificate and a Station Location for each callsign
  (Settings → Log → **Station Location**). TQSL keeps your passphrase; DX Agent never sees it.
- **Download from LoTW:** your new confirmations, each marked on its QSO. Under its message, **who
  confirmed** (call, band and mode, sorted by call and then band), and **Show them in the log**,
  which leaves in the Log view the QSOs that download confirmed. Needs your LoTW password
  (Settings → LoTW).
- **Upload to Club Log:** with your Club Log email and an **application password** (Club Log →
  Settings → App Passwords; not your Club Log password), in Settings → Log. A QSO Club Log rejects
  is marked **✗** with its reason. With **Live upload** ticked there (off by default), each QSO you
  save, typed in the panel or received from WSJT-X, N1MM or DXLog.net, goes by itself and shows in
  your Club Log Live Stream; with no connection it waits and tries again five minutes later. What
  was already pending and edited QSOs still go with the button.
- **Upload to QRZ** and **Download from QRZ:** with each callsign's QRZ.com **Logbook API key**
  (on QRZ.com → Logbook → its API key, in the form ABCD-0A0B-1C1D-2E2F), in Settings → Log;
  **Test** says whether QRZ takes it. QRZ's Logbook API needs an active subscription on that
  account. Upload sends the missing QSOs one at a time (QRZ's way: the first time, with a big log,
  it takes a while), and Download brings what changed in QRZ since the last time.

A QSO you edit after uploading it is marked to upload again.

**If you keep using another logger alongside** (Log4OM, say), turn off its automatic uploads to
LoTW, Club Log and QRZ.com, so each QSO is uploaded by one program only. Keep a copy of your log
elsewhere too: the cloud backups are a good way.

**The same log on two PCs** (from 1.0.0): two copies of DX Agent, say at the office and at home,
keep one log. Set it up in Settings → **Log** → **Another copy of DX Agent**, in one of two ways (or
both):

- **A shared folder** that both PCs see: OneDrive, Google Drive, Dropbox (the buttons pick its
  folder) or a network folder. Each copy writes its changes there and reads the other's every few
  minutes; **Sync now** asks for a round at once.
- **Straight over the network**, when both PCs see each other (the same network, Tailscale or a VPN):
  on the copy that stays on, turn on the API (Settings → Other) and **Local network**, and make a
  token with write permission in its API tab; on the other one, write **The other PC's address**
  and that **Token**, and **Test** says whether it reaches it.

New QSOs, edits and deletions go both ways. When both copies edited the same QSO, the last edit of
each field wins, so a confirmation that came in at home and a comment fixed at the office both stay.
The log tells you when a round brings changes, and the card shows how the last one went. Restoring a
backup doesn't undo what was already synced: to get rid of QSOs, delete them, since deletions travel
too. The details are in the technical documentation, "Two copies of DX Agent with the same log".

## 14. Updating to a new version

**DX Agent gets new versions ready by itself, and asks before installing them**: Settings has **Get
new versions ready**, on out of the box. Every hour it asks GitHub for the latest version and, if the
release brings the package for your system and it is signed with DX Agent's key, it downloads it,
checks the signature and tries it (about a minute: the pill says **"Downloading 0.4.36…"**). Then the pill next to the version number says **"0.4.34 ready"**
with an **Install** button: only that click (and a confirmation) restarts DX Agent with the new
version, so an update never cuts a QSO or a contest; the tab you have reloads itself on it (no
other one opens, from 0.4.34 on). The ✕ hides the pill until you reload the page.
With **Install without asking** on (off out of the box), it installs as soon as it is ready. Your
settings and your data are never touched, and if something goes wrong it goes back and keeps
running the old one. On Windows the keyer's settings and log (in `keyer/`) are kept too, in the
updates that 0.4.51 or a later version installs; earlier ones deleted them, the update to 0.4.51
included, and 0.4.52 puts them back from that update's backup if it is less than a week old. If
the keyer is open, the update closes it and opens it again when it is done (in the updates that
0.4.52 or a later version installs: before that, close the keyer before clicking **Install**, or the
update goes back to the old version). (0.4.30 to 0.4.32 installed without asking.) When it comes back, the
dashboard shows the new version's **What's new** once, in its language, and **About** opens it
again (from the update after 0.4.39 on). A backup of the previous version stays in `data/update`:
the latest one only, for a week.

The copy the installer put in place (section 2) updates itself the same way, and Settings → Apps
shows the new version. An update brings the desktop window only to the copy that has it.

Downloading it by hand is needed in these cases: if you turned that option off, if DX Agent runs from
a git clone or with your own Python (there it only announces), if your copy is older than 0.4.29,
which is the first one that knows how to install itself, or, **on Windows, if it is older than
0.4.32**: the self-update of 0.4.30 and 0.4.31 got stuck there, with a "find" window that opened again
each time you closed it, so they only announce the new versions. If that happened to you, end
`cmd.exe` in Task Manager (your old version is untouched) and install the new one by hand. **On
Mac and Linux, if your copy is older than 0.4.37**: up to 0.4.36, **Install** closed DX Agent
without installing the new version (it wrote the Windows script), so install 0.4.37 by hand once;
two files named `%LOG%` and `%TASKS%` it left in the program's folder can be deleted. **On every
system, to go to 0.4.40**: the key that signs the releases changed with it, and the copies before it
only trust the old one, so they announce 0.4.40 without installing it. Install 0.4.40 by hand once;
from there on it gets the new versions ready by itself again. In those cases:

1. Download the new package and unpack it wherever you like: in another folder or over the old
   one.
2. Open it as usual with **start-dx-agent.bat** (Linux: `./start-dx-agent.sh`; Mac:
   **start-dx-agent.command**). If the old version is running, it stops by itself and the new one
   takes its place.
3. The old version's folder can be deleted.

After that first time, with the option on, updates are by themselves again.

**Your settings and data** (`config.toml` and the `data` folder: the alert history, the saved
LoTW password, the log if you started from scratch, DX Agent's logbooks) aren't in the program's folder but in a
folder of your own that every version uses:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\DX Agent` |
| Mac | `~/Library/Application Support/DX Agent` |
| Linux | `~/.config/dx-agent` |

**Settings** shows the exact path. Up to 0.4.4 they were kept in the program's folder: the first
time you open a newer version, it copies your settings and data from there (or from the older
version beside it) and says so on the dashboard. The old version stays as it was.

**Two stations in different countries** (from 0.4.52): if one of your callsigns is operated from
another country, it needs its own settings, log and grid square. You don't install the program
twice: start the second station with `start-dx-agent.bat --profile w1ajt` (any name), and it gets
its own `config.toml` and `data` in `profiles\w1ajt` inside that folder. Give each station only its
own callsign's QSOs and its own LoTW account, and don't update with both open. The full manual
([DOCUMENTATION.md](docs/DOCUMENTATION.md), "Two stations in different countries") has the
details: shortcuts, ports, and macOS and Linux.

## 15. Common problems

| What happens | What to do |
|--------------|------------|
| Yellow bar "No ADIF file found" | Settings → **Browse…** for your log file, **Test** until it finds it, then **Save and apply** |
| The dashboard doesn't open | Open `http://localhost:8073` yourself. If it says the port is taken, another program (or another copy of DX Agent) is using it |
| "Lost connection to DX Agent" | DX Agent closed: open it again with start-dx-agent.bat (Mac: start-dx-agent.command; Linux: start-dx-agent.sh); the page reconnects by itself |
| A station I just worked keeps alerting | See section 7. Without your logger telling DX Agent, it updates when your logger writes its ADIF file |
| My logger or WSJT-X sends its QSOs and DX Agent doesn't get them | The destination must be the **UDP port for logged QSOs** (Settings → Other, `12065` by default), not the dashboard's 8073 nor the radio's port (section 7) |
| Slow to start with a very big log | The first time it reads the whole log (250,000 QSOs: about 15 seconds); then it keeps a cache in `data\cache` (in your DX Agent folder) and starts in a second, unless the log changed |
| Too many alerts | In Settings → Alerts keep only **ATNO** and **DXpedition**, or untick bands you don't operate |
| Very few cluster alerts | Normal: the cluster sends a few spots a minute, and the RBN usually reports the same station first. If a server stays connected but sends no spot for 10 minutes, DX Agent moves on to the next one by itself. To get more, connect to more than one server at once (section 5) |
| 0.4.44 stops at start-up with "unexpected keyword argument 'end_known'" | It shares the data folder with a newer version. Delete the `data\dxped-*.json` files in your DX Agent folder (they are a cache) or update: from 0.4.46 on, an older version no longer trips on a newer one's cache |
| No Windows pop-ups | Settings → **Show pop-ups**, and in Windows: Settings → System → Notifications (including "Windows PowerShell") |
| Mac: "start-dx-agent.command cannot be opened" | It isn't signed by Apple: System Settings → Privacy & Security → **Open Anyway** (section 2) |
| Tune doesn't move the radio | Check your program's remote control (section 6) and that it's running; the message at the top right says what failed |
| AetherSDR: the **TCI** pill is red or amber | In AetherSDR turn on Settings → **Autostart TCI with AetherSDR** (or **Enable** in its TCI applet) and check the port is 50001 |
| A settings change made things worse | `config.toml.bak`, in your DX Agent folder (section 14), has the previous settings: copy it over `config.toml` and open DX Agent again |
| "saved password could not be read" | The LoTW password was saved by another Windows user or PC: type it again in Settings |
| My logger says a band and mode is confirmed, DX Agent says not (amber **W**) | Most likely the only confirmation is an **eQSL**. DX Agent follows the ARRL's DXCC rules: only LoTW or a paper QSL count, eQSL doesn't (for WAZ, which accepts eQSL, it does count). Many loggers count eQSL as confirmed. For the ARRL, that band and mode still needs a LoTW or paper confirmation |

What DX Agent does is written to `data\dx-agent.log`, in your DX Agent folder (on Windows,
`%APPDATA%\DX Agent\data\dx-agent.log`). If you report a problem, that file helps a lot.

## 16. Help and contact

![The About window](images/about.en.png)

- **Report a problem or suggest an improvement:** in this repository's
  [Issues](https://github.com/lw5hr/dx-agent-download/issues). Say what you did, what you
  expected and what happened, and if you can, attach `data\dx-agent.log` (it doesn't contain
  your password).
- **Full technical documentation** (every setting in the configuration file, how it works
  inside): [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md), and in the zip.
- **Support DX Agent:** [Ko-fi](https://ko-fi.com/lw5hr) · [PayPal](https://paypal.me/diegodimunzio1) · from Argentina, [Cafecito](https://cafecito.app/lw5hr) (also in the dashboard's **About** window)
- **Made by** Diego – LW5HR, with **Javi – LU5FF** (QA Product Advocate), Franco – LU2PWY, Juan Pablo – LU9HVR, Gustavo – LU7HW, Daniel – LU1HLH.
- **License:** free software, [MIT](LICENSE): anyone can use, copy and share it.

73, Diego – LW5HR
