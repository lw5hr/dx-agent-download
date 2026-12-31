# DX Agent: the desktop window (beta, #259)

This window is not part of the plain DX Agent package. On Windows it is installed with
`dx-agent-<version>-win64-setup.exe`, leaving the **Desktop window (beta)** part ticked: the Start
menu's **DX Agent** opens the window, and **DX Agent web panel** opens the dashboard in the browser.
Without the installer, it travels in the release's **`-qt`** package, `dx-agent-<version>-win64-qt.zip`,
which is the same program plus the window and PySide6. A copy with the window always updates with the
`-qt` package, and one without it with the plain one; opening the installer again adds or removes the
window. The manual for the program and the web dashboard is [DOCUMENTATION.md](DOCUMENTATION.md).

The web dashboard is still the whole UI. Beside it there is a Qt desktop window that shows it with no
browser: it is one more client of the agent, like the phone, and reads `/api/v1`.

- **The `-qt` package already brings PySide6.** Running it from the code needs it installed:
  `python -m pip install pyside6` (about 78 MB to download). The rest of the program keeps working
  without it; nothing imports it but this window.
- **You do not need to switch the API on or make a token.** With PySide6 installed, DX Agent makes the
  window a token of its own at start (called `DX Agent window`) and keeps it encrypted in
  `data/desktop.secret`; the API for other programs stays off, and that token only works from this PC.
  If you installed PySide6 while DX Agent was open, restart it once.
- In the `-qt` package, double-click **`start-dx-agent-window.bat`** (`create-shortcut.bat` also
  makes it a shortcut with the icon, "DX Agent window"); from the code, run
  `python -m dxagent.qt`. It finds the port and the token in your DX Agent folder by itself, and if
  DX Agent isn't running it starts it first (#359): in the background and without the browser. While
  it waits for it, up to a minute, a notice in the middle of the screen shows the version, what DX Agent
  does and who works on it, with "Starting DX Agent…" and the seconds so far at the bottom (#412). If
  it doesn't answer, the window says so and where its log is (`data/dx-agent.log`). The agent keeps running after the window closes,
  as when `start-dx-agent.bat` starts it, and the dashboard's Stop stops it. If DX Agent is running
  but was started without the window (a plain package, or before PySide6 was installed), there is no
  token for it: the window asks whether to start it again from its own folder, and if you say yes it
  stops it as Stop does and starts it with the window.
  `--profile` and `--config` point it at another folder, `--url` and `--token` at an agent on
  another machine (that one does need the API on and a token from Settings → API), and `--theme` and
  `--lang` pick the theme and the language.

What it has: the alert list with its columns and the "what you need" sentence, the station card with
its band × mode grid (the per-mode rows of #243 included), the header with your log and the space
weather, and the status bar. Its panels dock, stack, float and close, and there are four layouts by
activity (DX Hunter, DXpedition, Map, Listening), picked from the **Layouts** menu. Each one opens
with its own panels:

- **DX Hunter**, the one the window opens with: Controls, Station, Grid, This call, the QSO form with
  History and CW, and the bandmap.
- **DXpedition**: the same, with Club Log, Propagation and Who hears it instead of This call.
- **Map**: the map in the middle, with Station and Grid.
- **Listening**: Controls, Windows, Propagation, Who hears it and the bandmap.

All of them have the Radio, On air and sources and the filters in their place, in the left column.
Each layout remembers how you left it: move, close or float a panel and you find it so when you come
back to that layout, and the one in use stays when the window closes. The menu ticks the layout in
use. A layout saved under the old name, Concurso, opens as DX Hunter.

At the top, the front has three parts: your callsign with the log's totals on the left, the clock,
the space weather and the buttons on the right, and the radio in the middle. The two sides stay put.
The **Radio** and, under it, **On air and sources** (the latest alert and the spot sources) are docks
like the others: they move, float (to another monitor, say) and close from their title bar, and come
back from **View** or with any layout. The list's filters are a dock too, **List filters**, in the left
column and in the same place as the Log's filters: they show with the List and hide with the other
views. On the Map they start closed, as the map has its own **Filters** button with the same groups;
opened from **View** with the map in sight, they stay open there. The List and the Map each keep
their own: closed in one view, they stay closed in it until **View** opens them again, after a
restart too.

The same goes for every other dock: each view (List, Log, Map, DXpeditions and the rest) remembers
which ones you opened and closed. Close the QSO form on the List and it stays open on the Log and the
Map. A view you haven't opened yet starts with the layout's docks. Each view also remembers the height
and width of its docks: shrink the top on the List and enlarge the form on the Log, and each comes back
as you left it. If the radio's controls need more room than you left them (say, a radio was
connected), they grow up to half the column. This is kept with each layout, and **Reset windows**
brings every view back to how the layout opens.

The window has the panel's **Transceiver** look (#331) and no other: every corner is square, the
themes are the panel's twelve plus *auto*, and colour is for the data (the band, the mode, the
alert). The typefaces are the panel's too: the readout one for the frequency and the call, the label
one for field names, keys and table heads, and a working monospace for the rest. The front holds the
station at the left, the radio in the middle and the clock with the space weather at the right, with
the panel's six shortcuts above them all; the strip goes under it.

At the right of the header, after the clock, are the panel's shortcuts: **About**, **Settings**,
**Language**, **Theme**, **Sound**, **Full screen** (F11 too) and **Stop**. Each click on the language
goes to the next one (EN, ES, PT, FR, IT); it is kept and the window opens again with it, and `--lang`
wins for that run. The agent's messages (a Tune that didn't go out, a control the radio didn't take)
show in that language, with the same translations the panel uses. Theme opens the list of themes with
the current one ticked. Sound turns the beep for important alerts on or off, with one beep when it
goes on. Stop asks first, as the panel does. Each shortcut has the panel's colour, on its icon and
on its border when the mouse is over it.

**About** opens the same window as the panel: the mark, the version and the author with his QRZ.com
link, what DX Agent does, the collaborators with their roles, the supporters, the ways to support it
(Ko-fi, PayPal, Cafecito with the crypto note and Wise), the help links to the site in the window's
language, the manual, the issues and the discussions, and the license. When this version's notes are
at hand, the **What's new in this version** button is there too. Close it with the cross at the top
right or Escape.

With more than one callsign of yours, the name in the header becomes a picker. The button shows the
callsign the alerts, DXCC and WAZ follow (or **All** when they follow all of them) and opens a list with
each one and an option for all together, the current one ticked. Picking another changes it in the agent
with no restart, in the panel too; the list and the station card follow it, and the QSO form logs under
it. If the agent refuses the change, the button stays as it was and the status bar says why. With a
single callsign there is nothing to pick and the name shows alone.

The time is in the middle of the header, drawn as a seven-segment display. A click on it (or Enter,
with the focus on the clock) switches it between the PC's local time and UTC. A small tag says which
one it shows, LOC or UTC, and the window remembers the choice between runs. It starts in local time,
and the status bar at the foot still shows UTC.

Below the front, set apart by a hairline, goes the strip. At the left is the last alert that reaches
you, with what it is and where, the call (a click goes to its row in the list), the **Tune** key
where there is a radio, an arrow with the count of the alerts that went through the strip and a cross
that mutes it for five minutes. The arrow opens the last 20 alerts under the strip, newest first and
each once: time, call, the three-letter code in its alert's colour, country, kHz and mode, with
**Tune** where there is a radio. Clicking a row goes to its row in the list, like the strip's call;
Escape or a click outside closes it, and Escape gives the focus back to the arrow. While it is open,
alerts that come in rebuild the list at most once a second. When muted, the strip says until which
UTC time and offers **Show now**: what comes in meanwhile goes to the list, **Show now** ends the
silence, and when it ends the strip shows the latest alert that came in. The strip gets priority 1
and 2 alerts, VHF openings, and those at the notices' level when it is higher, without the repeated
ones.

At the right go the feeds, as on the panel's strip: each with its square dot (green when online,
amber while connecting, red when down, grey when off), its name and its spot count with the thousands
apart. The state in words is in the tooltip. Click a feed to filter the list to it and click it again
to take it off, as in the panel; the picked one is underlined. VHF adds ☄ MS during a meteor shower
and ≋ TROPO when there is a tropospheric duct (≋ TROPO? when one may be forming). Last comes
**DXped**, with the active DXpeditions and, once the Expeditions view has been opened, how many are on
the air; a click opens that view. When the alert and the feeds don't fit on one line together, the
feeds go to a line of their own below, and on to the next one if they still don't fit: none is ever
hidden. The space weather is no
longer in the strip: it has its own box in the front, beside the clock, with SFI, SN, A and K in four
columns, A and K in the colour of their state and a `—` when the value is stale. At K 5 or more the
border turns red.

The arrow at the right end of the strip folds the feeds to a single oval with one dot per feed (and
a ring on the one picked). A click on the oval opens them again, and the window remembers how you
left it.

A click on the weather box, or Enter with the focus on it, opens its card: the values in words,
today's forecast, the G, R and S scales with what each one is and its level now, the SFI, K and A
thresholds the colours come from, and the last hours of each index as a line, with its last value and
its range. The first line turns green when everything is in the good range and no scale is on.
Everything comes from the agent's state; with no data yet the status bar says so instead of opening
an empty card.

After an update, the first time the window opens on the new version **What's new in DX Agent** shows
up, with the release notes in the window's language (the English ones when there are none in it), the
link to the full release and the key that closes it. It comes once per version, and **About → What's
new in this version** opens it again at any time. If the agent cannot bring them, the dialog says so
instead of staying empty.

On a profile that never answered, the strip shows the panel's anonymous ping question, with **Yes,
send it** and **No, thanks**. Nothing goes out until it is answered, and the answer is kept by the
agent, so the question does not come back here or in the panel.

A click on a row picks the station: the card, the map, the log and the QSO form go to it, with its
frequency and mode, and the radio is not moved. Tuning is the row's frequency, with a radio set up:
click it and the radio goes there, and the picked row's frequency is reached with Tab and pressed
with Enter. The station card has its **Tune** button as well.

The list's actions are the panel's. With the pointer on a row, the **anchor** shows at its right:
it pins the row to the top, and it stays through age and through Clear list until you work that
station on that band or unpin it. The anchor answers at once, and goes back as it was if the agent
refuses. A right click on a row offers **Remove from the list**, **Never alert on this call** (or
**Alert on this call again**) and **Add to the watchlist**. The star in the corner of the station
card does the same for the watchlist; a call that a pattern like `VP8*` already covers shows a filled
star that does nothing, since the pattern is changed in Settings. **Clear list** sits in the list's
bar, above the table and at the right of the views, with the station count beside it; it asks
first and leaves the pinned rows. For the keyboard, the **List** menu has the same
actions on the selected alert, and Clear list.

The list's headers sort, as the dashboard's do: a click sorts by that column, another reverses it and a
third goes back to newest first. The arrow marks the column picked (UTC shows ▼ while it is newest
first). A row with nothing in that column goes last both ways, rows that tie stay newest first and the
pinned ones stay on top. Newest goes by when the alert came in, not by its latest spot: a station spotted
again updates its row without moving it, as on the dashboard. The window remembers the order between runs. Sorted by kHz, each band opens with
a line of its own, in the band's colour and with its name, as the dashboard's does: the stations of a band
stay together and the end of one is seen without reading the column. There the pinned rows do not go up:
each one stays in its band, in its place by frequency.

The list also has the dashboard's last three columns: **VOACAP** (the chance of a QSO this hour on the
row's band, for the row's mode; a dash when VOACAP has no figure at that distance, the LP tag when the long
path is the better one, and "air" when receivers near you heard that zone), **Near you** (the path's mark,
the kilometres to the nearest receiver that heard it and its SNR) and **Heard by** (who spotted it and,
with ×N, how many skimmers at once). Each cell explains its figure in its tooltip, as the dashboard does,
and the row's own appears where a part has none or over the empty space of a cell: how long ago it was
heard, when the alert first fired and what the Marathon, a VHF opening or the activity adds. **What you
need** adds those lines to its text and the alert code says its name. The three sort. The data comes from
`/api/v1/reach`: the window asks for it for the newest alerts when a
station shows up that it has none for and every 20 seconds, and only when a column shows it (or the list is
sorted by one). A right click on any header opens the **Columns** menu, a tick box per column (the call always
shows, **Show all** brings them back), and it is remembered between runs. All ten columns fit at once: the
alert's and the country's are folded into two others, as in the panel. What you need's code goes in the
**What you need** cell, in a box of its own, and the country goes under the call, in the same cell.

The filters are keys. A band, a mode group and a continent each get their own key, with the count of
stations it would show and a 2 px bar on its bottom edge, in its colour and as long as its share of the
group's activity (a single station already shows). The modes are the groups you follow (CW, phone,
digital) and, with digital modes on in Settings, FT8, FT4 and RTTY on their own; the bands are the ones
you alert on. The key that is on carries the border of its colour over the accent's wash. In the left column the
keys break into lines by the width you give the dock. **You need**
is a row of codes alone, as in the panel: `ATN` on the accent, `DXF` on the green, and the rest with the
border of the colour they belong to, filled, dashed or dotted as the case may be; the whole name is in
the tooltip, and when one is picked the others read faint. Every type followed in
Settings is there: DXPED NEED, CFM and HAVE, new band, mode and slot, WATCHLIST, new grid, prefix and
call, **YOU'RE HEARD**, MARATHON, ACTIVITY, 50-144 MHz and WINDOWS.

**More filters**, next to the search, opens a menu over the list with the alert types that have no
code, the **continents** (any of those picked),
**Hide confirmed** (drops the stations whose
country you already have confirmed on that band and mode; a new grid square or prefix, or a Marathon
country or zone you still need, stays) and **Only LoTW** (those that uploaded in the last 12 months, and
every DXpedition). Your own call and the VHF openings always get through these three. **Clear filters**
clears them, and what Settings hides or turns off (continent, hide confirmed, LoTW, the types in the
gear, bands and modes) is hidden or turned off here too. The **More
filters** key says how many of its own are on and lights its LED while any is, so one picked there is
not forgotten with the menu closed. The menu closes with another click on the key, a click outside it
or Esc, and the window always opens with it closed. Three more
filters are the agent's: **Near you only** (the stations someone heard nearby, spot rows included),
**Activity** (a menu with any activation or one program: POTA, SOTA, IOTA, WWFF..., which adds those
activations' other spots) and **Only this call**, set with the button in the station card or from the
row's menu and taken off with the cross of its chip. These carry no count, Settings can hide the first
two and **Clear filters** clears them. The window names all of its filters to the agent on every ask, so
the chips you left in the dashboard's browser tab do not leak into this list. The filters are remembered
between runs: the types, bands, modes, continents, Hide confirmed, Only LoTW, Near you only and the
activity. The search and Only this call are not, because they are what you are looking at right now, and a
list that opens filtered by yesterday's search looks like one that lost its alerts. A filter whose control
Settings hides does not come back on.

The filters fold too, as on the panel. The arrow at the left, next to the word **Filters**, hides the
chips and leaves one line that says what is picked, for example "Filters 40m, 20m; CW; EU", tinted in
the accent while any filter is on. The search, the call chip and the **Clear filters** key stay in
sight. The window remembers whether you left them folded.

The **List** menu has **Sound: yes/no**, off at first and remembered between runs. With it on, an alert
that comes in and that the list shows beeps, as on the dashboard: three beeps for an ATNO and two for the
other important ones (priority 2); priority 3 and below never beep, nor does an alert DX Agent announced
before it was started again. Several arriving together make one beep, the strongest one's, and what was
already in the list when the window opened, or when the search changes it, is silent.

When a newer version is out, the notice shows in the status bar at the foot of the window, not in the
header. It is the panel's own notice without a coloured background: **New version** with a link to its
page, **Downloading…** while the agent downloads and checks it, and **ready** with an **Install**
button. Install asks first, since DX Agent restarts, and only works from the PC where the agent runs.
The cross hides a version that is not ready yet until a newer one comes out, and on a ready one it
means "later" until you open the window again. After installing, the window keeps running its old code
until you close it and open it again.

The **File** menu has two different ways out. **Close the window** (Ctrl+Q) closes only the window: DX
Agent keeps running behind it, with the radio, the spots and the dashboard in your browser. **Quit DX
Agent** asks first, as **Stop** does on the dashboard, stops the program and closes the window; it only
works from the PC where the agent runs, and from another one the window stays open and the status bar
says why. Next to the version, the **beta** mark says this window does not have everything the
dashboard has yet; a click on it (or **Open the dashboard in my browser**, in File) opens the dashboard.

Colours and texts are not copied: they are read from
`static/app.css` and `static/i18n/`, so the panel's thirteen themes and five languages hold here too.
The theme picked in **View → Theme** is remembered the next time; `--theme` on the command line wins
for that run.

The station is not one panel: the **Station** (its call, its country and what you have), the **Grid**
of bands and modes and **This call** (what that call already has) are three panels, each one to move
where it suits. When your log has QSOs with that call carrying another country's DXCC, This call says
so at the bottom, as the panel does. This call draws what that call already has in the columns of
every band of its country and marks **NEW** on the cells where a QSO would be a band and mode new for
the country, as the panel's table does. A call you never worked still gets the three rows (CW, Phone
and DIGI) with their NEWs, and the legend under it explains them. In a narrow dock, where the three
letters don't fit, the cell keeps the N instead of NEW. Each cell's tooltip says whether that band
and mode is confirmed, worked or new for the country, or that you haven't worked it with this call
yet. The grid is painted to the width it is given, so a narrow dock still shows every band
instead of cutting the last ones, and a cell's tooltip says which QSOs made it. The slots the station
was spotted on in the last fifteen minutes get a ring: it takes the colour of VOACAP's chance on that
band and mode (green from 50 %, yellow from 10 %), and with no figure it is dotted, so it never reads
as a level. The newest spot's ring beats. Clicking a ringed cell tunes the radio to that band and
mode's newest spot, as on the panel, and the tooltip says which spot it was and that a click tunes
it. With two or more slices open in AetherSDR (or two radios set up), the click opens a menu of the
slice keys to pick which one to tune. With a radio set up, the Station has its **Tune** button.

The card has the call in the readout face, with the watchlist's star beside it; under it the country,
the DXCC line with the continent, the CQ and ITU zones, and the square badges of the Most Wanted rank
and of the status (**ATNO**, worked and confirmed, or worked and not confirmed), each edged in its
colour. Between the badges and the rule are the **beam headings** from your QTH: the short path in the
accent and the long one in its own colour, each with its compass, degrees and distance. They come from
the alert's locator, if it has one; else from the square the station said on the air; else from the
country's centre, and the card says so. With VOACAP's forecast in view, the way it says is better
this hour on the band and mode picked is tinted in its colour and the other one goes faint; a line
under both says which one it is and its chance, and when the long path runs along the greyline it
says so even if VOACAP picks neither. Under 10 % neither is marked. With no grid in Settings there
are no headings to show. It closes with a rule and its buttons: **Tune** across the card, as the panel's main key, with
**Spot it** beside it, and **Show only this call** under it, with the **QRZ.com**, **HamQTH** and
**DXWatch** links for that call at its right, which open in the desktop's browser.

With two or more slices open in AetherSDR, **Tune** becomes one key per slice, as on the panel: the
line above says what is being tuned and to which slice, and each key carries the slice's letter and
where it is now. The key the list's frequencies tune stands out, TX marks the one that transmits,
and the split's transmitting slice stays disabled with its tooltip: it moves with the split. With
two radios there is one key per radio, or one per slice for the radio on TCI. With a single slice
the Tune key stays as it always was.

The web panel's DXpedition box is a panel of its own here, **Club Log**, in a tab beside the Grid, as
Propagation and Who hears it. The DXpedition design shows it, or **View → Club Log**, and it moves,
floats and closes by itself. With no station picked it says so, and the same when the station is
neither a DXpedition nor streaming its log live to Club Log. When it is, it carries its dates (or how
many days until it starts), the QSL route, the sources that announced it and the announcement's note. Under them it says whether you are in their
Club Log log, with the band × mode grid: **✓** where you already are and **•** where they have been on
and you haven't, and how many of each. It warns about QSOs in your log that aren't in theirs (a busted
call, a QSO they didn't log or haven't uploaded yet) and about those in theirs that aren't in yours.
While they upload their log live, a line says when it last moved, with the link to the livestream.
It asks Club Log only while the panel is in sight, and the answer is kept for ten minutes;
**Refresh** asks again, right after you work them for instance. With no log on Club Log, it gives Club Log's log search and the station's own website.
At the bottom are the links to their log and OQRS on Club Log, with the date of the last upload.

**Spot it** opens a line in the card itself, with the frequency already in it (the alert's, or the
radio's when the alert has none), a comment of up to thirty characters and the key that posts it; it
asks first, because every station on the cluster sees the spot. With no cluster connected the key stays
off and its tooltip says where to set it up.

Two more panels complete the card, in tabs beside the Grid: **Propagation** and **Who hears it**.
Propagation is VOACAP's grid for the next 24 UTC hours: a row per band (the ones you use, from Settings), a
cell per hour and, in each, the chance of a QSO both ways for the mode you choose (CW, SSB, FT8, FT4, RTTY;
the mode of the picked row at first). The current hour has an outline, the band of the path is in bold,
striped cells mean that hour is better by the long path, and an empty frame is a band VOACAP has no figure
for at that distance. A cell's tooltip carries the chance, the SNR needed and had, the MUF, the bearing
and where that row's sunspot number came from. Under it, what it was worked out with (your power, antenna
and noise, and the SSN) and which ionosondes corrected it. Below that is **VOACAP against the air**: how
often it was right over the last 30 days, as a whole and by band and UTC hour, with the tables folded and
a click away; the fold is kept for the next run. It is one summary for every station: it is asked with
the panel in sight and VOACAP on, and kept for five minutes. With VOACAP off in Settings → Propagation
the panel says so and asks for nothing, as the browser panel hides its tab. The 24 hours are asked once
per station and hour: picking the same one again within ten minutes does not ask again. They are asked
while the card or this panel is in sight: the card needs them too to mark, in the beam headings, the way
VOACAP says is better. **Who hears it** says, on the band of the path, whether the station was heard near
you (RBN, cluster, WSJT-X), on which other bands it was, and lists the receivers from the nearest to the
furthest. **Check PSKReporter** asks for the FT8 and FT4 receivers (the agent allows one query every five
minutes); with PSKReporter live the button is not needed: the panel says since when the station is
followed and how many receivers so far.

**Settings** are edited in the window (File → Settings, or Ctrl+,), with the nine tabs of the
panel's page: Station, Log, LoTW, Alerts, Propagation, Marathon, Spot sources, Radio and Other.
Each one has what the browser has: the station and your other callsigns with their log; the log,
where it comes from, the backups and their folder, TQSL with its locations, Club Log, the QRZ
logbook keys, the callbooks and Super Check Partial; what it alerts on —the types, the activities,
the bands, the modes and each mode on its own—, the watchlist and the ignore list, the wait, what
stays in the list, "near you" and the pop-ups, plus Telegram; the propagation with the antenna and
its gain band by band, VHF with APRS and the windows; the Marathon; the cluster, the RBN and
PSKReporter; both radios, the CW with the WinKey and its messages and keys, and the external keyer;
and the DXpeditions, the interface, the telemetry and the API.

The Log tab also has **Another copy of DX Agent**, as in the panel: the shared folder with its
minutes and **Sync now**, the other PC's address with its token and **Test**, and below, how the last
round of each way went and the address the other PC can call this one at. How to set it up and what
to keep in mind is in the program's manual, in "Two copies of DX Agent with the same log".

The page's actions come with it: **Test** the ADIF paths, the LoTW login, a Telegram message, a QRZ
key and the WinKey's port; **Update now** Super Check Partial; **Import** an ADIF file; **Back up
now**; and create or revoke the API's tokens, whose text is shown once, in a field with **Copy**, and is already in the clipboard.
**Browse…** opens Windows' own file dialog, the one of the PC where the agent runs.

They are written to `config.toml` with the agent's own validation and the same body the page sends,
and what the window doesn't show of a section stays as the file has it. Those `/api/v1` routes answer
only from the PC where the agent runs.

The **QSO form** is in the **QSO** dock, at the bottom. Picking an alert fills the call, the frequency and the mode,
and the RSTs follow the mode; the UTC date and time follow the clock until you type them. It logs
into the agent's own logbook, the one chosen in Settings → Log. The answer says what it added (a new
band, a new mode, an ATNO). A QSO half typed survives a theme change. When you type a call by
hand, the card, the Grid, This call, the map and the log follow that station without overwriting
the frequency or mode you typed, including when you save with Enter or Save. With two or more
slices open in AetherSDR, the slice keys of the picked station show under the fields, without the
line: you tune its spot onto the slice you pick. With a single slice they don't show.

Above the form there is a line with the station, the date and the UTC time the QSO will be saved
with: the form's when it has them, the clock's when not. It is written only when what it says
changes, once a minute with the clock.

Beside the form are two more docks, **History** and **CW**, where the panel's console has its
columns. Each one moves, floats and closes by itself, and opens again from **View**; the designs show
and hide them with the form. In the history, at the top are your QSOs with the station in the form: the call, how many there were and how many
confirmed, and the bands you worked it on, filled when the band is confirmed. **See in the Log** opens
the Log view with that call in the search and no filters. Under it goes each QSO with its date, band,
mode, reports and where it is confirmed (LoTW, paper QSL, eQSL: confirmed, sent only or nothing),
with the pencil to edit it. When there are more than the chosen count, "and n more · see them in the
Log" goes to the Log, like the header. With no station in the form, the history says to type or pick
a call; a call you never worked says so with its callsign. At the bottom are the latest QSOs of the
log: three by default, 1 to 8 with the selector, and the count is kept. With several callsigns, they
are those of the log the form logs into.

As you type the call, **Super Check Partial** shows under the fields the calls that match, your
frequency's first, each with its frequency and what working it would add. The rest of the only call on
your frequency that starts with what you typed is painted faint in the box and Tab takes it; Alt+1 to
Alt+9 pick the others. A whole call typed by hand that shows up nowhere says "did you mean" with the
ones a character off, or that it wasn't seen; your own calls are named and never offered. Picking one
fills the call and starts the QSO.

With the WinKey on, the form takes the keys of the panel's console: PgUp and PgDn in any of the
boxes change the speed, which shows in the CW column beside the form and goes out once you stop, and
F1 to F10 send its messages. Esc stops the WinKey, and a frequency typed in the call box with Enter
tunes the radio. **ESM** is turned on from that same column, which also says what Enter will do in the
box the cursor is in. With ESM, Enter with no call sends CQ (F1); with a call it sends the report (F2) and
leaves you in RST received with the report selected, and there Enter logs the QSO and then sends TU
(F3); with RST received emptied it sends "?" to ask again. ESMON and ESMOF typed in the call box turn
it on and off.

The **Ventanas** tab sits beside the station: the countries you miss, with their place in Club Log's
Most Wanted, their 24 hours as a row of bars with the hour now marked, and how many hours each one
was heard. **Needed** and **All** (the countries heard, worked or not, as in the panel) pick which
list it shows, and they sort by name, by that place or by this hour. The list carries every country
the agent has counted, not just the first ones. A click on one opens its detail, as in the panel: its
bands by the 24 hours in a grid (the darker the cell, the more often it was heard near you), and under
it the band with its mode, the times and its best hour, with **Back to the list**. The window asks the agent when you open the tab, and
then once a minute while it is on screen: on the agent's side the count takes a second.

The radio is a dock of its own, **Radio**, which opens in the middle of the front, laid out as AetherSDR's VFO flag. Its header has the VFO's
letter in its slice colour, the mode and the band, and
on the right **SPLIT** and **TX**: SPLIT is dim when off and says how far you transmit when on, and a
click turns it on or off; TX turns red while the radio transmits. Below it, the frequency, large, as
the radio's own display shows it. The mouse wheel on a digit moves it by that digit (up adds), and the
frequency goes out once the wheel rests, as in the panel's box. A double-click, or Enter with the
focus on it, opens a field to type it in MHz (14.025), kHz (14025) or Hz (14025000). On the keyboard,
left and right pick the digit, and up and down move it. In split, a smaller line shows where you
transmit, and the wheel moves it too. When the radio reports its S-meter, it goes underneath, with its
scale up to S9 and +20, +40 and +60. The window follows the agent's `radio` events
(`/api/v1/events`), so all of this moves with the dial instead of waiting for the next poll; if the
connection drops, it connects again by itself.

With AetherSDR, each of the other slices has a line of its own below the VFO: its letter in the
slice's colour, the frequency (the mouse wheel on a digit moves it by that digit, and a double-click
types it), the band and the mode. Everything on that line goes to `/api/v1/rig/slice` and moves that
slice alone, without touching the split or the slice the form follows; its wheel follows the main
VFO's rule: shown at once, sent once the wheel rests for 150 ms, one request at a time per slice,
and the last one wins. The slice that transmits in the split has its line with TX and doesn't change
band: picking another one puts the agent's reason in the status bar and the line back to what the
radio says. With two radios, the slices are the TCI radio's.

On top of the **Controls** dock, on the left, are the radio's band keys: twenty of them, the one the
radio is on edged in the accent, and a click moves the radio. With flrig and its TX guard on "block", the
radio is shown but not moved from here, as in the panel; with no radio set up or one that isn't
answering, the dock says so once instead of going blank. Picking an alert puts the radio on the spot, as in
the panel.

The **WinKey** lives in the **CW** dock, beside the form, where the panel has it. Its head carries **−** and **+** with the speed, the **ESM** button and, beside it, what Enter
will do in the form; then its messages and **Stop**, with the panel's square and **ESC** tag (when the dock gets narrow,
those two hide and the word stays whole). The message going out shows below: what the
WinKey already keyed in the accent colour and the rest faint, until it ends (or as long as it lasts at
that speed, when the WinKey doesn't echo each character). The window follows the agent's `cw` events,
so a speed or an ESM changed from another dashboard shows here at once.

When Settings has **the external keyer** (LU5FF's CW / Voice Keyer) sending the CW, the **CW** dock
shows its box instead of the WinKey's: **Open the keyer** starts it when it isn't running or brings
its window to the front, and **Alt+K** does the same. The status bar says whether it opened, came to
the front or why it couldn't. Each station you pick in the list, the map or the bandmap goes to the
keyer's QSO form, as from the dashboard: CW and SSB ones only, once per station, mode and frequency,
and only while the keyer is open.

Below the band keys, in the same dock, come the controls, laid out like AetherSDR's RX Controls. On top, the mode,
the wheel's step (**STEP**) and the antenna. Then the receive filter, drawn as the radio draws it in
the slice colour, with the widths used in that mode; dragging an edge of the drawing, or the wheel on
it, widens or narrows it. Then
the volume and the balance (with a centre mark and double-click to centre it), with **Mute**, the AGC and its threshold, the squelch, RIT and XIT with
their offset, and NB, NR, ANF and the VFO lock. The controls are always there: whatever the radio
can't move by CAT is greyed out, and its tooltip says so. With TCI (a Flex through AetherSDR, Thetis
or ExpertSDR) everything but the antenna moves, and what you change in the program shows up at once.
With Hamlib, what the radio lists in its `dump_caps` moves: an IC-9100 moves the filter, volume,
squelch, AGC, NB, NR, ANF, lock and antenna, but not RIT, XIT, mute or balance. After a filter change
through Hamlib the agent reads the width back: when the radio took another step, that one is shown,
and when it stayed as it was, it says `the radio reads … Hz` (a TS-590 on Hamlib 4.5.4 accepts the
width and doesn't set it; 4.7 does). Each CAT read takes a
while (50 to 650 ms on an IC-9100), so the agent reads those controls every 10 seconds, and only
while the dock is open. A control goes out like the frequency: shown at once and sent once it rests,
one at a time, and the last one wins. While the radio transmits, the agent touches nothing. STEP is
what the wheel moves off the frequency's digits, and so do Page Up and Page Down.

The **bandmap** is a panel of its own, and there is one per radio when two are set up. It shows that
radio's band with the stations sorted by frequency, the VFO in view and the last 30 minutes behind
them. The now edge carries the labels, with the digital modes folded into one label per mode and
stretch ("FT8 · 37"), the colour of the list's alert and grey for a spot that made none, each with its
line to the frequency. Toward the far edge, the trail: a dot for every station spotted, a diagonal
when it moves and a streak at the frequency where a pile-up builds. The receive filter's width is
drawn over the VFO, and when a spot's comment says "UP 5" or "UP 5-10" a bracket marks where the DX
listens. The panel's shape decides the drawing: on a side the frequency runs down and the trail goes
to the side; at the bottom the frequency runs across and the trail rises. It can be floated to another
monitor, and the window remembers where it was left. The wheel zooms, a drag moves along the band, a
click tunes that panel's radio (with two or more slices in its AetherSDR, it opens a menu with a key
per slice to pick which one) and a right click opens the station's card. With the keyboard, the
arrows walk the stations the way the band is drawn, Enter tunes the picked one and Shift goes only
through the ones that made an alert. **List only** leaves the stations the list shows, and **◎** goes
back to the VFO. The agent is asked every two seconds, and only while the panel is in view, never per
spot. With two radios, a click on the panel's header, where its radio's name and frequency are, makes
that radio the active one: the one the QSO form follows and the list's frequencies tune. With a
radio on TCI through AetherSDR, the bandmap's context menu has **Show the spectrum behind the
bandmap (beta)** to draw the panadapter behind the calls and the VFO, on a fixed scale over the
noise floor and with AetherSDR's heat-map ramp (blue at the floor, green and yellow in the middle,
red on the strong signals).
It asks once a second only while the panel is in view, and if the radio sends no rows or uses
another mode, a line under the header says why. The same option turns the trail into a waterfall:
what was heard on each frequency over the last half hour, on the same time scale as the spots' dots,
so each dot lands on the signal it came from. The noise floor isn't painted, and each column keeps
the strongest of its stretch, so a single FT8 period is enough to leave a mark. The history starts
when the option is turned on, is kept in the window while it is open, and is cleared when it is
turned off.

The **List** filters as the panel does: the chips on top are the alert types (ATNO, DXpedition you
need, new band, new mode, band+slot, watchlist, its hour), then the bands and the mode groups, and the
search. What is picked travels to the agent in the same request the panel makes; with nothing picked
everything shows, and **Clear filters** unsets them all. The search takes a call, a country or a grid
square, as the panel's, and waits for a pause before asking.

The middle has five views, as the panel's segment: **List**, **Log**, **Expeditions**, **References**
(which shows with an Activity picked in the filters) and **Map**. Each tab carries its icon and
colour, and the picked one is underlined in that colour, as on the panel. The
log is one painted table, as Expeditions' timeline: a row per QSO with its UTC (the year only when it
isn't this one), call, band, kHz, mode, RST, country, name, grid, confirmation and comment. On a very narrow window the
comment, the RST, the name, the grid and the country are hidden, in that order. The **CFM** column
says at a glance how each QSO stands in LoTW, Club Log and paper QSL, in the panel's colours, and the
legend above the table explains each one; the row's tooltip tells the whole QSO. A column's name
orders by it, the same name again turns it around, and the column in use says which way; the header
stays over the scroll and measures the table, so it never drifts. On top, the count at the left and
the tools at the right break into lines when the window is narrow, and the search has no fixed width:
it waits for a pause before asking. A page brings 25 QSOs (50, 100 or 200 can be picked, as in the
panel) and **More** adds the next one below. While a page comes the previous one stays in sight, and
when there are no QSOs, the search finds none, the filters let none through or the agent doesn't
answer, the view says so instead of going blank. A click on a QSO leaves its station in the card, in
the form and marked in the table itself; with the keyboard, up and down go through the rows and Enter
picks. When using DX Agent's own logbook (not an ADIF file), each row shows the tick, the pencil to
load the QSO into the bottom form (**Save changes**, **Delete**, **Cancel**) and the cross to delete
it with confirmation, and the table refreshes itself after saving or deleting. It also refreshes by
itself when a QSO arrives from another program over UDP or from another copy, with no need to sort
the columns. With the logbook, the
upload and download buttons sit above the table (**Upload to LoTW**, **Download from LoTW**, **Upload
to Club Log**, **Upload to QRZ** and **Download from QRZ**), as in the panel: each shows only when
its service is set up (TQSL and the station location, Club Log's email and password, or the
callsign's QRZ.com key), and when it isn't ready it stays off with the reason in its tooltip. The
upload buttons say how many QSOs are left to send; with none they say so in a box and don't call the
agent, and with QSOs they ask first with each callsign's count (with the TQSL location for LoTW).
While a job runs, its button stays off and a box below shows what it is doing, which step it is on,
a bar and the elapsed time, updated once a second. When it ends, the box turns green if it went well
or red if it failed, with the time and the error; one that went well goes away by itself after a
minute unless the pointer is on it, and one that failed stays until you close it with the ✕. A LoTW
download lists the callsigns that confirmed, with band and mode, how many were left out and a **Show
them in the log** button that sets the last download's filter. When a job ends the table is asked for
again; if it ended while you were on another view, the status bar says so and the log refreshes when
you come back. If the agent refuses to start the job, the reason stays in a red box. **Move to**
shows only with more than one callsign and when it is turned on in Settings → Log → **The Log
view** → Move to another callsign (`[logbook] move`, off by default, as in the panel): with QSOs
ticked, a button per callsign moves them to its logbook. **Duplicates**
shows only when it is turned on in Settings → Log → **Duplicates** (it is off by default, as in
the panel) and opens the panel's section in a window of its own: the QSOs
the log holds more than once, grouped by call, minute and band, with how many are left over in each
group, each row and a cross to delete the one you pick (kept aside in the logbook). **Fix all** asks
first and keeps one of each group, the most complete or the one already uploaded, as in the panel.
**Paper QSL** opens the cards' section: type the call on the card (or the one picked in the list
comes typed) and your QSOs with it show up; tick the ones it confirms, pick bureau or direct and the
day, and **Mark received** or **Mark sent** marks them. A QSO that already has its card that way
shows **Save changes**, and **Take back** removes it. After marking, the call is cleared for the next
card, and the log table shows the card in its column. **Export ADIF** saves the QSOs the view shows,
with its search and filters and every field, oldest first, into the file you pick; with none it says
so without opening the file window. The agent builds the file and the window saves it where you say;
when it ends, the status bar says how many QSOs went and where the file is.

**Import QSOs…** sits next to **Export ADIF** and does what the panel's button does: it opens the
file window and adds the ADIF's QSOs (or a backup's .zip) to the logbook of the callsign the Log
shows; with **All** and more than one callsign, it first opens a menu to pick which one. When the
file has QSOs without STATION_CALLSIGN and you have more than one callsign, it asks which logbook
each operator's QSOs go to before importing. While it runs, the jobs' box below shows the file, the
callsign and how many QSOs so far; when it ends it says how many went in, how many were already
there, the operators sent to another logbook, those left out and those of other callsigns, or the
error, and the table asks for the new QSOs by itself. It is the same path as **Import ADIF…** in
Settings → Your logbook: that button stays there and shows the same progress and result.

**Fill from the callbook** sits after **Import QSOs…** and does what the panel's button does: it
takes the QSOs the search and filters show that lack a name, QTH or grid and fills only the empty
fields —name, QTH, grid, and state and county on the way— with what the configured callbook
accounts answer (first what your other QSOs with the same callsign already say, with no lookup), one lookup per callsign and with a
pause between lookups. Before starting it counts how many QSOs and callsigns there are and says
which accounts it will ask; with none it offers to open Settings → Log, and with nothing to fill it
says so right there. While it runs, the jobs' box shows how many QSOs were filled and which step it
is on, with the **Stop** button; when it ends it says how many were completed and how many callsigns
no callbook knows, and which callbook was left out and why (a refused login or a quota leaves one
out and the others go on), or the error if none was left, and the table asks for
the QSOs again by itself. What was already written is not overwritten. If the job was started from
the panel, or ended while another view was in sight or the window was closed, opening the Log
follows its progress or shows the result once, and the table brings the new data.

If this copy syncs with another one, a **Sync copies** button sits above the table, next to the rest:
it sends yours and brings in the other's, and it stays busy while it runs. Its tooltip says when the
last round was and, when there was one, the error. Every round with something to tell shows up in the
status bar, at the bottom of the window, as "Other copy: …"; if the Log view is in sight and changes
came in, the table reloads on its own. The copy that only answers has no button: when changes arrive,
that same bar says so. The program's manual tells it in "Two copies of DX Agent with the same log".

The **log's filters** live in a panel in the left column, under **Controls** and grouped by type
as the panel's Log tab: **Band**, **Mode**, **LoTW**, **Club Log**, **paper QSL**, the new country,
and the country or prefix and the dates. Each chip says how many QSOs it would list, the other
filters as they are, and a click picks one; another click on it takes it off. **Clear filters**
unsets them all. They show with the Log view and go with the others: over the list, the map or the
expeditions there is nothing for them to filter. If the filters dock is closed, it stays closed until
it is reopened from **View**, even after restarting the window.

On the **Map**, the **Admin-1** checkbox in the **Layers** menu shows province, state and regional boundaries
from 6× zoom. The first time it is turned on, the agent downloads 21 MB; the layer stays in memory
for the session, and the window remembers whether it was on.

The **Time zones** checkbox, in the same menu, draws the zones' lines and, where there is room, each
one's local time with its offset under it, as the panel does: grey where it is night, and without
daylight saving. On land the zones are OpenStreetMap's (ODbL) and at sea Natural Earth's. The layer
comes with the program, so nothing is downloaded; the times update every minute, and the window
remembers whether it was on. Under it, **In colour** tints each zone with its clock's colour, as the
panel does (the same colour is the same clock, stronger on land and softer at sea); it can be
turned off, and the window remembers the choice.

The window remembers how you left it: closing it keeps the size, where each dock is (moved,
floated, closed or tabbed) and the design in use, and opening it brings them back. **View → Reset
windows** puts the layout in use back the way it opens: the Radio between the front's two sides and On air and
sources under them, Station and Windows on the right, the QSO form below with the bandmap beside it,
and Controls with the filters under it on the left (the list's with the List and the Map, the Log's
with the Log; Controls keeps the height of what it shows, half the column at most), and the window
at the factory size. The other layouts stay as you left them, and the rest of the settings are not
touched. It also brings back the docks floating on another screen.

Each dock is grabbed by its title bar: the six dots on its left and the open hand mark where. While
the dock floats, the two-windows button turns into **Back to its place** and puts it back where it
was; a double click on the title does the same. The right column's docks can be narrowed down to
260 px.

Each dock floats on its own: they can be stacked in tabs inside the window, but a whole tab group is
not dragged out. To take one out of its group, pull its tab out of the bar, or drag its title bar.
To dock it again, drop it on another dock: with the pointer on that dock's title bar or its tabs it
goes in as a tab, and with the pointer on its body it goes above, below or beside it, by the nearest
edge. A floating dock dropped with its title bar off the screen, or left on a monitor
you unplugged, comes back to a screen with its title bar in sight, so you can always grab it.

A dock you drop into the window keeps the size you gave it while it floated. In a side column it keeps
its width, and its height too when other docks share the column; at the bottom it keeps its height,
and its width too when it shares the row. Alone in its column it takes the whole height, since no
other dock is there to take the rest. When you float or close a dock, the others keep their size and
the room it leaves goes to the middle.

If the docks are arranged in a way that doesn't fit the screen (the bandmap and the QSO form stacked
in a narrow column, for instance), the status bar says so with the pixels missing, and **View → Reset
windows** puts them back. The bandmap scrolls on its own when it is short of height.

**Expeditions**, between the log and the map, are the agent's DXpeditions in one table, as the panel's
timeline: a row per expedition, the ones on the air and the ones starting within the next month
together, over the days from a week ago to a month ahead, today marked and the days always in sight
as you scroll. The bar carries the country's name and the colour of what you have of it: ATNO,
unconfirmed, few of your bands, most or all (counted against the bands you alert on, "5 of 12
bands"). A date nobody announced fades out. The ones spotted in the last minutes come first, their
frequency and mode in a column of their own; a click on one sends its call to the station and the
form, and the frequency of one on the air tunes the radio there. On top you pick the order (on the
air, standing, Most Wanted or start) and **Only the ones you need**, as in the panel. While the view
is open it asks the agent every minute, since which ones are on the air changes by the minute; when
it cannot ask, it says so instead of showing an empty table.

**Marathon** appears in the bar while you follow the CQ DX Marathon (turned on in the web panel's
Settings), with your points beside its name, as the panel's tab. On top it says which one it is (the
year's or the Sprint), its dates, whether it is on and which modes count, and under that the
countries, the zones and the points. Then come the 40 CQ zones, the worked ones in green, and the
countries: the worked ones, latest first and with the QSO that counted, or the missing ones, with
their continent. The search finds a country by the start of its prefix or by any part of its name.
The pointer over a zone or a country shows the QSO that counted, and a click on a worked country sends
that station to the card and the form. The list is asked for when the view is opened, and again only
when the agent says the points, the period or the modes changed; the points in the bar come from the
state the window already asks for. If you turn the Marathon off with the view open, the view says
so, and the tab goes once you move to another view. The filters come first, in two rows: **Mode** (All modes, CW, Phone,
Digital and Classic) and **Band** (all eleven, 160 to 6 m; those with no QSOs are dimmed but can still
be picked), each with its total. Picking one asks the agent for that view and the window remembers it
across runs. Under them, in large type, your place on the public leaderboard with the day you uploaded
your entry and, when it differs from your log's points, the claimed score;
with a filter other than your entry's mode, the place your log's points in that category would get
(marked with ≈) and your entry's place under it. Then the view's countries, zones and points, and the
whole view scrolls together. **Export ADIF for the entry**, under the points, saves the period's QSOs
as an ADIF file to upload at entry.dxmarathon.com; the name it offers says whether it is the year's or
the Sprint and the year. Beside it, when your log already adds up to more than you claimed, a hint to
upload it again.

**References** appears in the bar when an **Activity** is picked in the list's filters, as the panel's
tab does: the parks, summits, islands and castles you worked, split by program (POTA, SOTA, IOTA,
WWFF…) with how many you have of each. On top are that program's three counts —worked, confirmed and
by paper QSL— and the panel's four views (all, confirmed, by QSL, not confirmed), with the search by
reference, name or place. Each row carries the code, the name and the place, the bands you worked it
on, the month of the latest QSO and a **C** or a **W**, as the panel's mark: confirmed (in LoTW or by
QSL) or worked and not confirmed. It opens on the program picked in the Activity, or on the one with
most references, and the buttons on top change it. It is asked when the view is opened and every five
minutes while it is in sight, and the agent answers "not changed" while you log no QSO, so the same
list does not travel again.

The **map** is the last view: the world in the theme's own colours (ocean, land, borders and grid per
theme) with the spots of the moment as dots in their type's colour, the ATNOs bigger, each with a thin
edge in the panel's colour so they don't melt together where many sit close. The dots grow
with the size of the map and, a little, as you zoom in. The ones the
agent places at their country's centre are nudged apart so they don't hide each other, and the
pointer over them says the place is approximate. As on the panel, a spot of 10 minutes or more is
drawn fainter and one of 30 or more fainter still, except the one picked. A station in a park or on
a summit is drawn there. With an **Activity** filter picked, the park is a pine tree, the summit a
mountain and any other place a square, red when you haven't worked the reference, amber when you
have and green when it is confirmed; the activations that made no alert show too, in grey, or in
amber when they would be a new reference. The station picked brings the receivers that heard it,
green when near and grey when far, as the band and mode chips leave them. The wheel zooms, dragging moves, and a double click or **Whole world** goes back to the
start; zoomed in, the states and provinces appear. The flat map wraps around sideways: dragging it
past the date line keeps going, as the panel's does, and up and down it stops at the poles. A dot's
name is drawn where it matters (the picked one, the ATNOs, the DXpeditions) and for everyone once
zoomed in, never on top of each other. The bar
above says how many spots it is showing, says so when there are none, and also when the outlines
could not be fetched. The 3 MB body is asked for once and kept: a theme change paints it from what the
window already had. Clicking a dot does what clicking the list does: the station goes to the card, the
form and the radio. The pointer over a dot says call, frequency, band, mode and country, and says when
the place is the country's centre rather than its grid; in a park or on a summit it adds the
reference and, with an Activity picked, whether you worked it.

A click on land with no spot picks the country underneath and opens it in the station card, with its
name, its grid and the bearing and distance to its centre. If the point falls in no outline, such as
a small island or a reef, it picks the entity whose centre is within 2.2 degrees. It works in all three
projections, and a drag picks nothing.

When the station is picked outside the map, from the list, the bandmap or WSJT-X, the view goes to it
the short way when it is out of sight; if it is already in view it stays put, and a click on the map
itself never moves it. In the azimuthal view the view stays centred on your QTH, and the globe keeps facing
where you left it.

The layers drawn over the map (the zones, Admin-1, the time zones, the references, the DXpeditions and APRS) are in the
**Layers** key's menu, which says how many are on; the projection stays in the bar. At the end of the
bar there are four icons, and the pointer over each one says what it does: **Whole world**, **No
panels**, **Own window** and **Save PDF…**.

**No panels** leaves the map on the whole window, with
the docks and the header out of the way; the same icon, or **Esc**, brings them back as they were:
the closed ones stay closed, the floating ones float again and the feeds stay folded if they were.
**Own window** opens the map in a window of its own, which maximizes and goes to another monitor, and
keeps its size and place for the next run. It is the same map: it paints what the window already has
and asks the agent for nothing new, so the layers keep their pace. While it is apart, the map's page
says where it went and carries the button to bring it back, and closing that window does the same. If
the program is closed with the map apart, the next run opens it that way.

**Save PDF…** saves the map as a PDF the size of the canvas at
that moment, exactly as it looks on screen (the projection, zoom and framing, the layers and the
selected station with its path), without the pointer or the grid card. It is drawn with the
same shapes and words as the window, so it stays sharp when zoomed in. It opens the save dialog
named `dx-agent-mapa-YYYYMMDD-HHMMZ.pdf` (UTC), and the status bar says where it went or why it
could not be saved. It also works with the map in its own window.

In the same bar, after the layers, is **Filters**: the list's filters, to change them without leaving
the map. The key says how many are on, and next to it each one as its key shows it: a type's code in its
box (B+M), the band and the mode in their colours, and the rest in words; with none on it says "none,
everything shows". It opens a menu with the bands, the modes, You need, the other alert
types, the continents, View, Activity and **Clear filters**, with the same counts as the list. They
are the same filters: what you change here changes the list, and the other way round. It works the
same with **No panels** and with the map in its own window, where the list is out of sight. The search
and the one-call filter are changed in the list, but the summary names them. **You're heard** has a
key of its own before Filters, because on the map it also draws who hears you, each arc in the colour of the band it heard you on (with the pointer over a receiver, the line at the
foot says band, mode, signal in dB, distance, the feed that brought the report and how long ago): turn it on and off
there, as in the list. On the map it is a
layer, not a filter: with it on, the stations the other filters leave stay (the other types picked,
or all of them with none), while the list shows only the spots of your own call.

Over the world, the night side and the edge where day meets night, the greyline. The sun's place is
worked out with the same maths the panel uses, so both agree, and the map rebuilds it once a minute
while it is in view, never per spot. In the dark themes both the tint and the line are painted; in the
light ones only the tint, as in the panel.

Above the map are the award layers, **DXCC**, **WAZ**, **ITU**, **WAS** and **Grids**, and one is on at
a time: a click turns one on, another turns it off, and the one left on comes back the next time the
window opens. Every entity, zone, state or square you worked is painted in the panel's three colours
(confirmed, worked and not worked), and the award's count sits next to the buttons, for instance
"2 confirmed · 3 worked · of 340". Under the buttons, two menus pick what counts, as the panel's award
bar, and each award remembers its own:

- **DXCC:** Mixed, Phone, CW, Digi, Satellite and Challenge.
- **WAZ:** its modes, Satellite, EME and 5BWAZ, each from its own start date.
- **ITU:** its modes and the classes by band (Classic, 5BWITUZ, WARC and 160 m).
- **WAS and Grids:** by mode.

In a view by band, "all bands" takes the list's band when exactly one is picked, and Mixed does the
same with the mode. The awards by band (Challenge, 5BWAZ and the ITU classes) paint each shape on a
scale from the land's colour to the confirmed one, by how many bands it has confirmed, and the count
says the class reached and what is missing for the next one. The count's tooltip has the detail by
band. When the layer has nothing worked, or it could not be fetched, a line says so and the map goes on
working. The shapes are built in the worker thread, from the outlines the map already had.

In the **Layers** menu, the zones select shows the lines and numbers of the **CQ** or **ITU** zones with any
layer, or none. With **WAZ** or **ITU** on, that award's zones are drawn: the menu shows them and can't
be changed until the award goes off. The lines come with the map's outlines, so turning them on asks
nothing of the agent.

The legend, between the bar and the map, says what each thing drawn means: the award's colours (or its
scale), the alerts' dots, the DXpeditions, your references, APRS, the receivers that hear you, your QTH and the night.
Each part shows only while what it explains is on the map. The small arrow at its left folds it down to
the word "Legend", and it opens folded the next time.

With **Grids** on, the squares being heard right now are drawn over the award: a new one on its band in
one colour and one already in the list in another. The pointer over a square outlines it and shows the
panel's card: the square and the view picked, its status, your bands with their modes (confirmed ones
with a ✓) and the stations on the air in that square, up to eight and then "+N more". The card is
built only when the square changes, sits beside the pointer without leaving the map, and in the
Satellite view lists no stations. **You're heard** has no button: it appears with the
list's **You're heard** filter and draws the receivers that heard your calls from your QTH, one per
call sign, the newest first and fading with age down to 40 % at the end of the window. With more than
25 receivers the names wait until you zoom in.

Next to the layers there is a **References** select: none, the parks (POTA), the summits (SOTA) or
both. Every one you worked is a dot or a triangle, green when confirmed and amber when only worked,
and the pointer says its code, its name and where it stands. They are asked when the layer is turned
on and every five minutes, only with the map in view, and the agent answers "not changed" while you
log no QSO.

Then comes the **DXpeditions** select, as the panel's: none, those on the air (the default), those
you need or all, and the choice is kept for the next run. Each one is a diamond at its place, in the
colour of its alert when it had one in the last 15 minutes and otherwise in its status' (ATNO, not
confirmed, few bands, most or all), edged in green when it was spotted in the last 15 minutes.
Several at one place spread on a small ring, with those on the air or needed on top. Its name shows
when you need it, it is an ATNO, not confirmed or on the air, or once you zoom in; the pointer says
its call, country and dates, and a click picks it like any spot. The station picked has its diamond
whatever the select says, and an alert of its placed at the country's centre is not drawn twice. The
list is the one the DXpeditions view uses, asked every minute only with the map in view.

With APRS on in Settings another select appears in the **Layers** menu, **APRS** or **APRS + mobiles**: the stations near you
(iGates, digipeaters and fixed ones, and the mobiles if you ask for them) and the direct RF links of the
last minutes, each in the colour of its distance. A normal day has short, dim lines; in an opening the
long ones show, lighter and thicker. The pointer over a station says its call, what it is and its note,
and over a link the two ends, the kilometres and the receptions. It is asked every 15 s with the map in
view, never per packet.

The projection select picks **Rectangular**, **Azimuthal** or **Globe**. The azimuthal one is the panel's:
the whole world centred on your QTH, north up. A station's bearing is the angle and its distance the
radius, so the short path is a straight line from the middle, and the edge of the disc is your
antipode. There is a circle every 2,500 km (with the distance written every 5,000) and a spoke every
30 degrees of bearing, with N, E, S and W around it. With the pointer over the disc, a dotted line
runs from your QTH and the bearing and the kilometres to that point are written beside it. It needs
your grid square, and the select says so when there is none. The layers, the night, the references,
APRS, the live grids, the provinces and the receivers are painted the same: every time you change
the projection they are cut again in the worker thread, without asking the agent for anything.

The globe is the panel's too: the Earth seen from space, with your QTH in the middle and only the half
that faces you. What lies on the far side is neither drawn nor picked. There is a meridian and a
parallel every 30 degrees. Dragging turns the globe: while it moves it draws the simplified outlines,
the night and the marks, and letting go cuts the world and every layer again for where it faces. The
arrow keys turn it 10 degrees at a time, and a double click (or the 0 key) turns it back to your QTH.
With the pointer over the globe, the great circle from your QTH to that point is drawn as a curve, with
the bearing and the kilometres beside it, always measured from your QTH even when the globe faces
somewhere else. It needs your grid square as well.

The night side and the greyline are painted as the panel paints them, rebuilt every minute. In the
azimuthal view the night is the circle 90 degrees from the sun, and when it is day at your QTH it
wraps around the edge of the disc. On the globe you see the part of the night that falls on the visible
half. The **Night (greyline)** checkbox in the **Layers** menu turns it off, and the window remembers it.

The map writes the names, as the panel does: every country's prefix, in a faint grey and only
where the country has room for it (zooming in brings out the small ones), the numbers of the CQ or ITU
zones drawn and, with WAS on, the codes of the states. Over the DXCC award's colours the prefixes
go solid with a halo, because the grey is lost there. No word is written over another: the bigger
country keeps its own and the other waits for a closer zoom. They are built with the world and with the
layer, never per spot, and which of them fit is kept while the map does not move.

Picking a station draws the short path from your QTH to its mark: the great circle dashed in the
accent colour, which in the azimuthal view is a straight line from the middle and on the globe a curve.
Its call, the short
path's heading, the long path's and the distance sit at the top left, as the panel's box beside the
award bar says them. It reaches a station that is not in the list too (typed, or heard in WSJT-X),
with the place its card gives it.
outlines are cut again in the worker for that projection: the agent is asked for nothing.

None of the three is asked per spot. With the map in view the squares are asked every 15 s, the
receivers every 10 s and the award layer on every 5 minutes, and the agent answers "not changed" while
you log no QSO. With another view in front nothing is asked, and neither when the world has not been
fetched yet.
