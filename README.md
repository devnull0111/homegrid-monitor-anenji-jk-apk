# HomeGrid Monitor

**Актуальна версія вже в Google Play: [встановити HomeGrid Monitor](https://play.google.com/store/apps/details?id=com.socmaster.homegrid.monitor&hl=uk&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dapk_repo)**

APK 1.8.1 у цьому репозиторії застарів і більше не оновлюється. Він лишається тут лише як архів.

Застосунок на Android-телефоні чи ТВ-приставці читає інвертор і BMS удома, зберігає історію та відкриває панель у браузері комп’ютера. План Free: один інвертор і одна BMS, без строку дії.

- Сайт: [homegridmonitor.com](https://homegridmonitor.com/)
- Сумісне обладнання: [список](https://homegridmonitor.com/#equipment)
- Інструкції: [homegridmonitor.com/guides](https://homegridmonitor.com/guides/)

---

**The current version is on Google Play: [install HomeGrid Monitor](https://play.google.com/store/apps/details?id=com.socmaster.homegrid.monitor&hl=en&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dapk_repo)**

The 1.8.1 APK in this repository is outdated and no longer updated. It stays here only as an archive.

The app runs on an Android phone or TV box, reads your inverter and BMS at home, keeps the history and opens a dashboard in your computer’s browser. The Free plan covers one inverter and one BMS, with no end date. See the [equipment list](https://homegridmonitor.com/en/#equipment) and the [guides](https://homegridmonitor.com/en/guides/).

# HomeGrid Monitor

![HomeGrid Monitor v1.8](photo/homegrid-monitor-v1.8-banner.png)

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Local dashboard](https://img.shields.io/badge/Dashboard-HTTP%20%2B%20WebSocket-2563eb)
![BMS](https://img.shields.io/badge/BMS-JK%20%7C%20Daly%20%7C%20Felicity%20%7C%20SHBMS-16a34a)
![Remote access](https://img.shields.io/badge/Remote%20access-Cloudflare%20Quick%20Tunnel-f97316)
![Languages](https://img.shields.io/badge/Languages-UA%20%7C%20EN-0f172a)

`HomeGrid Monitor` — Android-застосунок для локального моніторингу інвертора, BMS, сонячної генерації та енергоспоживання. Він перетворює звичайний Android-телефон на постійний локальний хаб: телефон читає телеметрію з обладнання, тримає фоновий сервіс і віддає web-дашборд для телефона, ПК або будь-якого пристрою у вашій мережі.

Проєкт створений для домашніх автономних та гібридних енергосистем, де потрібен практичний моніторинг без окремого Raspberry Pi, ESP-шлюзу, Home Assistant або постійного зовнішнього сервера.

## Що вміє HomeGrid Monitor

- показує стан інвертора, батареї, мережі, навантаження і PV у реальному часі;
- збирає історію, графіки та енергетичні підсумки;
- працює як локальний dashboard на Android-телефоні;
- відкривається з інших пристроїв у LAN через браузер;
- підтримує BMS через BLE/Wi-Fi залежно від моделі;
- має mini Dashboard для швидкого перегляду з телефона;
- керує підтримуваними налаштуваннями інвертора через web-інтерфейс;
- підтримує автоматизації для `secondary output` і нічного тарифу;
- надсилає Telegram-сповіщення про важливі події;
- може відкривати віддалений доступ через Cloudflare Quick Tunnel;
- має українську та англійську локалізацію.

## Для кого цей проєкт

HomeGrid Monitor корисний, якщо ви хочете:

- бачити реальний стан батареї та інвертора без ручної перевірки;
- використовувати старий Android-телефон як постійний енергомонітор;
- мати один dashboard для інвертора, BMS, PV та енергетики;
- контролювати систему локально, без обов'язкової хмари;
- отримувати сповіщення про перегрів, втрату мережі, високі навантаження та інші події;
- автоматизувати допоміжний вихід інвертора за SOC, PV або навантаженням.

## Обговорення та фідбек

- Канал: [t.me/homegridmonitor](https://t.me/homegridmonitor)
- Чат користувачів: [t.me/+xjeVqEiVlwI1MTky](https://t.me/+xjeVqEiVlwI1MTky)

## Підтримка розробки

Проєкт розробляється вручну, і фінансова підтримка допомагає виділяти більше часу на розвиток, тестування обладнання та додавання нових функцій.

- Підтримати: [send.monobank.ua/jar/8vxkAxfVWg](https://send.monobank.ua/jar/8vxkAxfVWg)

## Підтримка

| Категорія | Підтримується |
| --- | --- |
| Інвертори | ANENJI 4.2 kW, ANENJI 6.2 kW, ANENJI 11, Aninerel 4.2 kW, Aninerel 6.2 kW, Aninerel 11 |
| Профілі інвертора | `4.2`, `6`, `11`, `12` |
| BMS | JK BLE, Daly BMS частково, Felicity Wi-Fi BMS, Felicity BLE, SHBMS / Saihang BLE / Anenji |
| Dashboard | повний dashboard, mini Dashboard, сторінки BMS, inverter settings, PV analytics |
| Доступ | Android WebView, LAN browser, Cloudflare Quick Tunnel |
| Сповіщення | Telegram-сповіщення через окремий backend |
| Мови | українська, англійська |
| Android | Android 8.0+ |

Перевірені BMS-моделі:

- `JK-PB2A16S20P (v19)`
- `JK-B1A8S20P (v19)`

Примітка: JK BLE зазвичай допускає лише одне активне підключення одночасно. Якщо відкрита офіційна BMS-апка, `HomeGrid Monitor` може не підключитися.

## Архітектура роботи

1. Android-телефон запускає локальний фоновий сервіс.
2. Сервіс читає інвертор через TCP/UDP по Wi-Fi datalogger.
3. BMS читається через BLE або Wi-Fi-інтеграцію, якщо модель це підтримує.
4. Локальний backend віддає HTTP API, WebSocket і web-дашборд.
5. Dashboard відкривається у самому APK або з браузера в локальній мережі.
6. Для віддаленого доступу можна використовувати Cloudflare Quick Tunnel.
7. Для важливих подій можна підключити Telegram-сповіщення.

## Основні можливості

### Live-моніторинг інвертора

- напруга, струм, частота, потужність, температура;
- стан мережі, навантаження, режими роботи;
- phase/output показники для підтриманих профілів;
- оновлення через WebSocket без ручного refresh.

### BMS-моніторинг

- SOC / SOH;
- заряд, розряд, струм, потужність;
- комірки, дельта, температури;
- балансування, MOS/flags/status;
- графік по комірках батареї;
- BMS-only режим без обов'язкового підключення інвертора.

### Dashboard і mini Dashboard

- повний dashboard з графіками `Power`, `Voltage`, `Current`, `Thermal`, `Cells`, `Energy`;
- mini Dashboard для швидкого контролю з телефона;
- світла і темна теми;
- оновлений UI з навігацією, компактними блоками та кращою адаптацією під мобільний екран.

### PV-аналітика

- окремий розділ PV analytics;
- довга історія сонячної генерації;
- графіки PV-потужності та накопиченої енергії;
- налаштування майданчика;
- модель генерації і прогнозна логіка.

### Автоматизації

- автоматизації для `secondary output`;
- нічний тариф як частина automation-сценаріїв;
- сценарії за SOC, PV-генерацією, навантаженням або комбінованими умовами;
- готові пресети та власні правила;
- журнал виконання і події автоматизацій.

### Telegram-сповіщення

- повідомлення про важливі події прямо в Telegram;
- сповіщення про перегрів, низький заряд, високе навантаження, втрату/повернення мережі;
- повідомлення про виконання або помилки автоматизацій;
- компактні user-facing налаштування.

### Віддалений доступ

- Cloudflare Quick Tunnel для віддаленого доступу до локального dashboard;
- зручно, коли потрібно перевірити систему не з домашньої мережі;
- не потребує ручного port forwarding у типовому сценарії quick tunnel.

### Налаштування інвертора і BMS

- сторінка inverter settings з категоріями;
- читання і запис підтриманих параметрів;
- діагностика налаштувань, snapshot і порівняння змін;
- BMS details зі секціями `Settings`, `Flags`, `Config`;
- FAQ-сторінка прямо в додатку.

### Локальний API

- локальні endpoints для статусу, історії, energy summary, BMS та налаштувань;
- WebSocket для live-оновлень;
- стабільніший Android WebView і локальна API-інфраструктура після останніх оновлень.

## Помітні релізи

### v1.8

Одне з найбільших оновлень проєкту:

- автоматизації для `secondary output` і нічного тарифу;
- Telegram-сповіщення;
- віддалений доступ через Cloudflare Quick Tunnel;
- новий розділ PV-аналітики;
- нові BMS-інтеграції: Felicity Wi-Fi, Felicity BLE, SHBMS / Saihang BLE / Anenji;
- оновлений інтерфейс, світла і темна теми;
- оновлений mini Dashboard;
- покращена телеметрія, історія, енергетичні дані, Android WebView, API і WebSocket;
- ручний вибір геолокації пристрою;
- українська й англійська локалізація нових екранів;
- видалення старих legacy-компонентів, які замінені новим інтерфейсом.

### v1.3

Реліз, сфокусований на стабільності, новому UI та запитах користувачів:

- оновлено setup-екран Android;
- додано refresh статусів і покращено локалізацію;
- додано темну тему для всього додатку;
- додано часткову підтримку Daly BMS;
- додано FAQ-сторінку прямо в додатку;
- додано графік по комірках батареї;
- оптимізовано роботу тільки з BMS без інвертора;
- виправлено помилки та стабілізовано поведінку.

### v1.2

- нічний тариф як automation-сценарій;
- mini Dashboard;
- діагностика налаштувань інвертора;
- розширена підтримка профілів інвертора;
- покращений екран налаштувань інвертора;
- мінімальна PV-підтримка;
- виправлення багів і стабілізація.

## Вміст репозиторію

- `apk/app-release.1.8.1.apk` — поточний APK-артефакт у цьому репозиторії
- `photo/homegrid-monitor-v1.8-banner.png` — банер останнього великого оновлення
- `photo/dashboard-full-v1.8.png` — оновлений повний dashboard
- `photo/mini-dashboard-v1.8.png` — оновлений mini Dashboard
- `photo/pv-analytics-v1.8.png` — PV-аналітика
- `photo/pv-settings-v1.8.png` — налаштування PV-майданчика

README описує актуальний розвиток проєкту до `v1.8`. Поточний APK-файл для встановлення лежить у `apk/app-release.1.8.1.apk`.

## Скріншоти

### Повний dashboard
![Full Dashboard](photo/dashboard-full-v1.8.png)

### Mini Dashboard
![Mini Dashboard](photo/mini-dashboard-v1.8.png)

### PV-аналітика
![PV Analytics](photo/pv-analytics-v1.8.png)

### PV-налаштування
![PV Settings](photo/pv-settings-v1.8.png)

## Швидкий старт

1. Встановіть APK на Android-пристрій.
2. Надайте потрібні дозволи: Bluetooth, Nearby devices, Notifications та інші системні дозволи, які попросить APK.
3. Вкажіть у застосунку:
   - MAC BMS або знайдіть BMS через scan;
   - IP інвертора;
   - локальний IP телефона;
   - TCP/UDP порти інвертора.
4. Натисніть **Start monitoring**.
5. Відкрийте dashboard:
   - на телефоні у вбудованому режимі;
   - або з іншого пристрою в LAN через `http://<IP_телефона>:18899/`.

## Рекомендації по мережі

Для стабільної роботи бажано:

1. Закріпити IP для телефона через DHCP reservation.
2. Закріпити IP для Wi-Fi datalogger інвертора.
3. Тримати телефон та інвертор в одній підмережі.
4. Вимкнути `AP Isolation` / `Client Isolation` на роутері.
5. Вимкнути агресивну економію батареї для застосунку.

Це прибирає типову проблему, коли після перезавантаження роутера або телефона адреси змінюються і зв'язок стає нестабільним.

## Значення за замовчуванням

- локальний dashboard/API: `18899`
- TCP інвертора: `8899`
- UDP інвертора: `58899`

## Типові проблеми

### BMS не підключається

- закрийте офіційну BMS-апку;
- перезапустіть Bluetooth;
- перевірте MAC-адресу;
- переконайтесь, що BMS не зайнята іншим клієнтом.

### Інвертор не відповідає

- перевірте IP і порти;
- перевірте, що телефон та інвертор в одній LAN;
- перевірте, що на роутері немає ізоляції клієнтів.

### Dashboard не відкривається з ПК

- переконайтесь, що сервіс запущено;
- перевірте IP телефона та порт `18899`;
- перевірте firewall, guest Wi-Fi або інші мережеві обмеження.

## Обмеження

- це локальний моніторинг всередині вашої мережі;
- BMS по BLE може бути обмежена одним активним клієнтом;
- при втраті зв'язку dashboard показує останню доступну телеметрію та статус помилки;
- репозиторій містить готовий APK, а не повний вихідний код застосунку.

## Безпека

Рекомендується використовувати застосунок лише у довіреній локальній мережі або через ваш захищений спосіб віддаленого доступу.

## Ліцензія

Окрема open-source ліцензія для цього release-репозиторію не заявлена. Якщо не вказано інше власником проєкту, вважайте матеріали такими, що розповсюджуються на умовах `all rights reserved`.
