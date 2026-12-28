# WM – Waypoints Manager

[English](#english) | [Ελληνικά](#ελληνικά)

![WM and the aircraft it supports / Το WM και τα αεροσκάφη που υποστηρίζει](WM_9.7.png)

## English

WM enters waypoints into your aircraft automatically in DCS World. It takes points from the F10 map or from a mission file and presses the cockpit buttons for you.

**Version:** 9.7 | **System:** Windows, DCS World | **Languages:** Greek, English

WM starts in Greek. Click **EN** at the top right to switch to English.

### What it does

- Picks up coordinates and terrain elevation with left Alt + click on the F10 map.
- Lists every airbase on the map you are playing, coloured by side, when you click an empty waypoint.
- Reads the route from a mission file (`.miz`).
- Detects which aircraft you are flying and enters the waypoints with one button.
- Lets you change the name, order, coordinates and elevation.
- Saves and loads lists as `.txt`, so you can share them.
- Sits on top of DCS and hides with Scroll Lock, or with any key or joystick button you choose.

### Aircraft

| Aircraft | Max waypoints | Where they go |
| --- | --- | --- |
| A-7E Corsair II (mod) | 9 | DEST 1-9 |
| F-16C / F-16D Viper | 24 | STPT 1-24 |
| F/A-18C Hornet | 59 | WYPT after the selected one |
| A-10C / A-10C II | 50 | New waypoints in the CDU |
| AV-8B Harrier | 59 | WP after the selected one |
| Mirage 2000C | 20 | Next WPs in the PCN |
| F-15E Strike Eagle | 99 | Route A, from 1A |
| C-130J-30 Super Hercules | 50 | New flight plan, Route 1 |
| Ka-50 Black Shark | 6 | WP 1-6 in the PVI-800 |
| AH-64D Apache | 50 | New points in the TSD |

Automatic entry has been checked in simulation, not in every aircraft inside DCS. The first time, try it with one or two points.

### Installation

1. Put `WM_9.7.exe` in a folder of its own.
2. Copy `WM_Export.lua` to `Saved Games\DCS\Scripts` or `Saved Games\DCS.openbeta\Scripts`.
3. Open `Export.lua` in the same folder. If it does not exist, create it.
4. Add this line at the end of it:

```lua
local wm_ok, wm_err = pcall(dofile, lfs.writedir().."Scripts\\WM_Export.lua")
```

5. Copy `WM_Hook.lua` to the `Scripts\Hooks` folder. If the folder does not exist, create it. This file provides the airbase list.
6. Restart DCS.

DCS must run in borderless or windowed mode, otherwise WM does not show on top of it.

### Usage

1. Start a mission, get in the aircraft and press **Ping Aircraft** to check the connection.
2. On the F10 map, left Alt + click a point.
3. The first time only, release Alt and press **COPY** yourself in the COORDINATES window. From then on WM presses it.
4. Add the rest of the points, one at a time.
5. Go back to the cockpit with the avionics running and press **Send WPs**.
6. Do not touch the cockpit controls until it finishes.

To add an airbase, click an empty waypoint and pick it from the list. Blue airbases are blue, Red are red, Neutral are white, and grey means DCS did not give a side. The airbase goes into the first empty position of the TAB with its name, coordinates and elevation.

Note that on the F-16 it overwrites the STPTs from 1 onwards, and on the C-130J it replaces the whole flight plan. On the A-7E, first turn NAV COMPUTER to PWR.

To change the show/hide key, click **⌨ Scroll Lock** in the top bar of WM and press the key you want, on its own or with Ctrl, Alt or Shift, or a joystick button. Esc cancels. Pick a key that DCS does not use, because the press reaches the game too.

Full details are in the [manual (English and Greek)](WM_9.7_Manual.pdf).

### If something does not work

- **No reply from DCS:** unpause, check the line in `Export.lua` and restart the mission.
- **The airbase list is empty:** check that `WM_Hook.lua` is in `Scripts\Hooks`, restart DCS and open the list while a mission is running.
- **COPY not found:** press COPY once by hand. This is also needed when you change screen resolution.
- **The show/hide key does nothing:** if DCS runs as administrator, run WM as administrator too.
- **A point does not enter the list:** see `wm_debug.log` next to the exe.

### Running from source

You need Python 3 on Windows.

```bat
python -m pip install pyperclip pillow keyboard
python WM_9.7.py
```

To build the exe, run `build_WM_exe.bat`.

WM talks to DCS only inside your own computer, over UDP ports 15471, 15472 and 15473.

### Credits

© 2026 =GR= Astr0, LOCK-ON GREECE.

The button codes are mainly based on DCS-BIOS. WM is an independent project and is not affiliated with Eagle Dynamics. Use of the application is at your own risk.

---

## Ελληνικά

Το WM περνάει αυτόματα waypoints στο αεροσκάφος σου μέσα στο DCS World. Παίρνει σημεία από τον χάρτη F10 ή από αρχείο mission και πατάει μόνο του τα κουμπιά του cockpit.

**Έκδοση:** 9.7 | **Σύστημα:** Windows, DCS World | **Γλώσσες:** Ελληνικά, Αγγλικά

### Τι κάνει

- Παίρνει συντεταγμένες και υψόμετρο εδάφους με αριστερό Alt + κλικ στον χάρτη F10.
- Με κλικ σε κενό waypoint δείχνει όλα τα αεροδρόμια του χάρτη που παίζεις, με το χρώμα της πλευράς τους.
- Διαβάζει το δρομολόγιο από αρχείο mission (`.miz`).
- Αναγνωρίζει ποιο αεροσκάφος πετάς και γράφει τα waypoints με ένα κουμπί.
- Σου επιτρέπει να αλλάξεις όνομα, σειρά, συντεταγμένες και υψόμετρο.
- Αποθηκεύει και φορτώνει λίστες σε `.txt`, για να τις μοιράζεσαι.
- Εμφανίζεται πάνω από το DCS και κρύβεται με Scroll Lock ή με όποιο πλήκτρο ή κουμπί joystick ορίσεις.

### Αεροσκάφη

| Αεροσκάφος | Μέγιστα waypoints | Πού γράφονται |
| --- | --- | --- |
| A-7E Corsair II (mod) | 9 | DEST 1-9 |
| F-16C / F-16D Viper | 24 | STPT 1-24 |
| F/A-18C Hornet | 59 | WYPT μετά το επιλεγμένο |
| A-10C / A-10C II | 50 | Νέα waypoints στο CDU |
| AV-8B Harrier | 59 | WP μετά το επιλεγμένο |
| Mirage 2000C | 20 | Επόμενα WP του PCN |
| F-15E Strike Eagle | 99 | Route A, από το 1A |
| C-130J-30 Super Hercules | 50 | Νέο flight plan, Route 1 |
| Ka-50 Black Shark | 6 | WP 1-6 του PVI-800 |
| AH-64D Apache | 50 | Νέα points στο TSD |

Η αυτόματη εισαγωγή έχει ελεγχθεί σε προσομοίωση, όχι σε κάθε αεροσκάφος μέσα στο DCS. Την πρώτη φορά δοκίμασε με ένα ή δύο σημεία.

### Εγκατάσταση

1. Βάλε το `WM_9.7.exe` σε έναν δικό του φάκελο.
2. Αντέγραψε το `WM_Export.lua` στον φάκελο `Saved Games\DCS\Scripts` ή `Saved Games\DCS.openbeta\Scripts`.
3. Άνοιξε το `Export.lua` στον ίδιο φάκελο. Αν δεν υπάρχει, φτιάξε το.
4. Πρόσθεσε αυτή τη γραμμή στο τέλος του:

```lua
local wm_ok, wm_err = pcall(dofile, lfs.writedir().."Scripts\\WM_Export.lua")
```

5. Αντέγραψε το `WM_Hook.lua` στον φάκελο `Scripts\Hooks`. Αν δεν υπάρχει ο φάκελος, φτιάξε τον. Αυτό το αρχείο δίνει τη λίστα των αεροδρομίων.
6. Ξεκίνα ξανά το DCS.

Το DCS πρέπει να τρέχει σε borderless ή windowed, αλλιώς το WM δεν φαίνεται από πάνω.

### Χρήση

1. Ξεκίνα mission, μπες στο αεροσκάφος και πάτα **Ping Aircraft** για να ελέγξεις τη σύνδεση.
2. Στον χάρτη F10 κάνε αριστερό Alt + κλικ σε ένα σημείο.
3. Μόνο την πρώτη φορά, άφησε το Alt και πάτα εσύ το **COPY** στο παράθυρο COORDINATES. Από εκεί και πέρα το πατάει το WM.
4. Πρόσθεσε τα υπόλοιπα σημεία, ένα κάθε φορά.
5. Γύρνα στο cockpit με τα avionics σε λειτουργία και πάτα **Send WPs**.
6. Μην αγγίζεις τα χειριστήρια του cockpit μέχρι να τελειώσει.

Για να βάλεις αεροδρόμιο, κάνε κλικ σε κενό waypoint και διάλεξέ το από τη λίστα. Μπλε είναι τα Blue, κόκκινα τα Red, άσπρα τα Neutral, και γκρι όσα το DCS δεν έδωσε πλευρά. Το αεροδρόμιο μπαίνει στην πρώτη κενή θέση του TAB, με όνομα, συντεταγμένες και υψόμετρο.

Πρόσεξε ότι στο F-16 γράφει πάνω στα STPT από το 1 και στο C-130J αντικαθιστά όλο το flight plan. Στο A-7E γύρνα πρώτα το NAV COMPUTER στο PWR.

Για να αλλάξεις το πλήκτρο εμφάνισης, πάτα **⌨ Scroll Lock** στην πάνω μπάρα του WM και μετά το πλήκτρο που θέλεις, μόνο του ή με Ctrl, Alt ή Shift, ή ένα κουμπί joystick. Με Esc ακυρώνεις. Διάλεξε πλήκτρο που δεν χρησιμοποιεί το DCS, γιατί το πάτημα φτάνει και στο παιχνίδι.

Όλες οι λεπτομέρειες είναι στο [εγχειρίδιο](WM_9.7_Manual.pdf).

### Αν κάτι δεν δουλεύει

- **Καμία απάντηση από DCS:** βγες από το pause, έλεγξε τη γραμμή στο `Export.lua` και ξεκίνα πάλι το mission.
- **Η λίστα αεροδρομίων είναι άδεια:** έλεγξε ότι το `WM_Hook.lua` είναι στο `Scripts\Hooks`, ξεκίνα ξανά το DCS και άνοιξε τη λίστα ενώ τρέχει mission.
- **Δεν βρήκα το COPY:** πάτα το COPY μία φορά με το χέρι. Χρειάζεται και όταν αλλάζεις ανάλυση οθόνης.
- **Το πλήκτρο εμφάνισης δεν κάνει τίποτα:** αν το DCS τρέχει ως διαχειριστής, τρέξε και το WM ως διαχειριστής.
- **Ένα σημείο δεν μπαίνει στη λίστα:** δες το `wm_debug.log` δίπλα στο exe.

### Εκτέλεση από τον κώδικα

Χρειάζεται Python 3 σε Windows.

```bat
python -m pip install pyperclip pillow keyboard
python WM_9.7.py
```

Για να φτιάξεις το exe, τρέξε το `build_WM_exe.bat`.

Το WM μιλάει με το DCS μόνο μέσα στον υπολογιστή σου, από τις θύρες UDP 15471, 15472 και 15473.

### Συντελεστές

© 2026 =GR= Astr0, LOCK-ON GREECE.

Οι κωδικοί των κουμπιών βασίζονται κυρίως στο DCS-BIOS. Το WM είναι ανεξάρτητο έργο και δεν συνδέεται με την Eagle Dynamics. Η χρήση της εφαρμογής γίνεται με δική σας ευθύνη.
