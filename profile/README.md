<div align="center">

# ★ N.I.C. ★

**Native Intellect Community** — simple, proven principles, standard hardware, open designs.

**English** · [Čeština](https://github.com/Project-NIC/.github/blob/main/profile/README.cs.md) · [Русский](https://github.com/Project-NIC/.github/blob/main/profile/README.ru.md)

[What is NIC?](#what-is-nic)

</div>

---

# NIC-Arduino

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Arduino.jpg" width="300" alt="Arduino"/></p>

**The storage, transport and viewer stack for small devices** — a crash-safe log format, optional
compression and encryption, the bridges in and out, exporters for the seismic and geomagnetic
networks, and a viewer.

→ **[Project-NIC/NIC-Arduino](https://github.com/Project-NIC/NIC-Arduino)** — 1.2, closed: the final version

<details>
<summary><b>The modules</b> — eight</summary>

| module | what it is |
|---|---|
| [**NIC-MLA**](https://github.com/Project-NIC/NIC-Arduino/tree/main/mla) | Matroshka Logging Archive — the base log format, one crash-safe file |
| [**NIC-DMD**](https://github.com/Project-NIC/NIC-Arduino/tree/main/dmd) | Delta Markov Duda — optional compression |
| [**NIC-KSF**](https://github.com/Project-NIC/NIC-Arduino/tree/main/ksf) | Kolmogorov Shannon Feistel — optional encryption |
| [**NIC-GLUE-IN**](https://github.com/Project-NIC/NIC-Arduino/tree/main/glue-in) | write data into an MLA log |
| [**NIC-GLUE-OUT**](https://github.com/Project-NIC/NIC-Arduino/tree/main/glue-out) | read and export an MLA log — CSV, SQLite, … |
| [**NIC-MSEED**](https://github.com/Project-NIC/NIC-Arduino/tree/main/mseed) | an MLA log → miniSEED (ObsPy / SeisComP / FDSN) |
| [**NIC-IAGA**](https://github.com/Project-NIC/NIC-Arduino/tree/main/iaga) | an MLA log → IAGA-2002 (INTERMAGNET / SuperMAG) |
| [**NIC-VDE**](https://github.com/Project-NIC/NIC-Arduino/tree/main/vde) | Volkov Data Ecosystem — browse and export MLA logs |

</details>

<br>

---

# NIC-Heimdall

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Heimdall.jpg" width="300" alt="Heimdall"/></p>

**A fully modular measuring system for the ground, the air and the ionosphere** — one common base
with the head, a precise clock, the power and the buses, and only the measuring modules that the
site needs. A module can be added, removed or replaced, and the rest of the station stays as it is.

→ **[Project-NIC/NIC-Heimdall](https://github.com/Project-NIC/NIC-Heimdall)** — 0.6.1, a concept: every board described to the part, the code above the pins written and tested on a PC, nothing built yet; Njord, the air part, slow units beyond a cable's reach over LoRa

<details>
<summary><b>The enclosure</b> — the head, the clock, the power, the cards, the transport</summary>

| part | what it is | bus · type |
|---|---|---|
| [**Mayak**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak) | the head — datalogger and uplink (Wi-Fi, a modem, BLE), the archive on two microSD cards | NodBus 1 |
| [**Kronos**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos) | the timekeeper — a GNSS-disciplined TCXO, the network clock and the second to every card | — |
| ↳ [**Polaris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos/polaris) | Kronos's GNSS front, bought — a time-only receiver and antenna on a carrier | — |
| [**Hermes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/hermes) | the BMS/MPPT converter — reads the bought pack and charger for the head | — |
| [**Bifrost**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost) | the NodBus master — four point-to-point spurs, copper to 500 m, glass beyond | NodBus 2 |
| ↳ [**Argus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost/argus) | the same card as the NodBus mini master — four segments, sixteen sondes at most | NodBus 3 |
| [**Galvani**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/galvani) | the transport layer — eleven boards; anything that leaves the enclosure crosses one | — |
| [**Mimir**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mimir) | mini-Heimdall — the head, the clock, two cards, Palatine and Hermes on one PCB | — |
| [**Proteus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/proteus) | the smallest whole station head, one PCB in a 1-DIN slot — for a vehicle or a one-unit site | — |

</details>

<details>
<summary><b>The units</b> — what the station measures</summary>

| unit | what it measures | bus · type |
|---|---|---|
| [**Quake**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quake) | ground motion, local events and tilt | NodBus 5 |
| [**Tesla**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla) | lightning — VLF sferics, every impulse timed on the network clock | NodBus 7 |
| ↳ [**Pip**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/pip) | longwave carriers — the D-region, and longwave time; Tesla's board | NodBus 12 |
| ↳ [**Steinmetz**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/steinmetz) | faults on power lines, from a vehicle or a site; Tesla's board | NodBus 13 |
| [**Jansky**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/jansky) | the longwave band, 5–512 kHz, all at once — lightning, arcs on power lines, up to 1024 carriers, time codes, open weather texts | NodBus 14 |
| [**Marconi**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/marconi) | the shortwave band, 0,5–30 MHz, all at once — the E and F regions: up to 1024 stations, sounders, fading, direction | NodBus 4 |
| [**Sputnik**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/sputnik) | GNSS — total electron content, and the station's time when fitted | NodBus 8 |
| [**Palatine**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine) | the meteo base — four ModBus arms for the bought weather set and the house modules | NodBus 6 |
| ↳ [**Chinook**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine/chinook) | air quality — bought units on Palatine's arms | — |
| [**Quark**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark) | radiation — two builds, by tubes and by scintillation | — |
| ↳ [**Quark-Tubes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/tubes) | every tube counted on one board — GM tubes, Helion and Gadolin for neutrons | mini 2 |
| ↳ [**Photon**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/photon) | γ / X-ray by scintillation, counts and energy | NodBus 9 |
| ↳ [**Positron**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/positron) | beta, both signs, with Neutron's channel on the same board | NodBus 11 |
| [**Gauss**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gauss) | the slow geomagnetic field — a sealed magnetometer sonde | mini 1 |
| [**Pascal**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pascal) | a tsunami gauge on the sea floor | mini 3 |
| [**Pluvius**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pluvius) | precipitation, weighed | ModBus 5 |
| [**Ceres**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres) | soil moisture and temperature, through glass | ModBus 6 |
| ↳ [**Sakura**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres/sakura) | leaf wetness — Ceres's board in the canopy | ModBus 7 |
| [**Babel**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/babel) | any sensor → Modbus RTU, converted at the sensor | ModBus 4 |

</details>

<details>
<summary><b>Njord</b> — the air part, LoRa at 868 MHz</summary>

| unit | what it is | bus · type |
|---|---|---|
| [**Njord**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord) | slow units beyond a cable's reach, on their own panel and cell — to the station, to the internet, or over LoRaWAN | — |
| ↳ [**Iris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/iris) | the receiver at the station — a MOD on a Palatine arm | ModBus 8 |
| ↳ [**Arke**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/arke) | the large field unit — two ModBus arms of bought sensors, Ceres, Sakura, on its own 12 V pack | — |
| ↳ [**Ratatoskr**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/ratatoskr) | the small field unit — temperature and humidity at 2 m and 5 cm, pressure, rain | — |
| ↳ [**Huginn**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/huginn) | Iris's board in a plain box — the gateway to the internet where no station stands | — |

</details>

<details>
<summary><b>The station as a whole, and the software</b></summary>

| part | what it is |
|---|---|
| [**Atlantis**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/atlantis) | the water build — Pascal and Gauss off shore; the long deep run is shelved |
| [**Daedalus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/daedalus) | building the station — mast, earthing, enclosure, vault, cables |
| [**Gaia**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gaia) | the siting atlas — where the stations go across the planet |
| [**MLF**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md) | Matroshka Log File — the station's archive, from the card to the server; Heimdall's profile on NIC-SDK's core |
| [**NRC**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/NRC.md) | NIC Rice Codec — lossless, column by column; Heimdall's profile on NIC-SDK's core |
| [**Exporters**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/EXPORTERS.md) | the archive in the world's formats — miniSEED, IAGA-2002, RINEX, BUFR, CSV, SQL, … |
| [**Server**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md#on-the-server) | the files as the archive of record, a catalogue over them, and the viewer |
| [**Handset**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak/handset) | the commissioning app — the phone at the open enclosure, over BLE |

</details>

<br>

---

# NIC-BumbleBee <sub><i>Russian Power</i></sub>

**The power side — NIC-FPLG, a crankshaft-free two-stroke linear engine:** two pistons on one rod
with a tubular linear generator at its centre, running at mechanical resonance rather than at a
controlled speed. ~3 kW mechanical, 1–1,5 kW electrical; **twinned in anti-phase** it cancels ~88 %
of its own vibration.

→ **[Project-NIC/NIC-BumbleBee](https://github.com/Project-NIC/NIC-BumbleBee)** — 0.5, a concept

<br>

---

# NIC-Strelka

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Strelka.jpg" width="300" alt="Strelka"/></p>

**The motion of an animal, for a veterinary examination** — small units on the legs, the trunk and
the head of a dog, a horse or a cow record how it moves, all on one common time: live on a phone or
a computer, the whole record afterwards. To replace the cheap sensor sets sold today, at their price
or below and better in any case; and, as an experiment, vibration on machines.

→ **[Project-NIC/NIC-Strelka](https://github.com/Project-NIC/NIC-Strelka)** — 0.9, a concept: the whole design on paper, the boards described for drawing, the firmware built, the record on MUF, the application's base with its six menus, nothing run yet; waiting for boards to run on, the drawn boards after 0.9

<details>
<summary><b>The parts</b> — the units, the commander, the boxes and the case, the docking, the application</summary>

| part | what it is |
|---|---|
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/belka.jpg" width="90"/><br/>**Belka** | the unit on the animal, with its sensor and its card, 1 to 32 in a set, on Materinka, the base board whose core every unit shares. Ugoljok, for large shocks on the hoof, is described but not made: whoever needs it builds it |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/zvjozdocka.jpg" width="90"/><br/>**Zvjozdočka** | the Belka for industry, with raw data up to 32 kHz: for machines in a hall, a set of its own with its own Povodok |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/kryska.jpg" width="90"/><br/>**Kryska** | the small Belka, for small animals and the ordinary examinations: Fanstel's BM20M, its memory on its board, built sturdy as standard |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/povodok.jpg" width="90"/><br/>**Povodok** | the set's commander, one to four in a set: its own Materinka with Fanstel's WM02C20C, Wi-Fi at 5 GHz, neither sensor nor card; it gives the set its time and passes what it measures to the phone or the computer, by USB or Wi-Fi |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/korabl.jpg" width="90"/><br/>**Korabl** | the box of a unit, each of its own size: the sealed case, its window for the light, its fastening |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/semjorka.jpg" width="90"/><br/>**Semjorka** | the case that carries a whole set |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/koroljov.jpg" width="90"/><br/>**Koroljov** | the builder: the unit and the set as a structure — the Korabls, the unit on the body, Stykovka and Semjorka |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/stykovka.jpg" width="90"/><br/>**Stykovka** | part of the hardware: the five-pin magnetic contact, on a lead or on a station for the whole set with a USB hub; it serves the charge and USB to a computer alone, a computer copying every unit at once |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/pusinka.jpg" width="90"/><br/>**Pušinka** | the application on the phone or the computer, its base in Flutter with its six menus: one code for Android, iPhone, Windows, macOS and Linux |

</details>

<details>
<summary><b>Inside a Belka</b> — the modules and the parts</summary>

- Fanstel's BM20F module: Nordic's nRF54LM20A processor and radio, the set's own radio at 2,4 GHz, an antenna on the board
- the motion sensor, on one land: ST's LSM6DSV16X, ±16 g and ±4 000 °/s, in the Belka; ST's LSM6DSV320X, ±16 g and a second channel to ±320 g, in Ugoljok, for the hoof; TDK's ICM-42686-P, ±32 g and ±4 000 °/s, in Zvjozdočka, for raw data up to 32 kHz
- the user's own microSD card in a locking slot, for the whole record
- a LiFePO4 cell, LTOPOW's LFP103042, 3,2 V, 720 mAh
- Nordic's nPM1300 PMIC: the charge, ship mode as the off, the cell measured for Nordic's fuel gauge, the light's drivers
- two TI TPS7A2030 regulators at 3,0 V
- a five-pin magnetic contact for the charge and USB, wired symmetric so that it goes on either way round, its inlet guarded
- two TI DRV5032 Hall switches: the unit is worked by a magnet held to it instead of buttons, so that the box stays watertight
- a two-colour LED, lit by the PMIC as well

</details>

<br>

---

# NIC-CrazyIvan

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-CrazyIvan.jpg" width="300" alt="Crazy Ivan"/></p>

**A neural suit** — up to 596 electrodes and 108 motion sensors, 64 of them in the gloves and the
socks, on a suit put together from pieces: a sleeve, a trouser leg, the torso, a headband. The muscles' own signals and the body's
motion go to a computer in the backpack, a Radxa ROCK 5T with its own NPU or up to two Hailo-10H AI
accelerators, and the whole body becomes the controller for a computer or a game. Second, an
aid for rehabilitation: a doctor sees which muscle works and how hard.

→ **[Project-NIC/NIC-Crazy_Ivan](https://github.com/Project-NIC/NIC-Crazy_Ivan)** — 0.65, a concept: two ADS1298 on every module, up to 288 channels, and the LSM6DSV16X held to the suit's clock, polyimide strips shielded on both faces, the units potted on the harness with connectors for assembly only, Mamka's converters at 1 MHz, Mrazík the cooling block, Nataša the headband with her cubs; still on paper, nothing built yet

<details>
<summary><b>The parts and every name</b> — the suit, the head, the family in the backpack, the assistants</summary>

| part | what it is |
|---|---|
| [**Rubaška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/rubaska) | the shirt: the suit itself, the pieces with their sensing modules, the Rebjata, the glove Vešč and the sock Kurja nožka, the electrodes |
| ↳ [**Kaščej**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | Koschei the Deathless: the harness, a skin-tight overall with the bands and the modules on it, rinsed in clean water |
| ↳ [**Strejda Al**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | Uncle Al, after Big Gay Al of *South Park*: the tight compression overall over Kaščej that presses the electrodes to the body |
| ↳ [**Rebjata**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | the kids: the sensing modules, Mamka's own children, each one a Rebjonok; two ADS1298, 16 EMG channels and the motion sensors |
| ↳ [**Staršaja**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | the elder: every sensing unit's main processor, an STM32H523 |
| ↳ [**Bratiški**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | the little brothers: Staršaja's helpers on the glove's and the sock's board, today the switches that hand her each zone of motion sensors in turn |
| ↳ [**Vešč**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | the Thing, the Addams' hand: the glove, one board on the back of the hand, 16 electrodes and up to 24 motion sensors |
| ↳ [**Kurja nožka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-sock) | the sock: the glove's board for the foot, for a bare foot or slippers |
| [**Bogatyr**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bogatyr) | the strongman: the rules, the counts and the motion sensors on the body; the electrodes' places wait for professionals' advice |
| [**Nataša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/natasa) | the headband: radars, cameras, a light, two microphones, speakers, vibration and buttons |
| [**Mamka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/mamka) | mum, the base board: the clock for the whole suit, the Ethernet to Baťa, the line drivers and the suit's power |
| ↳ [**Chodiki**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#clock) | the wall clock with weights: the one clock the whole suit samples by |
| ↳ [**Pupovina**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#links-between-boards) | the umbilical cord: the eight lines from Mamka, by default one a piece of the suit, with power, the clock and data |
| ↳ [**Kormilica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#mamkas-own-supply) | the wet nurse: the suit's power on Mamka, the lines' converters that feed her children |
| [**Baťa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bata) | dad, the computer in the backpack: a Radxa ROCK 5T, with Umnica, the Hailo-10H, or its own NPU alone |
| ↳ [**Umnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#umnica) | the clever one: a Hailo-10H, the educated daughter who thinks for dad |
| ↳ [**Borovičok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#borovičok) | Staričok-Borovičok, the grandfather mushroom, Babuška's husband: computer B, the applications and the glasses |
| ↳ [**Ďaďa Sem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#ďaďa-sem) | Uncle Sam, who lives in the attic and watches everything: the cameras |
| ↳ [**Storož**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#storož) | the night watchman, our Tron: when something fatal breaks he stops the household and says why |
| ↳ [**Budilnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#budilnik) | the alarm clock: wakes a wearer who has left the suit alone with a line in the headphones, and if nobody answers puts the household to bed |
| ↳ **Nastěnka** | the good stepdaughter of *Mrazík*: the main software |
| ↳ **Macecha** | her stepmother: the strict correcting software that lets nothing through |
| ↳ [**Perevodčica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/SOFTWARE.md#output) | the interpreter: the output's converters for Unreal, Unity, VRChat, a lab or a robot |
| [**Terem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/terem) | the daughters' chamber: the board in the ROCK 5T's two M.2 slots, its two Hailo-10H with a supply each |
| [**Porjadok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/porjadok) | order: what holds for every module, the processor, the firmware and the links |
| ↳ [**Pitanije**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#power) | food, and a power supply: the suit's power from Babuška down to every module, with its fuses and protections |
| [**Babuška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/babuska) | grandma: the battery and its BMS, the hard-shell backpack |
| ↳ [**Ključnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/HARDWARE.md#the-bms) | the housekeeper with the keys: the BMS, which decides what goes in and out of Babuška's pantry; her button switches the suit on and off |
| ↳ **Kommunalka** | a communal flat: the backpack, where the whole family lives and shares one kitchen |
| ↳ [**Mrazík**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/CONSTRUCTION.md#mrazík) | Father Frost: the aluminium cooling block around the computer and Mamka, flat for now |
| [**Soňa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/sona) | assistant for the deaf: listens all the time and tells by vibration what is happening around |
| [**Míša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/misa) | assistant, the watchdog: radars and cameras watch for obstacles and warn through the headphones and the headband |
| [**Taťána**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/tatana) | assistant: types what you dictate and reads text aloud, books included |
| [**Nikita**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/nikita) | assistant: the beat of the music as vibration |
| [**Pomoščnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/pomoscnik) | assistant, the helper: looks at a part, reads its marking and finds it, with the glasses and the cameras |

</details>

<br>

---

# NIC-Sluchalo

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Sluchalo.jpg" width="300" alt="Sluchalo"/></p>

**What is in a wall, seen by the shadow Wi-Fi casts through it** — a hand-held head with eleven
Wi-Fi receivers turns on a rod held to one face of the wall; a small box on the other side sends. A
cable, a pipe or a steel stud between them dims the field, and the head maps where. Every receiver
runs on its own crystal: the picture is drawn from amplitudes alone. Every setting and all the raw
data stay open to whoever uses it.

**And Netopýr, the bat, with Datel, the woodpecker** — on the same base, **the Báze** (Forlinx's
FET3576J-C processor module, one Li-pol cell, a 7" display, a camera and a thermal camera, the port
for heads): an acoustic camera whose head, **Ucho**, carries 64 microphones on a propeller 18 cm
across, their raw bits sent to the Báze, and shows where a gas under pressure escapes or a bearing
wears, as a spot over the camera's picture, and by Datel's knock which patch of a surface rings
hollow.

**And Ariadné**, whose thread leads the way — three finders in one head on the Báze, held like a
cable locator, its end **Klubok**, the magic ball of thread: the thread, a cable followed by the
signal on it, the mains or any tracer already plugged in; a joint or a cable sparking; and heat by
**Gradusnik**, the Báze's camera and thermal camera laid over each other. **And Jezevec**, the
badger — metal in the ground, the floor and the wall, iron told from copper, by a ring, **Tlapa**.
Beside them **Iljič**, the voltage and the current for any head; **Malčik**, a hand-held Iljič; and
**Popov**, Iskra's sender into a wire.

→ **[Project-NIC/NIC-Sluchalo](https://github.com/Project-NIC/NIC-Sluchalo)** — 0.6, a concept: the Báze, the main board every tool plugs into, with its netlist and every clock; Rys's requirements, its physics roughly computed and its parts; Netopýr's head Ucho with its netlist and the propeller; Ariadné's and Jezevec's requirements and principles; Iljič, Malčik and Popov decided on paper; nothing built or measured yet; next, the trials at a real wall and on a leak that decide them

<details>
<summary><b>The parts</b> — the spark, the lantern, the collective farm and the rest</summary>

| part | what it is |
|---|---|
| **Iskra** | the spark: the sender behind the wall, two crossed antennas taking turns |
| **Rys** | the lynx, which sees through walls: the tool held to the wall — Valenki and Kolchoz |
| **Valenki** | the felt boots: the undercarriage — **Nožka**, the rod the head turns on, and the grip |
| **Kolchoz** | the collective farm: the head — everything that turns |
| **Brigáda** | the work brigade: nine receivers in a row, the **Mužíci**, each with its antenna, its **Kosa** |
| **Předseda** | the chairman: the crossed pair at the row's end, with **Serp** and **Molot**, the only senders in the head |
| **Gensek** | the general secretary: one processor over everything — the Báze's FET3576J-C (the Rockchip RK3576J) |
| **Iljič** | Ilyich's lamp: the voltage and the current, a unit for any head |
| **Pravda**, **Matjugalnik** | the newspaper and the loudhailer: the display and the sound |
| **Levša** | Leskov's left-handed smith: the construction |
| **Báze** | the base: the main board every tool plugs into — Gensek, the power, the display, **Gradusnik** (the camera and the thermal camera laid over each other), the buttons and the port for heads |
| **Netopýr**, **Datel** | the bat and the woodpecker: the acoustic camera for gas leaks, its head **Ucho**, the ear, and its knock for hollows |
| **Ariadné**, **Klubok** | Ariadne's thread and the magic ball that leads the way: the thread, sparking and heat in one head, the heat by **Gradusnik**, the thermometer |
| **Jezevec**, **Tlapa** | the badger and its paw: metal in the ground, the floor and the wall |
| **Malčik** | the boy: a hand-held Iljič, the one tool on its own |
| **Popov** | Alexander Popov, a Russian inventor of radio: Iskra's sender into a wire |

</details>

<br>

---

# NIC-Tiros

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Tiros.jpg" width="300" alt="Tiros"/></p>

**A flight recorder that is found again** — a narrow board for a model rocket, a model plane or a
drone: acceleration to ±320 g, rotation, the magnetic field, the air's pressure, temperature and
humidity, written at full rate into its own memory; a live view over LoRa while it flies, and its
position after it lands — until a receiver on the ground leads you to it, the last metres by the
signal alone, a fox hunt. Ordinary parts, at a fraction of what such trackers are sold for. It
steers nothing.

→ **[Project-NIC/NIC-Tiros](https://github.com/Project-NIC/NIC-Tiros)** — 0.9, a concept: the requirements, the principle, the sums and the parts settled, the antennas chosen; the radio's frames, the settings, the boot log, the firmware's states, the receiver's page and its board agreed, the firmware written, tested on a computer and built for the boards, a unit's update by SMP among it; waiting for boards to run on, the drawn boards after 0.9

<details>
<summary><b>The parts</b> — the monkeys, the rocket man, the capsules</summary>

| part | what it is |
|---|---|
| **Able** | the big unit, for a plane or a drone — after the rhesus monkey flown on a Jupiter rocket in 1959 and recovered alive |
| **Baker** | the small unit, for a rocket — after the squirrel monkey, Able's companion on the same flight |
| **Ham** | the receiver on the ground, and the finder — after the chimpanzee of Mercury-Redstone 2, 1961 |
| **Goddard** | the construction, the boards — after Robert Goddard, the first liquid-fuelled rocket, 1926 |
| **Hamilton** | the firmware — after Margaret Hamilton, who led Apollo's flight software |
| **Mercury**, **Gemini** | Baker's and Able's housings, one seat and two — a recommendation to the builder, not a drawn box |

</details>

<br>

---

# NIC-Agni

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Agni.jpg" width="300" alt="Agni"/></p>

**A room thermostat that nobody fiddles with** — a small box on the wall, on two AA cells for years:
it keeps a room to a week's program by switching a boiler's input, up to 230 VAC; it is set at its
own buttons, from a page in the phone over Bluetooth LE or by its USB cable, with a password that
never goes over the air, or from a local Zigbee or Thread network with no cloud. Its buttons may do
everything as it comes; only the phone or the gateway locks them, and no code unlocks them; taking
the cells out or opening the box never leaves the heating on.

→ **[Project-NIC/NIC-Agni](https://github.com/Project-NIC/NIC-Agni)** — 0.9, a concept: the requirements, the principle and the parts chosen, the board written as nets for drawing, the firmware written for Fanstel's BM20E and built, the phone's page written and tested on a computer against the firmware; no board drawn, no unit made, neither run on one

<details>
<summary><b>The parts</b> — the unit on the wall, the page in the phone, the gateway</summary>

| part | what it is |
|---|---|
| **the unit** | the box on the wall: the processor and its radio in one module, Fanstel's BM20E with Nordic's nRF54LM20A; a display, the sensor, a bistable relay with a changeover contact up to 230 VAC, five buttons in a cross, Menu in the middle, and a sixth, the function button, if fitted |
| **the page** | a web page in the phone's Chrome or Edge, installed as an app, which sets the unit over Bluetooth LE, or by the USB cable from a computer or an Android phone, which also brings a new firmware |
| **the gateway** | optional: a Zigbee gateway on a local computer, or a Matter controller with a Thread border router, or a Bluetooth listener; the unit reports to any of them, takes settings from the Zigbee or the Matter gateway, and its program Z from the Zigbee gateway alone |

</details>

<br>

---

# NIC-VZV

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-VZV.jpg" width="300" alt="VZV"/></p>

**A small autonomous forklift that collects cans** — it finds them by itself, drives along the lines
of the field and brings them home two at a time. One robot, one size, three versions by price; and
beside them the cheapest one, Dirt Cheap, which only pushes. Made for Ketchup House at the Robotic
Day in Prague.

→ **[Project-NIC/NIC-VZV](https://github.com/Project-NIC/NIC-VZV)** — 0.1, a concept: the mechanics modelled, the circuit of the board worked out, the programs described, a match simulated on a PC; nothing built or measured

<details>
<summary><b>The versions and the parts</b> — Dirt Cheap, cheap, middle, expensive</summary>

| part | what it is |
|---|---|
| [**Dirt Cheap**](https://github.com/Project-NIC/NIC-VZV/tree/main/cheapest) | the cheapest version, a small robot of its own with an Arduino Nano and ready modules; it has no lift and pushes the cans home row by row |
| [**cheap**](https://github.com/Project-NIC/NIC-VZV/tree/main/cheap) | the robot with 16 rangefinders; the processor on the board decides |
| [**middle**](https://github.com/Project-NIC/NIC-VZV/tree/main/middle) | the robot with eight lasers of 64 zones each; the processor on the board decides |
| [**expensive**](https://github.com/Project-NIC/NIC-VZV/blob/main/PRINCIPLE.md#what-the-expensive-one-sees) | the robot with four cameras; the computer ROCK 5T decides |
| [**the board**](https://github.com/Project-NIC/NIC-VZV/tree/main/board) | the same in all three forklifts, with an STM32H562: reads the lines, runs the motors, guards the battery and the robot |
| **the lift** | a screw, a fork and two rails that take a can under its rim; it lifts, it does not grip |
| **the battery** | two LiFePO4 cells; they stand at the back and balance the cans |

</details>

<br>

---

# NIC-SDK

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-SDK.jpg" width="300" alt="SDK"/></p>

**Project-NIC's shared libraries, formats and tools** — one home for what more than one project
uses, written once and pinned by each project. First **MUF**, the record format: blocks of a
sector, each with its CRC; streams at their own rates; every value described in the file itself.

→ **[Project-NIC/NIC-SDK](https://github.com/Project-NIC/NIC-SDK)** — 0.5.4, a concept: MUF's core, its writer and reader in C and in Python, held to each other byte for byte; MUF to GPX; MLF and NRC, their cores in C and in Python; MUF and MLF to miniSEED and IAGA-2002; NRC's measuring tool; the boot log, one record for every unit; the modules for a unit on Nordic's nRF54 and nPM1300 — the PMIC, the light, the fuel gauge and the VBUS gate; more exporters and a viewer to come

<details>
<summary><b>The parts</b></summary>

| part | what it is |
|---|---|
| **MUF** | Matroshka Universal File — the record format, first written by NIC-Tiros |
| [**MLF**](https://github.com/Project-NIC/NIC-SDK/blob/main/MLF.md) | Matroshka Log File — the dynamic container beside MUF: records of any length, a codec per segment |
| [**NRC**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRC.md) | NIC Rice Codec — lossless integer series into one bit stream, no table |
| [**The boot log**](https://github.com/Project-NIC/NIC-SDK/blob/main/BOOTLOG.md) | one record of 64 B for every start of every unit, the last 64 kept through power-off; read as the same text, a start a line |
| [**The nRF modules**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRF.md) | the PMIC, the two-coloured light and the fuel gauge for a unit on Nordic's nRF54 and nPM1300; the VBUS gate for its MCUboot |

</details>

<br>

---

# ★ N.I.C. ★
## NIC — Native Intellect Community

---

## What is NIC?

NIC is for people who:

- Use simple and proven principles
- Are willing to test and create
- Work with standardized hardware and environments
- Don't need bloated solutions to prove they know what they're doing

NIC is a revolutionary movement of all comrades who are fed up with today's overpriced and unnecessarily complex world.

*"Strength lies in simplicity."*

---
[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](https://opensource.org/licenses/MIT)

Vive la résistance ! ✊
