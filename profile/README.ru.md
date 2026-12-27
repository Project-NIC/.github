<div align="center">

# ★ N.I.C. ★

**Native Intellect Community** — простые проверенные принципы, стандартное железо, открытые проекты.

[English](https://github.com/Project-NIC) · [Čeština](https://github.com/Project-NIC/.github/blob/main/profile/README.cs.md) · **Русский**

[Что такое NIC?](#что-такое-nic)

</div>

---

# NIC-Arduino

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Arduino.jpg" width="300" alt="Arduino"/></p>

**Программный стек хранения, передачи и просмотра данных для малых устройств** — формат журнала,
устойчивый к сбоям, необязательные сжатие и шифрование, мосты на вход и выход, экспортёры для
сейсмических и геомагнитных сетей и просмотрщик.

→ **[Project-NIC/NIC-Arduino](https://github.com/Project-NIC/NIC-Arduino)** — 1.2, закрыто: окончательная версия

<details>
<summary><b>Модули</b> — восемь</summary>

| модуль | что это |
|---|---|
| [**NIC-MLA**](https://github.com/Project-NIC/NIC-Arduino/tree/main/mla) | Matroshka Logging Archive — базовый формат журнала, один устойчивый к сбоям файл |
| [**NIC-DMD**](https://github.com/Project-NIC/NIC-Arduino/tree/main/dmd) | Delta Markov Duda — необязательное сжатие |
| [**NIC-KSF**](https://github.com/Project-NIC/NIC-Arduino/tree/main/ksf) | Kolmogorov Shannon Feistel — необязательное шифрование |
| [**NIC-GLUE-IN**](https://github.com/Project-NIC/NIC-Arduino/tree/main/glue-in) | запись данных в журнал MLA |
| [**NIC-GLUE-OUT**](https://github.com/Project-NIC/NIC-Arduino/tree/main/glue-out) | чтение и экспорт журнала MLA — CSV, SQLite, … |
| [**NIC-MSEED**](https://github.com/Project-NIC/NIC-Arduino/tree/main/mseed) | журнал MLA → miniSEED (ObsPy / SeisComP / FDSN) |
| [**NIC-IAGA**](https://github.com/Project-NIC/NIC-Arduino/tree/main/iaga) | журнал MLA → IAGA-2002 (INTERMAGNET / SuperMAG) |
| [**NIC-VDE**](https://github.com/Project-NIC/NIC-Arduino/tree/main/vde) | Volkov Data Ecosystem — просмотр и экспорт журналов MLA |

</details>

<br>

---

# NIC-Heimdall

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Heimdall.jpg" width="300" alt="Heimdall"/></p>

**Полностью модульная измерительная система для наблюдения за землёй, воздухом и ионосферой** — одна
общая основа с центральным блоком, точными часами, питанием и шинами и только те измерительные
модули, которые нужны площадке. Модуль можно добавить, убрать или заменить, а остальная станция
останется прежней.

→ **[Project-NIC/NIC-Heimdall](https://github.com/Project-NIC/NIC-Heimdall)** — 0.6.1, концепция: каждая плата описана до последнего компонента, код над выводами написан и проверен на компьютере, пока ничего не построено; Njord, воздушная часть, медленные блоки по LoRa там, куда не доходит кабель

<details>
<summary><b>Корпус</b> — центральный блок, часы, питание, карты, передача</summary>

| часть | что это | шина · тип |
|---|---|---|
| [**Mayak**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak) | центральный блок — регистратор и связь с миром (Wi-Fi, модем, BLE), архив на двух картах microSD | NodBus 1 |
| [**Kronos**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos) | часы — TCXO, подстраиваемый по GNSS, такт сети и секунда для каждой карты | — |
| ↳ [**Polaris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/kronos/polaris) | GNSS-фронтенд Kronos, покупной — приёмник только для времени и антенна на плате-носителе | — |
| [**Hermes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/hermes) | преобразователь BMS/MPPT — читает для центрального блока покупную батарею и зарядное устройство | — |
| [**Bifrost**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost) | мастер шины NodBus — четыре отвода точка–точка, медь до 500 m, дальше стекло | NodBus 2 |
| ↳ [**Argus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/bifrost/argus) | та же карта как мастер NodBus mini — четыре сегмента, не более шестнадцати зондов | NodBus 3 |
| [**Galvani**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/galvani) | транспортный уровень — одиннадцать плат; всё, что выходит из корпуса, проходит через одну из них | — |
| [**Mimir**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mimir) | mini-Heimdall — центральный блок, часы, две карты, Palatine и Hermes на одной плате | — |
| [**Proteus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/proteus) | самый маленький полный центральный блок станции, одна плата в слот 1-DIN — для машины или места с одним блоком | — |

</details>

<details>
<summary><b>Блоки</b> — что измеряет станция</summary>

| блок | что измеряет | шина · тип |
|---|---|---|
| [**Quake**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quake) | движение грунта, местные события и наклон | NodBus 5 |
| [**Tesla**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla) | молнии — сферики ОНЧ, каждый импульс привязан к часам сети | NodBus 7 |
| ↳ [**Pip**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/pip) | длинноволновые несущие — область D и время по длинным волнам; плата Tesla | NodBus 12 |
| ↳ [**Steinmetz**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/tesla/steinmetz) | повреждения на линиях электропередачи, с машины или с места; плата Tesla | NodBus 13 |
| [**Jansky**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/jansky) | весь длинноволновый диапазон 5–512 kHz сразу — молнии, дуги на линиях электропередачи, до 1024 несущих, коды времени, открытые сводки погоды | NodBus 14 |
| [**Marconi**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/marconi) | весь коротковолновый диапазон 0,5–30 MHz сразу — области E и F: до 1024 станций, зондирующие передатчики, замирания, направление | NodBus 4 |
| [**Sputnik**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/sputnik) | GNSS — полное электронное содержание и время станции, если установлен | NodBus 8 |
| [**Palatine**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine) | метеобаза — четыре ветви ModBus для покупного метеокомплекта и собственных модулей | NodBus 6 |
| ↳ [**Chinook**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/palatine/chinook) | качество воздуха — покупные блоки на ветвях Palatine | — |
| [**Quark**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark) | радиация — два исполнения, трубками и сцинтилляцией | — |
| ↳ [**Quark-Tubes**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/tubes) | каждая трубка считается на одной плате — трубки ГМ, Helion и Gadolin для нейтронов | mini 2 |
| ↳ [**Photon**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/photon) | гамма и рентген сцинтилляцией, счёт и энергия | NodBus 9 |
| ↳ [**Positron**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/quark/scintillation/positron) | бета обоих знаков, на той же плате с каналом Neutron | NodBus 11 |
| [**Gauss**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gauss) | медленное геомагнитное поле — герметичный магнитометрический зонд | mini 1 |
| [**Pascal**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pascal) | датчик цунами на морском дне | mini 3 |
| [**Pluvius**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/pluvius) | осадки, взвешиванием | ModBus 5 |
| [**Ceres**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres) | влажность и температура почвы, через стекло | ModBus 6 |
| ↳ [**Sakura**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/ceres/sakura) | увлажнённость листьев — плата Ceres в кроне | ModBus 7 |
| [**Babel**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/babel) | любой датчик → Modbus RTU, преобразование у датчика | ModBus 4 |

</details>

<details>
<summary><b>Njord</b> — воздушная часть, LoRa на 868 МГц</summary>

| блок | что это | шина · тип |
|---|---|---|
| [**Njord**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord) | медленные блоки там, куда не доходит кабель, на своей панели и элементе — к станции, в интернет или через LoRaWAN | — |
| ↳ [**Iris**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/iris) | приёмник на станции — MOD на ветви Palatine | ModBus 8 |
| ↳ [**Arke**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/arke) | большой полевой блок — две ветви ModBus с покупными датчиками, Ceres, Sakura, своя батарея 12 В | — |
| ↳ [**Ratatoskr**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/ratatoskr) | малый полевой блок — температура и влажность на 2 м и 5 см, давление, осадки | — |
| ↳ [**Huginn**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/njord/huginn) | плата Iris в простом корпусе — шлюз в интернет там, где нет станции | — |

</details>

<details>
<summary><b>Станция в целом и программы</b></summary>

| часть | что это |
|---|---|
| [**Atlantis**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/atlantis) | морское исполнение — Pascal и Gauss у берега; длинная глубоководная линия отложена |
| [**Daedalus**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/daedalus) | постройка станции — мачта, заземление, корпус, колодец, кабели |
| [**Gaia**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/gaia) | атлас размещения — где на планете стоят станции |
| [**MLF**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md) | Matroshka Log File — архив станции, от карты до сервера; профиль Heimdall на ядре из NIC-SDK |
| [**NRC**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/NRC.md) | NIC Rice Codec — без потерь, столбец за столбцом; профиль Heimdall на ядре из NIC-SDK |
| [**Exporters**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/EXPORTERS.md) | архив в форматах, которые принимает мир — miniSEED, IAGA-2002, RINEX, BUFR, CSV, SQL, … |
| [**Server**](https://github.com/Project-NIC/NIC-Heimdall/blob/main/core/archive/MLF.md#on-the-server) | файлы как основной архив, каталог над ними и просмотрщик |
| [**Handset**](https://github.com/Project-NIC/NIC-Heimdall/tree/main/mayak/handset) | приложение для ввода в эксплуатацию — телефон у открытого корпуса, через BLE |

</details>

<br>

---

# NIC-BumbleBee <sub><i>Russian Power</i></sub>

**Энергетическая часть — NIC-FPLG, двухтактный линейный двигатель без коленчатого вала:** два
поршня на одном штоке с трубчатым линейным генератором в центре, работающий в механическом
резонансе, а не на регулируемых оборотах. ~3 kW механической мощности, 1–1,5 kW электрической;
**спаренный в противофазе**, он гасит ~88 % собственной вибрации.

→ **[Project-NIC/NIC-BumbleBee](https://github.com/Project-NIC/NIC-BumbleBee)** — 0.5, концепция

<br>

---

# NIC-Strelka

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Strelka.jpg" width="300" alt="Strelka"/></p>

**Движение животного для ветеринарного осмотра** — маленькие блоки на ногах, туловище и голове
собаки, лошади или коровы записывают, как животное движется, все по одному общему времени: вживую
на телефоне или компьютере, вся запись потом. Замена дешёвым наборам датчиков, которые продают
сегодня, по их цене или ниже и в любом случае лучше; а в порядке опыта — и вибрация на машинах.

→ **[Project-NIC/NIC-Strelka](https://github.com/Project-NIC/NIC-Strelka)** — 0.9, концепция: весь проект на бумаге, платы описаны для рисования, прошивка собрана, запись в формате MUF, основа приложения с шестью меню, ничего ещё не запускалось; ждёт плат, на которых запустится, нарисованные платы придут после 0.9

<details>
<summary><b>Части</b> — блоки, командир, корпуса и кейс, стыковка, приложение</summary>

| часть | что это |
|---|---|
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/belka.jpg" width="90"/><br/>**Belka** | блок на животном, с датчиком и картой, в наборе от 1 до 32, на Materinka, базовой плате, ядро которой общее для всех блоков. Ugoljok, для сильных ударов на копыте, описан, но не делается: кому он нужен, тот его соберёт |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/zvjozdocka.jpg" width="90"/><br/>**Zvjozdočka** | Belka для промышленности, с сырыми данными до 32 кГц: для машин в цехе, отдельный набор со своим Povodok |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/kryska.jpg" width="90"/><br/>**Kryska** | маленькая Belka, для мелких животных и обычных осмотров: модуль Fanstel BM20M, память на плате, прочная в базовом исполнении |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/povodok.jpg" width="90"/><br/>**Povodok** | командир набора, от одного до четырёх в наборе: своя Materinka с модулем Fanstel WM02C20C, Wi-Fi на 5 ГГц, без датчика и карты; даёт набору время и передаёт то, что он измеряет, на телефон или компьютер по USB или Wi-Fi |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/korabl.jpg" width="90"/><br/>**Korabl** | корпус блока, у каждого своего размера: герметичный корпус, окошко для светодиода, крепление |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/semjorka.jpg" width="90"/><br/>**Semjorka** | кейс, в котором носят весь набор |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/koroljov.jpg" width="90"/><br/>**Koroljov** | строитель: блок и набор как конструкция — коробки Korabl, блок на теле, Stykovka и Semjorka |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/stykovka.jpg" width="90"/><br/>**Stykovka** | часть оборудования: пятиконтактный магнитный разъём, на кабеле или на станции для всего набора с USB-хабом; служит только для зарядки и USB к компьютеру, который копирует все блоки разом |
| <img src="https://github.com/Project-NIC/NIC-Strelka/raw/main/pictures/pusinka.jpg" width="90"/><br/>**Pušinka** | приложение на телефоне или компьютере, его основа на Flutter с шестью меню: один код для Android, iPhone, Windows, macOS и Linux |

</details>

<details>
<summary><b>Что внутри Belka</b> — модули и детали</summary>

- модуль Fanstel BM20F: процессор и радио Nordic nRF54LM20A, собственное радио набора на 2,4 ГГц, антенна на печатной плате
- датчик движения на одних площадках: ST LSM6DSV16X, ±16 g и ±4 000 °/с, в Belka; ST LSM6DSV320X, ±16 g и второй канал до ±320 g, в Ugoljok для копыта; TDK ICM-42686-P, ±32 g и ±4 000 °/с, в Zvjozdočka для сырых данных до 32 кГц
- собственная карта microSD пользователя в слоте с защёлкой, для всей записи
- элемент LiFePO4 LTOPOW LFP103042, 3,2 В, 720 мА·ч
- PMIC Nordic nPM1300: зарядка, выключение отключением элемента (ship mode), измерение элемента для счётчика заряда Nordic, драйверы светодиода
- два стабилизатора TI TPS7A2030 на 3,0 В
- пятиконтактный магнитный разъём для зарядки и USB, подключённый симметрично, так что встаёт любой стороной, с защитой входа
- два датчика Холла TI DRV5032: блок управляется приложенным магнитом вместо кнопок, чтобы корпус оставался водонепроницаемым
- двухцветный светодиод, который зажигает и сам PMIC

</details>

<br>

---

# NIC-CrazyIvan

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-CrazyIvan.jpg" width="300" alt="Crazy Ivan"/></p>

**Нейрокостюм** — до 596 электродов и 108 датчиков движения, 64 из них в перчатках и носках, на
костюме из частей: рукав, штанина, торс, повязка. Собственные сигналы мышц и движение тела идут в компьютер в
рюкзаке, Radxa ROCK 5T со своим NPU или с одним или двумя ИИ-ускорителями Hailo-10H, и
всё тело становится контроллером для компьютера или игры. А ещё помощь в реабилитации: врач
видит, какая мышца работает и насколько сильно.

→ **[Project-NIC/NIC-Crazy_Ivan](https://github.com/Project-NIC/NIC-Crazy_Ivan)** — 0.65, концепция: два ADS1298 на каждом модуле, до 288 каналов, и LSM6DSV16X на такте костюма, полиимидные ленты, экранированные с обеих сторон, блоки залиты гелем на сбруе и разъёмы только для сборки, преобразователи Mamka на 1 МГц, Mrazík — блок охлаждения, повязка Nataša с медвежатами; всё ещё на бумаге, ничего ещё не построено;
README по-русски, остальные страницы по-английски

<details>
<summary><b>Части и все имена</b> — костюм, голова, семья в рюкзаке, помощники</summary>

| часть | что это |
|---|---|
| [**Rubaška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/rubaska) | рубашка: сам костюм, части с измерительными модулями, Ребята, перчатка Vešč и носок Kurja nožka, электроды |
| ↳ [**Kaščej**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | Кощей Бессмертный: сбруя, облегающий комбинезон с лентами и модулями, его полощут в чистой воде |
| ↳ [**Strejda Al**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/CONSTRUCTION.md#harness-and-washing) | дядя Эл, в честь Big Gay Al из «Южного парка»: тесный компрессионный комбинезон поверх Кощея, прижимает электроды к телу |
| ↳ [**Rebjata**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | ребята: измерительные модули, собственные дети Mamka, каждый из них Rebjonok; два ADS1298, 16 каналов ЭМГ и датчики движения |
| ↳ [**Staršaja**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#sensing-module) | старшая: главный процессор каждого измерительного блока, STM32H523 |
| ↳ [**Bratiški**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | братишки: помощники Staršaja на плате перчатки и носка, сейчас переключатели, по очереди подающие ей зоны датчиков движения |
| ↳ [**Vešč**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-glove) | Вещь, рука семейки Аддамс: перчатка, одна плата на тыльной стороне кисти, 16 электродов и до 24 датчиков движения |
| ↳ [**Kurja nožka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/rubaska/HARDWARE.md#the-sock) | носок: плата перчатки для стопы, для босой ноги или тапочек |
| [**Bogatyr**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bogatyr) | богатырь: правила, количества и датчики движения на теле; места электродов ждут совета специалистов |
| [**Nataša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/natasa) | повязка: радары, камеры, свет, два микрофона, динамики, вибрация и кнопки |
| [**Mamka**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/mamka) | мама, базовая плата: такт всего костюма, Ethernet к компьютеру, драйверы линий и питание костюма |
| ↳ [**Chodiki**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#clock) | ходики, часы с гирями: единый такт, по которому снимает весь костюм |
| ↳ [**Pupovina**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#links-between-boards) | пуповина: восемь линий от Mamka, обычно по одной на часть костюма, с питанием, тактом и данными |
| ↳ [**Kormilica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/mamka/HARDWARE.md#mamkas-own-supply) | кормилица: питание костюма на Mamka, преобразователи линий, которые кормят её детей |
| [**Baťa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/bata) | батя, компьютер в рюкзаке: Radxa ROCK 5T, с Umnica, Hailo-10H, или только со своим NPU |
| ↳ [**Umnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#umnica) | умница: Hailo-10H, учёная дочь, которая думает за батю |
| ↳ [**Borovičok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#borovičok) | Старичок-Боровичок, муж Babuška: компьютер Б, приложения и очки |
| ↳ [**Ďaďa Sem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/HARDWARE.md#ďaďa-sem) | дядя Сэм, живёт на чердаке и всё видит: камеры |
| ↳ [**Storož**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#storož) | сторож, наш Трон: когда ломается что-то роковое, останавливает семейство и говорит почему |
| ↳ [**Budilnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/bata/SOFTWARE.md#budilnik) | будильник: фразой в наушниках будит того, кто оставил костюм в покое, а если никто не отзовётся, укладывает дом спать |
| ↳ **Nastěnka** | добрая падчерица из «Морозко»: главная программа |
| ↳ **Macecha** | её мачеха: строгая корректирующая программа, которая ничего не пропустит |
| ↳ [**Perevodčica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/SOFTWARE.md#output) | переводчица: преобразователи выхода для Unreal, Unity, VRChat, лаборатории или робота |
| [**Terem**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/terem) | терем: плата в двух слотах M.2 у ROCK 5T, два его Hailo-10H, каждый со своим источником |
| [**Babuška**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/babuska) | бабушка: батарея и её BMS, рюкзак с жёстким корпусом |
| ↳ [**Ključnica**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/HARDWARE.md#the-bms) | ключница: BMS, решает, что входит в кладовую Babuška и что выходит; её кнопка включает и выключает костюм |
| ↳ **Kommunalka** | коммуналка: рюкзак, где живёт вся семья и делит одну кухню |
| ↳ [**Mrazík**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/babuska/CONSTRUCTION.md#mrazík) | Морозко: алюминиевый блок охлаждения вокруг компьютера и Mamka, пока плоский |
| [**Porjadok**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/porjadok) | порядок: что действует для каждого модуля, процессор, прошивка и связи |
| ↳ [**Pitanije**](https://github.com/Project-NIC/NIC-Crazy_Ivan/blob/main/porjadok/HARDWARE.md#power) | питание, и еда, и электропитание: питание костюма от Babuška до каждого модуля, с предохранителями и защитами |
| [**Soňa**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/sona) | помощница для глухих: всё время слушает и вибрацией сообщает, что происходит вокруг |
| [**Míša**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/misa) | помощник, сторож: радары и камеры следят за препятствиями и предупреждают через наушники и повязку |
| [**Taťána**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/tatana) | помощница: печатает, что ей диктуют, и читает текст вслух, книги тоже |
| [**Nikita**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/nikita) | помощник: такт музыки как вибрация |
| [**Pomoščnik**](https://github.com/Project-NIC/NIC-Crazy_Ivan/tree/main/pomoscnik) | помощник: смотрит на деталь, читает её маркировку и находит её, с очками и камерами |

</details>

<br>

---

# NIC-Sluchalo

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Sluchalo.jpg" width="300" alt="Sluchalo"/></p>

**Что в стене — по тени, которую отбрасывает сквозь неё Wi-Fi** — ручная головка с одиннадцатью
приёмниками Wi-Fi поворачивается на стержне, прижатом к одной стороне стены, маленькая коробка с
другой стороны передаёт. Кабель, труба или стальной профиль между ними ослабляют поле, и головка
показывает, где. Каждый приёмник работает от своего кварца: изображение рисуется только по
амплитудам. Все настройки и все сырые данные остаются открытыми для того, кто с ней работает.

**И Netopýr с Datel** — на той же основе, **Báze** (процессорный модуль Forlinx FET3576J-C, один
Li-pol элемент, 7" дисплей, камера и тепловизор, порт для головок): акустическая камера, головка
которой, **Ucho**, несёт 64 микрофона на «винте» диаметром 18 см, их сырые биты идут в Báze, и
показывает, где утекает газ под давлением или изнашивается подшипник, пятном поверх изображения
камеры, а по простукиванию Datel — какое место поверхности звучит пусто.

**И Ariadné**, чья нить указывает путь, — три искателя в одной головке на Báze, которую держат как
трассоискатель, её конец — **Klubok**, волшебный клубок: нить, то есть кабель, прослеживаемый по
сигналу на нём, от сети или от любого уже подключённого трассоискателя; соединение или кабель,
который искрит; и тепло — **Gradusnik**, камера и тепловизор Báze с наложенными изображениями.
**И Jezevec** — металл в земле, в полу и в стене, железо отличается от меди, кольцом **Tlapa**.
Рядом с ними **Iljič**, напряжение и ток для любой головки; **Malčik**, ручной Iljič; и **Popov**,
передатчик Iskra в провод.

→ **[Project-NIC/NIC-Sluchalo](https://github.com/Project-NIC/NIC-Sluchalo)** — 0.6, концепция: Báze, главная плата, к которой подключается каждый прибор, со списком соединений и всеми часами; требования Rys, её грубо рассчитанная физика и детали; головка Netopýr — Ucho — со списком соединений и «винтом»; требования и принципы Ariadné и Jezevec; Iljič, Malčik и Popov решены на бумаге; пока ничего не построено и не измерено; дальше — опыты у настоящей стены и на утечке, которые это решат

<details>
<summary><b>Части</b> — искра, фонарь, колхоз и остальное</summary>

| часть | что это |
|---|---|
| **Iskra** | искра: передатчик за стеной, две скрещённые антенны, передающие по очереди |
| **Rys** | рысь, которая видит сквозь стены: прибор, приложенный к стене, — Valenki и Kolchoz |
| **Valenki** | валенки: шасси — **Nožka**, «ножка», стержень, на котором вращается головка, и рукоятка |
| **Kolchoz** | колхоз: головка — всё, что вращается |
| **Brigáda** | бригада: девять приёмников в ряд, **Mužíci**, мужики, у каждого своя антенна — **Kosa**, коса |
| **Předseda** | председатель (по-чешски): скрещённая пара на конце ряда с **Serp** и **Molot**, серпом и молотом, единственными передатчиками в головке |
| **Gensek** | генсек: один процессор над всем — FET3576J-C в Báze (Rockchip RK3576J) |
| **Iljič** | лампочка Ильича: напряжение и ток, блок для любой головки |
| **Pravda**, **Matjugalnik** | «Правда» и матюгальник: дисплей и звук |
| **Levša** | Левша Лескова: конструкция |
| **Báze** | база (по-чешски): основная плата, к которой подключается каждый прибор, — Gensek, питание, дисплей, **Gradusnik** (камера и тепловизор с наложенными изображениями), кнопки и порт для головок |
| **Netopýr**, **Datel** | нетопырь и дятел: акустическая камера для утечек газа, её головка **Ucho**, ухо, и её простукивание пустот |
| **Ariadné**, **Klubok** | нить Ариадны и волшебный клубок, что указывает путь: нить, искрение и тепло в одной головке, тепло — **Gradusnik**, градусник |
| **Jezevec**, **Tlapa** | барсук и его лапа (по-чешски): металл в земле, в полу и в стене |
| **Malčik** | мальчик: ручной Iljič, единственный самостоятельный прибор |
| **Popov** | Александр Попов, русский изобретатель радио: передатчик Iskra в провод |

</details>

<br>

---

# NIC-Tiros

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Tiros.jpg" width="300" alt="Tiros"/></p>

**Бортовой самописец, который находится сам** — узкая плата для модели ракеты, самолёта или
дрона: ускорение до ±320 g, вращение, магнитное поле, давление, температура и влажность воздуха —
всё на полной частоте в собственную память; в полёте живая картинка по LoRa, после посадки
координаты — пока приёмник на земле не приведёт к блоку, последние метры по одному сигналу, как
охота на лис. Обычные детали, за малую долю цены покупных трекеров. Ничем не управляет.

→ **[Project-NIC/NIC-Tiros](https://github.com/Project-NIC/NIC-Tiros)** — 0.9, концепция: требования, принцип, расчёты и детали готовы, антенны выбраны; радиокадры, настройки, журнал загрузок, состояния прошивки, страница приёмника и его плата согласованы, прошивка написана, проверена на компьютере и собрана для плат, обновление устройства по SMP в том числе; ждёт плат, на которых запустится, нарисованные платы придут после 0.9

<details>
<summary><b>Части</b> — обезьянки, ракетчик, капсулы</summary>

| часть | что это |
|---|---|
| **Able** | большой блок, для самолёта или дрона — в честь макаки-резуса, слетавшей на ракете «Юпитер» в 1959 году и вернувшейся живой |
| **Baker** | малый блок, для ракеты — в честь беличьей обезьянки, спутницы Able в том же полёте |
| **Ham** | приёмник на земле и искатель — в честь шимпанзе с «Меркурий-Редстоун-2», 1961 |
| **Goddard** | конструкция, платы — в честь Роберта Годдарда, первая ракета на жидком топливе, 1926 |
| **Hamilton** | прошивка — в честь Маргарет Гамильтон, руководившей бортовым ПО «Аполлона» |
| **Mercury**, **Gemini** | корпуса Baker и Able, одноместный и двухместный — рекомендация сборщику, а не готовый чертёж |

</details>

<br>

---

# NIC-Agni

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-Agni.jpg" width="300" alt="Agni"/></p>

**Комнатный термостат, в котором никто не копается** — небольшая коробка на стене, на двух
батарейках АА на годы: держит в помещении температуру по недельной программе, переключая вход котла,
до 230 В переменного тока; настраивается кнопками на нём, со страницы в телефоне по Bluetooth LE или
по кабелю USB паролем, который никогда не передаётся по воздуху, или из местной сети Zigbee или
Thread без облака. С завода кнопкам разрешено всё; заблокировать их может только телефон или шлюз, и
никакой код их не разблокирует; извлечение батареек или вскрытие коробки никогда не оставляют
отопление включённым.

→ **[Project-NIC/NIC-Agni](https://github.com/Project-NIC/NIC-Agni)** — 0.9, концепция: требования, принцип и детали выбраны, плата записана как цепи для рисования, прошивка написана для Fanstel BM20E и компилируется, страница для телефона написана и проверена на компьютере с прошивкой; плата не нарисована, ни одно устройство не построено, ни прошивка, ни страница ни на одном не запускались

<details>
<summary><b>Части</b> — устройство на стене, страница в телефоне, шлюз</summary>

| часть | что это |
|---|---|
| **устройство** | коробка на стене: процессор и радио в одном модуле, Fanstel BM20E с Nordic nRF54LM20A; дисплей, датчик, бистабильное реле с переключающим контактом до 230 В переменного тока, пять кнопок крестом, в центре Menu, и шестая, функциональная, если установлена |
| **страница** | веб-страница в Chrome или Edge на телефоне, установленная как приложение, которая настраивает устройство по Bluetooth LE или по кабелю USB с компьютера или с телефона на Android, по которому приносит и новую прошивку |
| **шлюз** | по желанию: шлюз Zigbee на местном компьютере или контроллер Matter с пограничным маршрутизатором Thread, или приёмник Bluetooth; устройство сообщает данные каждому из них, настройки получает от шлюза Zigbee или Matter, а программу Z — только от шлюза Zigbee |

</details>

<br>

---

# NIC-VZV

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-VZV.jpg" width="300" alt="VZV"/></p>

**Маленький автономный вилочный погрузчик, который собирает банки** — сам находит их, ездит по
линиям поля и возит домой по две. Один робот, один размер, три версии с разной ценой; и к ним самая
дешёвая, Dirt Cheap, которая банки только толкает. Создаётся для соревнования Ketchup House на Дне
робототехники в Праге.

→ **[Project-NIC/NIC-VZV](https://github.com/Project-NIC/NIC-VZV)** — 0.1, концепция: механика смоделирована, схема платы разработана, программы описаны, матч просчитан на ПК; ничего не построено и не измерено

<details>
<summary><b>Версии и части</b> — Dirt Cheap, дешёвая, средняя, дорогая</summary>

| часть | что это |
|---|---|
| [**Dirt Cheap**](https://github.com/Project-NIC/NIC-VZV/tree/main/cheapest) | самая дешёвая версия, отдельный маленький робот с Arduino Nano и готовыми модулями; подъёмника у него нет, он толкает банки домой ряд за рядом |
| [**дешёвая**](https://github.com/Project-NIC/NIC-VZV/tree/main/cheap) | робот с 16 дальномерами; решает процессор на плате |
| [**средняя**](https://github.com/Project-NIC/NIC-VZV/tree/main/middle) | робот с восемью лазерами по 64 зоны; решает процессор на плате |
| [**дорогая**](https://github.com/Project-NIC/NIC-VZV/blob/main/PRINCIPLE.md#what-the-expensive-one-sees) | робот с четырьмя камерами; решает компьютер ROCK 5T |
| [**плата**](https://github.com/Project-NIC/NIC-VZV/tree/main/board) | одинаковая во всех трёх погрузчиках, с STM32H562: читает линии, управляет моторами, следит за батареей и роботом |
| **подъёмник** | винт, вилы и две планки, которые берут банку под верхний ободок; поднимает, а не сжимает |
| **батарея** | два элемента LiFePO4; стоят сзади и уравновешивают банки |

</details>

<br>

---

# NIC-SDK

<p align="center"><img src="https://github.com/Project-NIC/.github/raw/main/profile/NIC-SDK.jpg" width="300" alt="SDK"/></p>

**Общие библиотеки, форматы и инструменты Project-NIC** — один дом для того, чем пользуются
несколько проектов: написано один раз, каждый проект закрепляет свою версию. Первым — **MUF**,
формат записи: блоки размером с сектор, каждый со своим CRC; потоки со своей частотой; каждое
значение описано в самом файле.

→ **[Project-NIC/NIC-SDK](https://github.com/Project-NIC/NIC-SDK)** — 0.5.4, концепция: ядро MUF, запись и чтение на C и на Python, совпадающие байт в байт; экспорт в GPX; MLF и NRC, их ядра на C и на Python; MUF и MLF в miniSEED и IAGA-2002; измерительный инструмент NRC; журнал загрузки, одна запись для каждого устройства; модули для устройства на Nordic nRF54 и nPM1300 — PMIC, светодиод, указатель заряда и проверка VBUS; другие экспорты и просмотр — впереди

<details>
<summary><b>Части</b></summary>

| часть | что это |
|---|---|
| **MUF** | Matroshka Universal File — формат записи, первым его пишет NIC-Tiros |
| [**MLF**](https://github.com/Project-NIC/NIC-SDK/blob/main/MLF.md) | Matroshka Log File — динамический контейнер рядом с MUF: записи любой длины, кодек на каждый сегмент |
| [**NRC**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRC.md) | NIC Rice Codec — целочисленные ряды без потерь в один битовый поток, без таблицы |
| [**Журнал загрузки**](https://github.com/Project-NIC/NIC-SDK/blob/main/BOOTLOG.md) | одна запись 64 Б на каждый запуск каждого устройства, последние 64 сохраняются при отключении питания; читается как один и тот же текст, запуск — строка |
| [**Модули nRF**](https://github.com/Project-NIC/NIC-SDK/blob/main/NRF.md) | PMIC, двухцветный светодиод и указатель заряда батареи для устройства на Nordic nRF54 и nPM1300; проверка VBUS для его MCUboot |

</details>

<br>

---

# ★ N.I.C. ★
## NIC — Native Intellect Community

---

## Что такое NIC?

NIC — для людей, которые:

- Используют простые и проверенные принципы
- Готовы тестировать и создавать
- Работают со стандартизированным оборудованием и средой
- Не нуждаются в раздутых решениях чтобы доказать, что что-то умеют

NIC — это революционное движение всех товарищей, которых не устраивает сегодняшний переоценённый и излишне усложнённый мир.

*«Сила в простоте.»*

---
[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](https://opensource.org/licenses/MIT)

Vive la résistance ! ✊
