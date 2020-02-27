# Uso previsto
## Registrazioni
Ad intervalli regolari, tutti i dati di misurazione vengono copiati sulla scheda SD per un’eventuale valutazione oppure distribuiti in rete tramite la connessione dati.

## Aggiornamenti
Per effettuare gli aggiornamenti si deve disporre di una scheda SD. I dati vengono scaricati da Internet e salvati sulla scheda, per poi essere di nuovo eliminati quanto l’aggiornamento è terminato correttamente.

## Siti web personalizzati
L’utente può mettere a disposizione del server WEB integrato anche siti web personalizzati. Questi vengono salvati sulla scheda SD.
> attualmente non possibile

# Schede supportate
* Schede SD **SDSC Micro** 
* Velocità di trasferimento dei dati: 80 MHz
* data-bus modes: 1-bit
* Protocolli: SDIO
* Dimensioni massime: fino a 128 GB (massimo 4G)

> L’inserimento della scheda SD avviene con lo spinotto di connessione rivolto verso destra (in direzione del circuito stampato).

# Uso della scheda SD
## Tramite Korrostop4.0
* È possibile visionare le directory dei dati
* Scrittura di dati di registrazione
* Internamente, la scheda SD viene utilizzata come memoria temporanea per l’aggiornamento
* **Korrostop4.0** usa solo una linea dati per il trasferimento dei dati. Pertanto la velocità è ridotta.

> Sulla scheda SD non vengono salvati dati necessari per il funzionamento. Per motivi di sicurezza, il sistema è stato provvisto di una propria memoria permanente.

## Tramite un computer o un lettore di schede
* La preparazione della scheda all’uso con **Korrostop4.0** deve avvenire al di fuori di **Korrostop4.0**. Vedere i testi seguenti.
* La valutazione dei file di registrazione può avvenire al di fuori di **Korrostop4.0**.

# Partizioni e formattazione
## Requisiti per un funzionamento corretto in **Korrostop4.0**
* Indipendentemente dalla capacità delle schede, **Korrostop4.0** può utilizzare al massimo di 4 GB
* Le schede con una maggiore capacità devono essere suddivise in “partizioni”
* Viene supportata solo una partizione per scheda
* Viene supportato solo il formato di file FAT (non vengono supportati FAT32, NTFS o altro)
* Una scheda supporta fino a 512 file
* Non vengono supportate sottodirectory
* La dimensione massima di un singolo file è di 2 GB

## Azioni per soddisfare i requisiti
* Per le schede con una capacità maggiore di 4 GB o schede con più partizioni (riconoscibili da più caratteri dell’alfabeto per i drive) le partizioni devono essere eliminate e occorre definire un’unica partizione con un massimo di 4 GB
* Questa unica partizione deve essere formattata con FAT (dimensione del settore standard, è possibile una formattazione rapida)
* Le schede SD non hanno una lunga durata e pertanto si consiglia di non utilizzarle per la memorizzazione di dati nel lungo termine.
* Quando le schede “non funzionano”, a volte possono essere “riparate” usando un computer
* I computer in genere sono provvisti di un unico slot per schede standard, nel quale non è possibile inserire schede SD Micro. A tale scopo i rivenditori specializzati offrono adattatori per le schede SD.
* Si consiglia di avere un certo numero di schede SD di riserva. (ad es. in Copertura per compartimento portaoggetti K11)

### Possibilità per l’inizializzazione
* Quasi tutti i sistemi operativi dispongono di strumenti per partizionare e formattare schede SD. Per maggiori informazioni leggere le istruzioni per l’uso del proprio computer/sistema operativo.
* In commercio esistono numerosi strumenti, gratuiti o a pagamento, per semplificare o migliorare tali processi. 
* Inoltre, è possibile anche acquistare formati pronti.
* Queste azioni al momento non vengono supportate da **Korrostop4.0**.

# Schede compatibili e fornitori
> Di norma le schede di tutti i fornitori dovrebbero funzionare (se il loro formato corrisponde a quanto specificato). Tuttavia, talvolta i produttori non osservano completamente le specifiche. Per questo motivo abbiamo testato un certo numero di schede:

* Diverse schede di SanDisk: non abbiamo riscontrato alcun problema.
* Diverse schede di Kingston: non abbiamo riscontrato alcun problema.
* Diverse schede di Transcend microSDHC Class 10: non abbiamo riscontrato alcun problema.

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/SD-Karten_small.jpg)