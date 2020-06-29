# Versioni del software

Versione|Distribuita il|Brevi informazioni|Dalla versione
-|-|-|-
SYS412005|29.06.2020|Hotfix|SYS412004
SYS412004|02.06.2020|Hotfix|SYS412003
SYS412003|28.01.2020|Versione di aggiornamento|SYS412002
SYS412002|28.01.2020|Prima versione distribuita|SYS412001
SYS412001|23.12.2019|La versione iniziale - non è stata distribuita|\-\-\-

# Documentazione delle versioni

Versione|Distribuita il|Modifiche
-|-|-
1.0 |25.01.2020|Prima versione pubblicata

# Informazioni sulla struttura del numero di versione
Vi sono 4 parti diverse, con un numero di versione indipendente dalle altre parti:
### 1. L’intero dispositivo e l’hardware
Al momento la versione attuale è **4.0**, dalla quale deriva anche il nome **Korrostop4.0**. Questo numero di versione viene modificato molto raramente e solo quando anche l’hardware viene modificato. In questo caso Korrostop4.0 non potrà essere aggiornato e occorre acquistare un nuovo dispositivo.

### 2. Il software
Il numero di versione del software inizia con **SYS** per sistema. Al momento la versione attuale è **SYS412002**. A **SYS** segue il numero di versione principale (attualmente 4.1), nel nostro caso **41** (questo numero non è legato alla versione dell’hardware). Segue poi un numero a due cifre che indica l’anno, quindi **20**. Gli ultimi due numeri indicano la versione corrente dell’anno, nel nostro caso **02**.

### 3. Il design dello schermo
La versione dello schermo viene abbreviata in **HMI** (vale a dire **H**uman **M**aschine **I**nterface). La versione attuale è **HMI202001**. **2020** è la data di creazione nell’anno 2020. **01** è la prima versione di quest’anno. Un aggiornamento è possibile e viene eseguito automaticamente nel corso di un aggiornamento del software. Un aggiornamento di questo tipo dura 20-30 minuti in più rispetto ad un aggiornamento senza il software dello schermo.

### 4. La documentazione
La documentazione è provvista solo di un numero di versione principale e un sottonumero di versione. La versione attuale è **1.0**. Ci riserviamo il diritto di non fornire una nuova versione in caso di piccole modifiche, come la correzione di errori di battitura o di formulazioni ai fini di una migliore comprensione, poiché **GitHub** rende chiare tutte le modifiche.


---

## Dettagli su SYS412005
Solved issue: Flow sensor has been calibrated.    
**Duration**: Several minutes depending on your internet connection.

[Precedente](#Versioni-del-software)

---

## Dettagli su SYS412004
Solved issue: At some devices the Screen freezes after several hours.    
**Duration**: Several minutes depending on your internet connection.

[Precedente](#Versioni-del-software)

---

## Dettagli su SYS412003
Solved issues:
1. **General:**
    1. Start problems of network, WEB Server and SNTP Client was solved. At some devices NET/WEB services didn’t start. We adapted the start function.
    1. The device name has to be changed because of problems with some WLAN router. Now only letters, digits and the minus sing are allowed. 
The standard device name has a minus sing instead of an under bar.
Existing device names will be changed automatically. An input validation was added.
    1. The larger/smaller display for the guide values was corrected on various screens. This was changed.
    1. When History was selected as start screen, sometimes no history was displayed.  
    1. Standalone mode: Date and time can now be changed over the GUI as local time (formally UTC was expected)
    1. Now date and time can’t be changed if SNTP Client (= Internet Date Time Service) is active.
    1. Hardware Factory Reset is a new feature. Pressing then Key `K10.3 - Taster für Service Personal` for 10 Seconds will reset the configuration to factory defaults and restart the device. 
    1. At the Setup Screen, 'Language', 'Restart', 'Internals' and 'Info Calibrate' can be selected without login.
    1. The network configuration was changed. WiFi will be switched off, if 'KS40DEMO' is configured. The Console is now activated as default.
1. **Technical changes:**
    1. The internal process for the system time was improved. Interaction between real time clock, internet time synchronisation and the system time is changed.
    1. SD Card handling is improved  (internal technical changes). 
    1. LOG Format for SD CARD’s is changed. Infos for PLC1, PL2 are added. An End Off Record Marker (EOR) terminates the line.
    1. Some memory leaks are closed (EVAL Command, …).
1. **Language:**
    1. At the Login Screen some labels were in German language. This labels are translated to English.
    1. The four main screens are now available in German, English, French and Italy.
    1. Default language is now English (on demand other languages can be configured at the factory process).
1. **WEB Site:**
    1. Layout of WEB Site was adapted to the internal screen layout. A Start page and about page are added.
    1. The pages now have a footer with info’s about the PLC states and the configured E.KO IONISER.
    1. The Flow Information and blinking was added at the WEB pages.
    1. The pages are now optimized for mobile devices.
    1. Now user defined webpages are possible.
    1. WebClip Icon for iPhone ("apple-touch-icon.png") and icon Browsers ("favicon.ico") are added.
    1. Cross Site using for REST services and SVG Images is now possible Response Header `Access-Control-Allow-Origin: *`, `Access-Control-Expose-Headers: *`, `KS40V: SYS412003` and `KS40DIP:... )`. were added.  Now you can use these items in your own WEB Site. Because of the architecture of the System, there is no security issue.
1. **REST Interfaces:**
    1. The SVG Images were improved. You can customize these images over URL parameter and use it in your own project.
    1. SVG images are available even if WEB Server is switched off. This is important for automatization.
1. **Console:**
    1. Console Command REST is new for automatization.
    1. Console Command CMD is new. You can use it for batch file execution with tracing.
    1. Console Command NET is new. Info’s about the network are provided.
    1. Problem long Console Prompt is solved.
    1. Console is  improved: Drive letters, Prompt, are added. File operation for SD Card and internal drive are the same, unused commands are removed, Colors are used and the Console is password protected.
    1. Switching off the Console is now implemented.

**Time for updates**: Several minutes depending on your internet connection.

[Precedente](#all-versions)

---

## Dettagli su SYS412002
Prima versione distribuita. Vedere anche [Tutte le funzioni](Tutte-le-funzioni).     
**Durata**: In genere meno di 3 minuti, in funzione della velocità della connessione Internet.

[Precedente](#Versioni-del-software)

---

## Dettagli su SYS412001
Versione precedente della documentazione. Questa versione non è stata distribuita.

[Precedente](#Versioni-del-software)

---