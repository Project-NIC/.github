<div align="center">

# ★ N.I.C. ★

**Native Intellect Community** — jednoduché osvědčené principy, standardní hardware, otevřené návrhy.

[English](https://github.com/Project-NIC) · **Čeština** · [Русский](https://github.com/Project-NIC/.github/blob/main/profile/README.ru.md)

[Co je NIC?](#co-je-nic)

</div>

---

# NIC-Heimdall

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Heimdall.jpg" width="300" alt="Heimdall"/></p>

**Plně modulární měřicí systém pro sledování země, vzduchu a ionosféry** — jeden společný základ s
řídicí jednotkou, přesnými hodinami, napájením a sběrnicemi a k němu jen ty měřicí moduly, které
místo potřebuje. Moduly jdou přidat, odebrat nebo vyměnit a zbytek stanice zůstane stejný.

→ **[Project-NIC/NIC-Heimdall](https://github.com/Project-NIC/NIC-Heimdall)** — 0.6.1, koncept: každá deska popsaná do poslední součástky, kód nad piny napsaný a otestovaný na počítači, zatím nic postaveno; Njord, vzdušná část, pomalé jednotky přes LoRa tam, kam kabel nedosáhne

<details>
<summary><b>Skříň</b> — centrála, hodiny, napájení, karty, přenos</summary>

| část | co to je | sběrnice · typ |
|---|---|---|
| [**Mayak**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak) | centrála — datalogger a spojení ven (Wi-Fi, modem, BLE), archiv na dvou kartách microSD | NodBus 1 |
| [**Kronos**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos) | hodiny — TCXO řízený z GNSS, takt sítě a sekunda do každé karty | — |
| ↳ [**Polaris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos/polaris) | GNSS frontend Kronosu, kupovaný — přijímač jen pro čas a anténa na nosné desce | — |
| [**Hermes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/hermes) | převodník BMS/MPPT — čte pro centrálu kupovanou baterii a nabíječ | — |
| [**Bifrost**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost) | master sběrnice NodBus — čtyři odbočky bod–bod, měď do 500 m, dál sklo | NodBus 2 |
| ↳ [**Argus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost/argus) | tatáž karta jako master NodBus mini — čtyři segmenty, nejvýš šestnáct sond | NodBus 3 |
| [**Galvani**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/galvani) | přenosová vrstva — jedenáct desek; vše, co opouští skříň, projde jednou z nich | — |
| [**Mimir**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mimir) | mini-Heimdall — centrála, hodiny, dvě karty, Palatine a Hermes na jedné desce | — |
| [**Proteus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/proteus) | nejmenší úplná centrála stanice, jedna deska do slotu 1-DIN — pro vozidlo nebo lokalitu s jednou jednotkou | — |

</details>

<details>
<summary><b>Jednotky</b> — co stanice měří</summary>

| jednotka | co měří | sběrnice · typ |
|---|---|---|
| [**Quake**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quake) | pohyb půdy, místní události a náklon | NodBus 5 |
| [**Tesla**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla) | blesky — sferiky VLF, každý impulz časovaný podle hodin sítě | NodBus 7 |
| ↳ [**Pip**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/pip) | nosné dlouhých vln — oblast D a čas z dlouhých vln; deska Tesly | NodBus 12 |
| ↳ [**Steinmetz**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/steinmetz) | poruchy na elektrických vedeních, z vozidla nebo z lokality; deska Tesly | NodBus 13 |
| [**Jansky**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/jansky) | celé dlouhovlnné pásmo 5–512 kHz najednou — blesky, oblouky na elektrických vedeních, až 1024 nosných, časové kódy, veřejné zprávy o počasí | NodBus 14 |
| [**Marconi**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/marconi) | celé krátkovlnné pásmo 0,5–30 MHz najednou — oblasti E a F: až 1024 stanic, sondovací vysílače, únik, směr | NodBus 4 |
| [**Sputnik**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/sputnik) | GNSS — celkový obsah elektronů a čas stanice, je-li osazen | NodBus 8 |
| [**Palatine**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine) | meteorologický základ — čtyři větve ModBus pro kupovanou meteosadu a vlastní moduly | NodBus 6 |
| ↳ [**Chinook**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine/chinook) | kvalita ovzduší — kupované jednotky na větvích Palatine | — |
| [**Quark**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark) | radiace — dvě provedení, trubicemi a scintilací | — |
| ↳ [**Quark-Tubes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/tubes) | každá trubice počítaná na jedné desce — trubice GM, Helion a Gadolin pro neutrony | mini 2 |
| ↳ [**Photon**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/photon) | gama a rentgenové záření scintilací, četnost i energie | NodBus 9 |
| ↳ [**Positron**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/positron) | beta obou znamének, na stejné desce s kanálem Neutron | NodBus 11 |
| [**Gauss**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gauss) | pomalé geomagnetické pole — uzavřená magnetometrická sonda | mini 1 |
| [**Pascal**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pascal) | tsunamimetr na mořském dně | mini 3 |
| [**Pluvius**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pluvius) | srážky, vážením | ModBus 5 |
| [**Ceres**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres) | vlhkost a teplota půdy, přes sklo | ModBus 6 |
| ↳ [**Sakura**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres/sakura) | ovlhčení listů — deska Ceres v korunách | ModBus 7 |
| [**Babel**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/babel) | jakýkoli senzor → Modbus RTU, převedeno u senzoru | ModBus 4 |

</details>

<details>
<summary><b>Njord</b> — vzdušná část, LoRa na 868 MHz</summary>

| jednotka | co to je | sběrnice · typ |
|---|---|---|
| [**Njord**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord) | pomalé jednotky tam, kam kabel nedosáhne, na vlastním panelu a článku — do stanice, do internetu nebo přes LoRaWAN | — |
| ↳ [**Iris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/iris) | přijímač ve stanici — MOD na větvi Palatine | ModBus 8 |
| ↳ [**Arke**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/arke) | velká polní jednotka — dvě větve ModBus s kupovanými čidly, Ceres, Sakura, vlastní 12V baterie | — |
| ↳ [**Ratatoskr**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/ratatoskr) | malá polní jednotka — teplota a vlhkost ve 2 m a v 5 cm, tlak, srážky | — |
| ↳ [**Huginn**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/huginn) | deska Iris v obyčejné krabici — brána do internetu tam, kde žádná stanice nestojí | — |

</details>

<details>
<summary><b>Stanice jako celek a software</b></summary>

| část | co to je |
|---|---|
| [**Atlantis**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/atlantis) | stavba do vody — Pascal a Gauss u pobřeží; dlouhá hluboká trasa je odložená |
| [**Daedalus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/daedalus) | stavba stanice — stožár, uzemnění, skříň, šachta, kabely |
| [**Gaia**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gaia) | atlas umístění — kam po planetě stanice patří |
| [**MLF**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md) | Matroshka Log File — archiv stanice, od karty po server; profil Heimdallu na jádře z NIC-SDK |
| [**NRC**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/NRC.md) | NIC Rice Codec — bezeztrátový, sloupec po sloupci; profil Heimdallu na jádře z NIC-SDK |
| [**Exporters**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/EXPORTERS.md) | archiv ve formátech, které svět přijímá — miniSEED, IAGA-2002, RINEX, BUFR, CSV, SQL, … |
| [**Server**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md#on-the-server) | soubory jako závazný archiv, katalog nad nimi a prohlížeč |
| [**Handset**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak/handset) | aplikace pro uvedení do provozu — telefon u otevřené skříně, přes BLE |

</details>

<br>

---

# NIC-Strelka

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Strelka.jpg" width="300" alt="Strelka"/></p>

**Pohyb zvířete pro veterinární vyšetření** — malé jednotky na nohou, trupu a hlavě psa, koně
nebo krávy zaznamenávají, jak se zvíře hýbe, všechny na jednom společném čase: živě v telefonu nebo
v počítači, celý záznam potom. Má nahradit levné sady senzorů, které se dnes prodávají, za jejich
cenu nebo levněji a v každém případě lépe; a pokusně i vibrace na strojích.

→ **[Project-NIC/NIC-Strelka](https://github.com/Project-NIC/NIC-Strelka)** — 0.9, koncept: celý návrh na papíře, desky popsané pro kreslení, firmware sestavený, záznam ve formátu MUF, základ aplikace se šesti menu, nic zatím neběželo; čeká na desky, na kterých poběží, nakreslené desky přijdou po 0.9

<details>
<summary><b>Části</b> — jednotky, velitel, krabičky a kufr, stykovka, aplikace</summary>

| část | co to je |
|---|---|
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/belka.jpg" width="90"/><br/>**Belka** | jednotka na zvířeti, se snímačem a kartou, v sadě jich je 1 až 32, na Materince, základní desce, jejíž jádro sdílí každá jednotka. Ugoljok, pro velké rázy na kopytě, je popsaný, ale nevyrábí se: kdo ho potřebuje, postaví si ho |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/zvjozdocka.jpg" width="90"/><br/>**Zvjozdočka** | Belka pro průmysl, se surovými daty až do 32 kHz: pro stroje v hale, samostatná sada s vlastním Povodokem |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/kryska.jpg" width="90"/><br/>**Kryska** | malá Belka, pro malá zvířata a běžná vyšetření: modul Fanstel BM20M, paměť na desce, v základu odolná |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/povodok.jpg" width="90"/><br/>**Povodok** | velitel sady, jeden až čtyři v sadě: vlastní Materinka s modulem Fanstel WM02C20C, Wi-Fi na 5 GHz, bez snímače a karty; dává sadě čas a předává, co měří, telefonu nebo počítači přes USB nebo Wi-Fi |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/korabl.jpg" width="90"/><br/>**Korabl** | krabička jednotky, každá své velikosti: utěsněné pouzdro, okénko pro světlo, uchycení |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/semjorka.jpg" width="90"/><br/>**Semjorka** | kufr, ve kterém se nosí celá sada |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/koroljov.jpg" width="90"/><br/>**Koroljov** | stavitel: jednotka a sada jako stavba — Korably, jednotka na těle, Stykovka a Semjorka |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/stykovka.jpg" width="90"/><br/>**Stykovka** | součást hardwaru: pětipinový magnetický konektor, na kabelu nebo na stanici pro celou sadu s USB hubem; slouží jen k nabíjení a k USB do počítače, který zkopíruje všechny jednotky naráz |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/pusinka.jpg" width="90"/><br/>**Pušinka** | aplikace v telefonu nebo počítači, její základ ve Flutteru se šesti menu: jeden kód pro Android, iPhone, Windows, macOS a Linux |

</details>

<details>
<summary><b>Co je v Belce</b> — moduly a součástky</summary>

- modul Fanstel BM20F: procesor a rádio Nordic nRF54LM20A, vlastní rádio sady na 2,4 GHz, anténa na plošném spoji
- snímač pohybu na jedněch ploškách: ST LSM6DSV16X, ±16 g a ±4 000 °/s, v Belce; ST LSM6DSV320X, ±16 g a druhý kanál do ±320 g, v Ugoljoku pro kopyto; TDK ICM-42686-P, ±32 g a ±4 000 °/s, ve Zvjozdočce pro surová data až do 32 kHz
- vlastní karta microSD uživatele ve slotu se zámkem, na celý záznam
- článek LiFePO4 LTOPOW LFP103042, 3,2 V, 720 mAh
- PMIC Nordic nPM1300: nabíjení, vypnutí odpojením článku (ship mode), měření článku pro palivoměr Nordicu, budiče světla
- dva stabilizátory TI TPS7A2030 na 3,0 V
- pětipinový magnetický kontakt pro nabíjení a USB, zapojený souměrně, takže jde nasadit oběma směry, s ochranou vstupu
- dva Hallovy spínače TI DRV5032: jednotka se ovládá přiloženým magnetem místo tlačítek, aby krabička zůstala vodotěsná
- dvoubarevná LED, kterou rozsvěcí i sám PMIC

</details>

<br>

---

# NIC-CrazyIvan

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-CrazyIvan.jpg" width="300" alt="Crazy Ivan"/></p>

**Neurální oblek** — až 596 elektrod a 108 pohybových senzorů, 64 z nich v rukavicích a ponožkách,
na obleku složeném z dílů: rukáv, nohavice, trup, čelenka. Vlastní signály svalů a pohyb těla jdou do počítače v batohu,
Radxa ROCK 5T s vlastním NPU nebo až se dvěma AI akcelerátory Hailo-10H, a celé tělo se
stává ovladačem počítače nebo hry. Vedle toho pomůcka pro rehabilitaci: lékař vidí, který sval
pracuje a jak silně.

→ **[Project-NIC/NIC-Crazy_Ivan](https://github.com/Project-NIC/NIC-Crazy_Ivan)** — 0.65, koncept: dva ADS1298 na každém modulu, až 288 kanálů, a LSM6DSV16X držený na taktu obleku, polyimidové pásky stíněné z obou stran, jednotky zalité na postroji a konektory jen na montáž, měniče Mamky na 1 MHz, Mrazík jako chladicí blok, čelenka Nataša s medvíďaty; stále na papíře, nic ještě není postaveno;
README česky, ostatní stránky anglicky

<details>
<summary><b>Části a všechna jména</b> — oblek, hlava, rodina v batohu, asistenti</summary>

| část | co to je |
|---|---|
| [**Rubaška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/rubaska) | košile: oblek sám, díly se snímacími moduly, Rebjata, rukavice Vešč a ponožka Kurja nožka, elektrody |
| ↳ [**Kaščej**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | Kostěj Nesmrtelný: postroj, přiléhavý overal s pásky a moduly, máchá se v čisté vodě |
| ↳ [**Strejda Al**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | strejda Al, podle Big Gay Ala ze *South Parku*: těsný kompresní overal přes Kaščeje, přitlačí elektrody k tělu |
| ↳ [**Rebjata**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | děcka: snímací moduly, Mamčiny vlastní děti, každé z nich Rebjonok; dva ADS1298, 16 kanálů EMG a pohybové senzory |
| ↳ [**Staršaja**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | nejstarší: hlavní procesor každé snímací jednotky, STM32H523 |
| ↳ [**Bratiški**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | bratříčci: pomocníci Staršaji na desce rukavice a ponožky, dnes přepínače, které jí podávají zóny pohybových senzorů jednu po druhé |
| ↳ [**Vešč**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | Věc, ruka Addamsových: rukavice, jedna deska na hřbetu ruky, 16 elektrod a až 24 pohybových senzorů |
| ↳ [**Kurja nožka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-sock) | ponožka: deska rukavice pro chodidlo, na bosou nohu nebo do bačkor |
| [**Bogatyr**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bogatyr) | bohatýr: pravidla, počty a pohybové senzory na těle; místa elektrod čekají na radu odborníků |
| [**Nataša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/natasa) | čelenka: radary, kamery, světlo, dva mikrofony, reproduktory, vibrace a tlačítka |
| [**Mamka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/mamka) | máma, základní deska: hodiny celého obleku, Ethernet k Baťovi, budiče linek a napájení obleku |
| ↳ [**Chodiki**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#clock) | nástěnné hodiny se závažím: jediný takt, podle kterého vzorkuje celý oblek |
| ↳ [**Pupovina**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#links-between-boards) | pupeční šňůra: osm linek z Mamky, zpravidla jedna na díl obleku, s napájením, taktem a daty |
| ↳ [**Kormilica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#mamkas-own-supply) | kojná: napájení obleku na Mamce, měniče linek, které krmí její děti |
| [**Baťa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bata) | táta, počítač v batohu: Radxa ROCK 5T, s Umnicí, Hailo-10H, nebo jen s vlastním NPU |
| ↳ [**Umnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#umnica) | chytrolínka: Hailo-10H, vzdělaná dcera, která myslí za tátu |
| ↳ [**Borovičok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#borovičok) | Staričok-Borovičok, česky Dědeček Hříbeček, Babuščin manžel: počítač B, aplikace a brýle |
| ↳ [**Ďaďa Sem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#ďaďa-sem) | strýček Sam, bydlí na půdě a všechno vidí: kamery |
| ↳ [**Storož**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#storož) | noční hlídač, náš Tron: když se něco vážně rozbije, zastaví domácnost a řekne proč |
| ↳ [**Budilnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#budilnik) | budík: hláškou do sluchátek probudí toho, kdo nechal oblek být, a když se nikdo neozve, uloží domácnost spát |
| ↳ **Nastěnka** | hodná nevlastní dcera z *Mrazíka*: hlavní software |
| ↳ **Macecha** | její macecha: přísný opravný software, který nic nepustí |
| ↳ [**Perevodčica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/SOFTWARE.md#output) | tlumočnice: převodníky výstupu pro Unreal, Unity, VRChat, laboratoř nebo robota |
| [**Terem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/terem) | komnata dcer: deska v obou slotech M.2 ROCKu 5T, jeho dvě Hailo-10H, každé s vlastním zdrojem |
| [**Babuška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/babuska) | babička: baterie a její BMS, batoh s pevnou skořepinou |
| ↳ [**Ključnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/HARDWARE.md#the-bms) | klíčnice: BMS, rozhoduje, co jde do Babuščiny spíže a ven; jejím tlačítkem se oblek zapíná a vypíná |
| ↳ **Kommunalka** | komunální byt: batoh, kde bydlí celá rodina a dělí se o jednu kuchyň |
| ↳ [**Mrazík**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/CONSTRUCTION.md#mrazík) | Mrazík: hliníkový chladicí blok kolem počítače a Mamky, zatím plochý |
| [**Porjadok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/porjadok) | pořádek: co platí pro každý modul, procesor, firmware a spoje |
| ↳ [**Pitanije**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#power) | jídlo i napájení: napájení obleku od Babušky až do každého modulu, s pojistkami a ochranami |
| [**Soňa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/sona) | asistentka pro neslyšící: pořád poslouchá a vibrací říká, co se kolem děje |
| [**Míša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/misa) | asistent, hlídač: radary a kamery hlídají překážky a varují sluchátky a čelenkou |
| [**Taťána**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/tatana) | asistentka: píše, co diktuješ, a předčítá text, knihy včetně |
| [**Nikita**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/nikita) | asistent: doba hudby jako vibrace |
| [**Pomoščnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/pomoscnik) | asistent, pomocník: podívá se na součástku, přečte její označení a najde ji, s brýlemi a kamerami |

</details>

<br>

---

# NIC-Sluchalo

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Sluchalo.jpg" width="300" alt="Sluchalo"/></p>

**Co je ve zdi, poznané podle stínu, který skrz ni vrhá Wi-Fi** — ruční hlava s jedenácti přijímači
Wi-Fi se otáčí na tyčce přitlačené k jedné straně zdi, malá krabička na druhé straně vysílá.
Kabel, trubka nebo ocelový profil mezi nimi pole zeslabí a hlava zmapuje kde. Každý přijímač jede
na vlastním krystalu: obraz se kreslí jen z amplitud. Každé nastavení i všechna surová data
zůstávají otevřená tomu, kdo s ní pracuje.

**A Netopýr s Datlem** — na stejném základu, **Bázi** (procesorový modul Forlinx FET3576J-C, jeden
Li-pol článek, 7" displej, kamera a termokamera, port pro hlavy): akustická kamera, jejíž hlava,
**Ucho**, nese 64 mikrofonů na vrtuli o průměru 18 cm, jejichž surové bity jdou do Báze, a ukáže,
kudy uniká plyn pod tlakem nebo kde se opotřebovává ložisko, jako skvrnu přes obraz kamery, a po
Datlově poklepu, které místo povrchu zní dutě.

**A Ariadné**, jejíž nit ukazuje cestu — tři hledačky v jedné hlavě na Bázi, držené jako hledačka
vedení, s koncem **Klubokem**, kouzelným klubkem: nit, tedy kabel sledovaný podle signálu na něm,
ze sítě nebo z jakékoli zapojené hledačky vedení; spoj nebo kabel, který jiskří; a teplo
**Gradusnikem**, kamerou a termokamerou Báze, jejichž obrazy se překrývají. **A Jezevec** — kov
v zemi, v podlaze a ve zdi, železo odlišené od mědi, prstencem **Tlapou**. Vedle nich **Iljič**,
napětí a proud pro kteroukoli hlavu; **Malčik**, ruční Iljič; a **Popov**, vysílač Iskry do vodiče.

→ **[Project-NIC/NIC-Sluchalo](https://github.com/Project-NIC/NIC-Sluchalo)** — 0.6, koncept: Báze, hlavní deska, do které se zapojuje každý nástroj, s netlistem a všemi hodinami; požadavky Rysa, jeho hrubě spočítaná fyzika a součástky; hlava Netopýra Ucho s netlistem a vrtulí; požadavky a principy Ariadné a Jezevce; Iljič, Malčik a Popov rozhodnutí na papíře; zatím nic postavené ani změřené; dál zkoušky u skutečné zdi a na úniku, které je rozhodnou

<details>
<summary><b>Části</b> — jiskra, lucerna, kolchoz a ostatní</summary>

| část | co to je |
|---|---|
| **Iskra** | jiskra: vysílač za zdí, dvě zkřížené antény, které se střídají |
| **Rys** | rys, který vidí skrz zdi: přístroj přiložený ke zdi — Valenki a Kolchoz |
| **Valenki** | válenky: podvozek — **Nožka**, tyčka, na které se hlava točí, a rukojeť |
| **Kolchoz** | kolchoz: hlava — všechno, co se točí |
| **Brigáda** | brigáda: devět přijímačů v řadě, **Mužíků**, každý se svou anténou, **Kosou** |
| **Předseda** | předseda: zkřížená dvojice na konci řady se **Srpem** a **Molotem**, jedinými vysílači v hlavě |
| **Gensek** | generální tajemník: jeden procesor nade vším — FET3576J-C Báze (Rockchip RK3576J) |
| **Iljič** | Iljičova žárovka: napětí a proud, jednotka pro kteroukoli hlavu |
| **Pravda**, **Matjugalnik** | noviny a tlampač: displej a zvuk |
| **Levša** | Leskovův levoruký kovář: konstrukce |
| **Báze** | základ: hlavní deska, do které se zapojuje každý nástroj — Gensek, napájení, displej, **Gradusnik** (kamera a termokamera s překrytými obrazy), tlačítka a port pro hlavy |
| **Netopýr**, **Datel** | netopýr a strakapoud: akustická kamera na úniky plynů, její hlava **Ucho** a její poklep na dutiny |
| **Ariadné**, **Klubok** | Ariadnina nit a kouzelné klubko, které ukazuje cestu: nit, jiskření a teplo v jedné hlavě, teplo **Gradusnikem**, teploměrem |
| **Jezevec**, **Tlapa** | jezevec a jeho tlapa: kov v zemi, v podlaze a ve zdi |
| **Malčik** | chlapec: ruční Iljič, jediný samostatný nástroj |
| **Popov** | Alexandr Popov, ruský vynálezce rádia: vysílač Iskry do vodiče |

</details>

<br>

---

# NIC-Tiros

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Tiros.jpg" width="300" alt="Tiros"/></p>

**Letový zapisovač, který se najde** — úzká destička do modelu rakety, letadla nebo dronu:
zrychlení až ±320 g, otáčení, magnetické pole, tlak, teplota a vlhkost vzduchu, vše v plné
rychlosti do vlastní paměti; za letu živý náhled přes LoRa, po přistání poloha — dokud tě
přijímač na zemi k jednotce nedovede, posledních pár metrů jen podle signálu, jako hon na lišku.
Běžné součástky, za zlomek ceny prodávaných lokátorů. Nic neřídí.

→ **[Project-NIC/NIC-Tiros](https://github.com/Project-NIC/NIC-Tiros)** — 0.9, koncept: požadavky, princip, výpočty a součástky hotové, antény vybrané; rádiové rámce, nastavení, bootovací log, stavy firmwaru, stránka přijímače i jeho deska odsouhlasené, firmware napsaný, otestovaný na počítači a sestavený pro desky, včetně aktualizace jednotky přes SMP; čeká na desky, na kterých poběží, nakreslené desky přijdou po 0.9

<details>
<summary><b>Části</b> — opičky, raketový konstruktér, kabiny</summary>

| část | co to je |
|---|---|
| **Able** | velká jednotka do letadla nebo dronu — podle makaka, který v roce 1959 letěl na raketě Jupiter a vrátil se živý |
| **Baker** | malá jednotka do rakety — podle opičky kotula, Ableovy parťačky ze stejného letu |
| **Ham** | přijímač na zemi a hledač — podle šimpanze z letu Mercury-Redstone 2, 1961 |
| **Goddard** | konstrukce, desky — podle Roberta Goddarda, první raketa na kapalné palivo, 1926 |
| **Hamilton** | firmware — podle Margaret Hamilton, která vedla palubní software Apolla |
| **Mercury**, **Gemini** | krabičky Bakera a Ablea, jednomístná a dvoumístná — doporučení pro stavitele, ne nakreslená krabička |

</details>

<br>

---

# NIC-Agni

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Agni.jpg" width="300" alt="Agni"/></p>

**Pokojový termostat, ve kterém se nikdo nehrabe** — malá krabička na zdi, na dvě tužkové baterie na
roky: drží místnost podle týdenního programu spínáním vstupu kotle, až 230 VAC; nastavuje se
tlačítky na ní, ze stránky v telefonu přes Bluetooth LE nebo kabelem USB, heslem, které nikdy neletí
vzduchem, nebo z místní sítě Zigbee nebo Thread bez cloudu. Tlačítka z výroby smějí všechno; zamkne
je jen telefon nebo brána a žádný kód je neodemkne; vyndání baterií ani otevření krabice nikdy
nenechá topení zapnuté.

→ **[Project-NIC/NIC-Agni](https://github.com/Project-NIC/NIC-Agni)** — 0.9, koncept: požadavky, princip a součástky vybrané, deska zapsaná jako spoje připravená ke kreslení, firmware napsaný pro Fanstel BM20E a přeložený, stránka pro telefon napsaná a na počítači vyzkoušená proti firmwaru; deska nenakreslená, žádné zařízení nepostavené, firmware ani stránka na žádném neběžely

<details>
<summary><b>Části</b> — zařízení na zdi, stránka v telefonu, brána</summary>

| část | co to je |
|---|---|
| **zařízení** | krabička na zdi: procesor a rádio v jednom modulu, Fanstel BM20E s Nordic nRF54LM20A; displej, čidlo, bistabilní relé s přepínacím kontaktem do 230 VAC, pět tlačítek do kříže, uprostřed Menu, a šesté, funkční, je-li osazené |
| **stránka** | webová stránka v Chrome nebo Edge v telefonu, nainstalovaná jako aplikace, která zařízení nastavuje přes Bluetooth LE, nebo kabelem USB z počítače či z telefonu s Androidem, kterým přináší i nový firmware |
| **brána** | volitelná: brána Zigbee na místním počítači, nebo ovladač Matter s hraničním směrovačem Thread, nebo posluchač Bluetooth; zařízení hlásí každému z nich, nastavení bere od brány Zigbee nebo Matter a program Z jen od brány Zigbee |

</details>

<br>

---

# NIC-Lampyris

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Lampyris.jpg" width="300" alt="Lampyris"/></p>

**Laser game do haly i ven, kterou si může postavit každý** — hráči mají oblek a zbraň jako v dnešní
laser game a hra navíc ví, kam kdo dostal zásah a kde v hale zrovna je. Zásah přenáší infračervené
světlo, polohu a společný čas rádio UWB. Oblek se skládá z částí, od hrudi a zad až po celé tělo;
dají se přidat granáty, miny, vlajky a věž, která střílí sama. Venku visí stejné Anchory na
stromech, mají baterku a spojuje je Wi-Fi; polohu a čas tam dává GPS na helmě.

→ **[Project-NIC/NIC-Lampyris](https://github.com/Project-NIC/NIC-Lampyris)** — 0.1, koncept: první verze na papíře, každá věc má bloky a seznam součástek, zprávy a registry jsou domluvené, výpočty jsou skripty; jestli bude svítit zbraň, nebo oblek, nechává na těch, kdo hrají; nic není postavené, změřené ani naprogramované a prosí se o pomoc

<details>
<summary><b>Části</b> — oblek, zbraně, výbušniny, vlajka, věž, aréna</summary>

| část | co to je |
|---|---|
| [**Oblek**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/suit/README.cs.md) | hlavní jednotka na zádech, baterky na opasku a sedm částí těla, každá se svou deskou; 44 plátů, 162 čidel |
| [**Zbraně**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/guns/README.cs.md) | pistole, upilovaná brokovnice, útočná puška a odstřelovací puška se závěrem; všechny mají stejnou desku |
| [**Výbušniny**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/explosives/README.cs.md) | granát, nášlapná mina, mina s lankem a nálož s ručním odpalovačem; i výbuch je světlo a přepážka ho zastaví |
| [**Vlajka**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/flag/README.cs.md) | svítí barvou svého týmu, ví, kdo ji nese a jestli je doma |
| [**Věž**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/tower/README.cs.md) | hledá hráče radarem, otáčí se a střílí; kroužek kolem ní je na to, aby se dala sestřelit |
| [**Aréna**](https://github.com/Project-NIC/NIC-Lampyris/blob/main/arena/README.cs.md) | 5 až 128 Anchorů na stropě, jejich switch a malý server; [venku](https://github.com/Project-NIC/NIC-Lampyris/blob/main/arena/README.cs.md#venku) jsou Anchory bez kabelu |

</details>

<br>

---

# NIC-SDK

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-SDK.jpg" width="300" alt="SDK"/></p>

**Sdílené knihovny, formáty a nástroje Project-NIC** — jeden domov pro to, co používá víc
projektů: napsané jednou, každý projekt si připne svou verzi. Jako první **MUF**, formát záznamu:
bloky o velikosti sektoru, každý se svým CRC; proudy s vlastní rychlostí; každá hodnota popsaná
přímo v souboru.

→ **[Project-NIC/NIC-SDK](https://github.com/Project-NIC/NIC-SDK)** — 0.5.5, koncept: jádro MUF, jeho zapisovač a čtečka v C i v Pythonu, navzájem shodné bajt po bajtu; převod do GPX; MLF a NRC, jejich jádra v C i v Pythonu; MUF a MLF do miniSEED a IAGA-2002; měřicí nástroj NRC; bootlog, jeden záznam pro každou jednotku; VMFE, prohlížení souborů MUF a MLF jako jedna stránka HTML; moduly pro jednotku na Nordic nRF54 a nPM1300 — PMIC, světlo, palivoměr a hlídání VBUS; další exporty přijdou

<details>
<summary><b>Části</b></summary>

| část | co to je |
|---|---|
| **MUF** | Matroshka Universal File — formát záznamu, jako první ho píše NIC-Tiros |
| [**MLF**](https://github.com/Project-NIC/NIC-SDK/blob/main/MLF.md) | Matroshka Log File — dynamický kontejner vedle MUF: záznamy libovolné délky, kodek pro každý segment |
| [**NRC**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRC.md) | NIC Rice Codec — bezeztrátové celočíselné řady do jednoho bitového proudu, bez tabulky |
| [**Bootlog**](https://github.com/Project-NIC/NIC-SDK/blob/main/BOOTLOG.md) | jeden záznam 64 B na každý start každé jednotky, posledních 64 přežije vypnutí; čte se jako stejný text, start na řádek |
| [**VMFE**](https://github.com/Project-NIC/NIC-SDK/blob/main/VMFE.md) | Volkov Matroshka File Explorer — jedna stránka HTML, která v prohlížeči otevírá složky a soubory MUF a MLF, hodnoty záznamu kreslí a zapisuje je jako CSV nebo SQLite |
| [**Moduly nRF**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRF.md) | PMIC, dvoubarevné světlo a palivoměr baterie pro jednotku na Nordic nRF54 a nPM1300; hlídání VBUS pro její MCUboot |

</details>

<br>

---

# ★ N.I.C. ★
## NIC — Native Intellect Community

---

## Co je NIC?

NIC je pro lidi, kteří:

- Využívají jednoduché a osvědčené principy
- Jsou ochotní testovat a tvořit
- Pracují se standardizovaným hardwarem a prostředím
- Nepotřebují nafouklá řešení, aby dokázali, že něco umí

NIC je revoluční hnutí všech soudruhů a soudružek, kterým nevyhovuje dnešní přeplácaný a zbytečně složitý svět.

*"V jednoduchosti je síla."*

---
[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](https://opensource.org/licenses/MIT)

Vive la résistance ! ✊
