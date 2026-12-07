# Sysmon Config and Custom Event Viewer Views

![License](https://img.shields.io/github/license/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Sysmon-Config-and-Custom-Event-Viewer-Views)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от конфигурация за **Microsoft Sysmon**, **17 готови Custom Views за Windows Event Viewer** и помощни инструменти за визуализация и анализ на Sysmon логове.

### Структура на хранилището

```text
Sysmon-Config-and-Custom-Event-Viewer-Views/
├── install/
│   ├── cmd.bat
│   └── config.xml
├── other/
│   ├── SysmonBox/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── SysmonShell/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── SysmonView/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── README.md
│   ├── SysmonViewMode.jpg
│   ├── SysmonViewModel.pdf
│   └── SysmonViewModel.svg
├── views/
│   ├── 1.xml
│   ├── 10.xml
│   ├── 17.xml
│   ├── 19.xml
│   ├── 2.xml
│   ├── 23.xml
│   ├── 25.xml
│   ├── 255.xml
│   ├── 26.xml
│   ├── 28.xml
│   ├── 29.xml
│   ├── 3.xml
│   ├── 4.xml
│   ├── 5.xml
│   ├── 6.xml
│   ├── 8.xml
│   └── 9.xml
├── .gitattributes
├── .gitignore
├── CLAUDE.md
├── LICENSE
└── README.md
```

### Какво включва

1. **Sysmon конфигурация и инсталация (`install/`)**
   - `config.xml` — конфигурация със схема `4.50`, базирана на [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) (v74, CC BY 4.0) с две допълнителни промени:
     - Включени са всички хеш алгоритми (`<HashAlgorithms>*</HashAlgorithms>`).
     - Добавени са портове `80` (HTTP) и `443` (HTTPS) към наблюдението на мрежови връзки (Event ID 3).
   - `cmd.bat` — едноредов скрипт за бърза инсталация на 64-битовия Sysmon с приложената конфигурация (след изтегляне на `Sysmon64.exe` от Microsoft Sysinternals).

2. **Персонализирани изгледи за Event Viewer (`views/`)**
   Всички 17 XML изгледа филтрират канала `Microsoft-Windows-Sysmon/Operational` за последните 30 дни:

   | Файл | Име на изгледа | Event ID | Описание |
   | --- | --- | --- | --- |
   | `1.xml` | Process Activity - 1 | 1, 5 | Създаване и приключване на процеси |
   | `2.xml` | File and Registry Changes - 2, 11, 12, 13, 14 | 2, 11, 12, 13, 14 | Промени по времеви печати на файлове, създаване на файлове и промени в регистъра |
   | `3.xml` | Network Activity - 3, 22 | 3, 22 | Мрежови връзки и DNS заявки |
   | `4.xml` | Sysmon Service State Changes - 4 | 4 | Промени в състоянието на Sysmon услугата |
   | `5.xml` | Process terminated - 5 | 5 | Приключили процеси |
   | `6.xml` | Driver and Image Loading - 6, 7 | 6, 7 | Зареждане на драйвери и DLL/изображения |
   | `8.xml` | CreateRemoteThread - 8 | 8 | Откриване на отдалечени нишки (инжектиране на код) |
   | `9.xml` | Raw Disk Access and Clipboard Changes - 9, 15, 24 | 9, 15, 24 | Директен достъп до диск, Alternate Data Streams и промени в клипборда |
   | `10.xml` | Security and Access Events - 10, 16 | 10, 16 | Достъп между процеси и промяна на Sysmon конфигурацията |
   | `17.xml` | Pipe Events - 17, 18 | 17, 18 | Създаване и свързване към Named Pipes |
   | `19.xml` | WMI Activity - 19, 20, 21 | 19, 20, 21 | WMI филтри, консуматори и обвързвания |
   | `23.xml` | FileDelete (File Delete archived) - 23 | 23 | Изтрити файлове с архивиране |
   | `25.xml` | ProcessTampering (Process image change) - 25 | 25 | Манипулация на образ на процес (hollowing / herpaderping) |
   | `26.xml` | FileDeleteDetected (File Delete logged) - 26 | 26 | Регистрирано изтриване на файлове |
   | `28.xml` | FileBlockShredding - 28 | 28 | Блокиране на инструменти за заличаване на файлове (напр. SDelete) |
   | `29.xml` | FileExecutableDetected - 29 | 29 | Откриване на новосъздадени изпълними (PE) файлове |
   | `255.xml` | Sysmon Service Error - 255 | 255 | Грешки в Sysmon услугата |

3. **Допълнителни инструменти (`other/`)**
   Инструменти на трета страна ([Sysmon Tools](other/README.md) от Nader Shallabi):
   - **Sysmon View** — офлайн визуализация на експортирани Sysmon логове (SQLite база `SysmonViewDB`) + диаграми на модела (`SysmonViewModel.pdf` / `.svg` / `SysmonViewMode.jpg`).
   - **Sysmon Shell** — графичен интерфейс за преглед, редактиране и прилагане на Sysmon XML конфигурации и експорт на логове.
   - **Sysmon Box** — CLI инструмент за едновременно събиране на Sysmon логове и мрежов трафик (изисква `tshark`).

### Изисквания

- Windows (64-битов за `Sysmon64.exe` и `cmd.bat`) с **администраторски права** за инсталиране/обновяване на Sysmon.
- **Sysmon 13 или по-нова версия** (изисква се от `config.xml` схема `4.50`), изтеглен от официалната страница на [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).
- Windows Event Viewer (`eventvwr.msc`) за импортиране на изгледите.
- По желание: `tshark` (част от Wireshark) за работа със `SysmonBox`.

### Употреба

#### 1. Инсталиране или обновяване на Sysmon

1. Изтеглете [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) и копирайте `Sysmon64.exe` в папката `install\`.
2. Отворете Command Prompt или PowerShell **като администратор** в `install\` и стартирайте:

```cmd
cd install
cmd.bat
```

Това изпълнява:

```cmd
.\Sysmon64.exe -accepteula -i .\config.xml
```

За обновяване на конфигурацията при вече инсталиран Sysmon:

```cmd
.\Sysmon64.exe -c .\config.xml
```

За деинсталиране на Sysmon:

```cmd
.\Sysmon64.exe -u
```

#### 2. Импортиране на Custom Views в Event Viewer

1. Отворете **Event Viewer** (`eventvwr.msc`).
2. Кликнете с десен бутон върху **Custom Views** → **Import Custom View...**.
3. Изберете желаните `.xml` файлове от папката `views\` (импортират се един по един).
4. Събитията се зареждат от канала `Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`.

#### 3. Офлайн анализ със Sysmon View (по избор)

Разархивирайте `other/SysmonView/64.zip` (или `32.zip`), експортирайте логовете в XML и ги импортирайте в **Sysmon View**:

```cmd
wevtutil query-events "Microsoft-Windows-Sysmon/Operational" /format:xml /e:sysmonview > eventlog.xml
```

### Предупреждения

- **Обем на логовете:** `config.xml` логва DNS заявки (Event ID 22), всички хеш алгоритми (`*`) и връзки към портове `80` и `443`. На натоварени машини това може да генерира голям обем събития — при нужда премахнете или ограничете тези правила.
- **Неактивни правила по подразбиране:** В `config.xml` събития `7`, `9`, `10`, `23`, `24` и `25` са изключени или коментирани, за да не товарят системата. Съответните изгледи в `views\` ще показват данни само след като активирате тези секции в конфигурацията. Събития `26`, `28` и `29` изискват по-нови версии на Sysmon и съответни правила.
- **Чувствителни данни:** Sysmon логовете и базите на Sysmon View (`SysmonViewDB`) съдържат имена на компютри, потребителски акаунти, командни редове, файлови пътища и IP адреси. Не публикувайте експортирани логове или `SysmonViewDB` в публични хранилища.
- **Лицензи на трети страни:**
  - `install/config.xml` е базиран на [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) под лиценз **CC BY 4.0**.
  - Инструментите в `other/` са с авторски права на Nader Shallabi (вижте [other/README.md](other/README.md)).

### Лиценз

Собствените конфигурации, скриптове и Event Viewer изгледи в това хранилище се разпространяват под лиценз [MIT](LICENSE). Файловете на трети страни запазват оригиналните си лицензи.

---

## English

A collection of a customized **Microsoft Sysmon** configuration, **17 ready-to-import Windows Event Viewer Custom Views**, and helper utilities for visualizing and analyzing Sysmon logs.

### Repository Structure

```text
Sysmon-Config-and-Custom-Event-Viewer-Views/
├── install/
│   ├── cmd.bat
│   └── config.xml
├── other/
│   ├── SysmonBox/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── SysmonShell/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── SysmonView/
│   │   ├── 32.zip
│   │   └── 64.zip
│   ├── README.md
│   ├── SysmonViewMode.jpg
│   ├── SysmonViewModel.pdf
│   └── SysmonViewModel.svg
├── views/
│   ├── 1.xml
│   ├── 10.xml
│   ├── 17.xml
│   ├── 19.xml
│   ├── 2.xml
│   ├── 23.xml
│   ├── 25.xml
│   ├── 255.xml
│   ├── 26.xml
│   ├── 28.xml
│   ├── 29.xml
│   ├── 3.xml
│   ├── 4.xml
│   ├── 5.xml
│   ├── 6.xml
│   ├── 8.xml
│   └── 9.xml
├── .gitattributes
├── .gitignore
├── CLAUDE.md
├── LICENSE
└── README.md
```

### What's Included

1. **Sysmon Configuration & Installer (`install/`)**
   - `config.xml` — schema `4.50` configuration based on [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) (v74, CC BY 4.0) with two custom additions:
     - All hash algorithms enabled (`<HashAlgorithms>*</HashAlgorithms>`).
     - Ports `80` (HTTP) and `443` (HTTPS) added to network connection monitoring (Event ID 3).
   - `cmd.bat` — one-line helper script to install 64-bit Sysmon with the bundled configuration (after downloading `Sysmon64.exe` from Microsoft Sysinternals).

2. **Custom Event Viewer Views (`views/`)**
   All 17 XML views query the `Microsoft-Windows-Sysmon/Operational` log for the last 30 days:

   | File | View Name | Event ID | Description |
   | --- | --- | --- | --- |
   | `1.xml` | Process Activity - 1 | 1, 5 | Process creation and termination |
   | `2.xml` | File and Registry Changes - 2, 11, 12, 13, 14 | 2, 11, 12, 13, 14 | File creation time changes, file creation, and registry modifications |
   | `3.xml` | Network Activity - 3, 22 | 3, 22 | Network connections and DNS queries |
   | `4.xml` | Sysmon Service State Changes - 4 | 4 | Sysmon service state changes |
   | `5.xml` | Process terminated - 5 | 5 | Process termination events |
   | `6.xml` | Driver and Image Loading - 6, 7 | 6, 7 | Driver and DLL/image loading |
   | `8.xml` | CreateRemoteThread - 8 | 8 | Remote thread creation (code injection detection) |
   | `9.xml` | Raw Disk Access and Clipboard Changes - 9, 15, 24 | 9, 15, 24 | Raw disk access, Alternate Data Streams, and clipboard changes |
   | `10.xml` | Security and Access Events - 10, 16 | 10, 16 | Inter-process access and Sysmon configuration changes |
   | `17.xml` | Pipe Events - 17, 18 | 17, 18 | Named pipe creation and connections |
   | `19.xml` | WMI Activity - 19, 20, 21 | 19, 20, 21 | WMI event filters, consumers, and bindings |
   | `23.xml` | FileDelete (File Delete archived) - 23 | 23 | Archived file deletions |
   | `25.xml` | ProcessTampering (Process image change) - 25 | 25 | Process hiding techniques (hollowing / herpaderping) |
   | `26.xml` | FileDeleteDetected (File Delete logged) - 26 | 26 | Logged file deletions |
   | `28.xml` | FileBlockShredding - 28 | 28 | Blocked file shredding attempts (e.g., SDelete) |
   | `29.xml` | FileExecutableDetected - 29 | 29 | Creation of new executable (PE) files |
   | `255.xml` | Sysmon Service Error - 255 | 255 | Sysmon service errors |

3. **Additional Utilities (`other/`)**
   Third-party utilities ([Sysmon Tools](other/README.md) by Nader Shallabi):
   - **Sysmon View** — offline visualization of exported Sysmon logs (SQLite `SysmonViewDB`) plus schema diagrams (`SysmonViewModel.pdf` / `.svg` / `SysmonViewMode.jpg`).
   - **Sysmon Shell** — GUI for browsing, editing, and applying Sysmon XML configurations and exporting logs.
   - **Sysmon Box** — CLI utility for capturing Sysmon logs alongside network traffic (requires `tshark`).

### Requirements

- Windows (64-bit for `Sysmon64.exe` and `cmd.bat`) with **Administrator privileges** to install/update Sysmon.
- **Sysmon 13 or higher** (required by `config.xml` schema `4.50`), downloaded from [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).
- Windows Event Viewer (`eventvwr.msc`) for importing the custom views.
- Optional: `tshark` (from Wireshark) if using `SysmonBox`.

### Usage

#### 1. Install or Update Sysmon

1. Download [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) and place `Sysmon64.exe` inside the `install\` folder.
2. Open Command Prompt or PowerShell **as Administrator** in `install\` and run:

```cmd
cd install
cmd.bat
```

This runs:

```cmd
.\Sysmon64.exe -accepteula -i .\config.xml
```

To apply configuration updates to an existing Sysmon installation:

```cmd
.\Sysmon64.exe -c .\config.xml
```

To uninstall Sysmon:

```cmd
.\Sysmon64.exe -u
```

#### 2. Import Custom Views into Event Viewer

1. Open **Event Viewer** (`eventvwr.msc`).
2. Right-click **Custom Views** → **Import Custom View...**.
3. Select the desired `.xml` files from `views\` (import one by one).
4. Events are read from `Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`.

#### 3. Offline Analysis with Sysmon View (Optional)

Extract `other/SysmonView/64.zip` (or `32.zip`), export Sysmon logs to XML, and import the file into **Sysmon View**:

```cmd
wevtutil query-events "Microsoft-Windows-Sysmon/Operational" /format:xml /e:sysmonview > eventlog.xml
```

### Warnings

- **Log volume:** `config.xml` logs DNS queries (Event ID 22), all hash algorithms (`*`), and outbound connections on ports `80` and `443`. On busy endpoints this can generate high event volume—adjust or remove these rules if needed.
- **Disabled sections by default:** Event IDs `7`, `9`, `10`, `23`, `24`, and `25` are disabled or commented out in `config.xml` to limit overhead. Their corresponding views in `views\` will remain empty unless you enable those sections. Event IDs `26`, `28`, and `29` also require newer Sysmon versions and matching rules.
- **Sensitive data:** Sysmon logs and Sysmon View databases (`SysmonViewDB`) contain hostnames, usernames, command lines, file paths, and IP addresses. Never commit exported logs or `SysmonViewDB` files to public repositories.
- **Third-party licenses:**
  - `install/config.xml` is derived from [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) under **CC BY 4.0**.
  - Utilities in `other/` are copyright Nader Shallabi (see [other/README.md](other/README.md)).

### License

Original scripts, customizations, and Event Viewer views in this repository are licensed under the [MIT License](LICENSE). Third-party files remain under their respective licenses.
