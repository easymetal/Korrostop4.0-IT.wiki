Qui sono contenute informazioni sulla configurazione dei parametri, tuttavia non sulla struttura di base della rete. Queste informazioni sono disponibili ai link [Connessione alla rete](Manuale-Connessione-alla-rete), [Web Server](Manuale-Web-Server) e [Rest Server](Manuale-Rest-Server).

La connessione alla rete offre i seguenti vantaggi:
* Gestione dei dispositivi e dei dati di misurazione tramite la rete aziendale o Internet. Dash board o automazione dei processi o integrazione nella propria soluzione di business ...
* Sincronizzazione automatica ed estremamente precisa di ora e data
* Installazione di aggiornamenti direttamente da Internet

> Attenzione: le configurazioni di rete devono essere eseguite sempre e soltanto dopo aver consultato il reparto IT della propria azienda o l’amministratore della rete.

![Immagine](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2012%20-%20github.png)
* 1 - Schermata precedente
* 2 - Attivazione e disattivazione della rete cablata (LAN)
* 3 - Dettagli sulla configurazione LAN
* 4 - Attivazione e disattivazione della connessione alla rete dell’azienda tramite WLAN (Wi-Fi)
* 5 - Dettagli sulla configurazione Wi-Fi
* 6 - L’attivazione e la disattivazione di Korrostop4.0 fornisce un proprio WLAN (ACCESS POINT)
* 7 - Dettagli sulla configurazione ACCESS POINT
* 8 - Attivazione e disattivazione del server WEB **Korrostop4.0** (mette a disposizione i dati di misurazione come pagina WEB)
* 9 - Attivazione e disattivazione del REST server **Korrostop4.0** (mette a disposizione i dati di misurazione tramite un’interfaccia REST via HTTP)
* 10 - Attivazione e disattivazione di pagine WEB sviluppate autonomamente che si trovano sulla scheda SD (al momento non disponibile)
* 11 - Accessibilità di server WEB e REST Server (solo per IT - Admin)

> Se il server WEB è attivato, anche REST server deve essere attivato.

### Tramite `* 3 - Dettagli sulla configurazione LAN` si passa alla seguente schermata:

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgNetworkLAN_small.jpg)
* 1 - Schermata precedente
* 2 - Nome host (accessibilità di questo dispositivo tramite interfaccia di rete LAN)
* 3 - Se qui è stato indicato un indirizzo IP, viene utilizzato un IP fisso invece di uno dinamico (server DNS). **Vedere anche le note alla fine della pagina!** 
* 4 - Gateway (solo con indirizzo IP fisso)
* 5 - Maschera di rete (solo con indirizzo IP fisso)

### Tramite `* 5 - Dettagli sulla configurazione Wi-Fi` si passa alla seguente schermata:

![Immagine](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20wifi%20-%20github.png)
* 1 - Schermata precedente
* 2 - Nome host (accessibilità di questo dispositivo tramite interfaccia di rete LAN)
* 3 - SSID (nome) della propria WLAN
* 4 - Password della propria WLAN
* 5 - Se qui è stato indicato un indirizzo IP, viene utilizzato un IP fisso invece di uno dinamico (server DNS). **Vedere anche le note alla fine della pagina!** 
* 6 - Gateway (solo con indirizzo IP fisso)
* 7 - Maschera di rete (solo con indirizzo IP fisso)
* 8 - Ricerca automatica di tutte le WLAN accessibili

### Tramite `* 8 - Ricerca automatica di tutte le WLAN` accessibili si passa alla seguente schermata:

![Immagine](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2014%20-%20github.png)
* 1 - Schermata precedente
* 2 - Elenco delle WLAN trovate 
    * 3 - Nome 
    * 4 - Sistema crittografico
    * 5 - Intensità del segnale (ad es. qui: -83 è più lontano e ha un segnale più debole di -64)
* 6 - Fa scorrere l’elenco di una pagina verso l’alto
* 7 - Selezione di una WLAN e ritorno alla schermata precedente (viene rilevato in SSID)
* 8 - Fa scorrere l’elenco di una pagina verso il basso
* 9 - Numero progressivo
* 10 - Numero delle WLAN in questo elenco

### Tramite `* 7 - Dettagli sulla configurazione ACCESS POINT` si passa alla seguente schermata:

![Immagine](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20AP%20-%20github.png)
* 1 - Schermata precedente
* 2 - Nome host (accessibilità di questo dispositivo tramite il proprio ACCESS POINT)
* 3 - SSID (nome) della propria WLAN
* 4 - Password della propria WLAN
* 5 - Sistema crittografico del proprio ACCESS POINT
* 6 - Se qui è stato indicato un indirizzo IP, viene utilizzato un IP fisso invece di uno dinamico (server DNS). **Vedere anche le note alla fine della pagina!** 
* 7 - Gateway (solo con indirizzo IP fisso)
* 8 - Maschera di rete (solo con indirizzo IP fisso)

> **Gli indirizzi IP fissi possono causare disturbi nell’intera rete a tutti i computer. La configurazione di indirizzi IP fissi è consentita esclusivamente su autorizzazione del reparto IT della propria azienda!** Eccezione: il proprio ACCESS POINT è la propria rete.

> Attenzione: se si imposta un **indirizzo IP fisso anche il gateway e la maschera di rete** devono essere modificati.

> **Informazioni su nome dispositivo e nome host**
> 
> Per impostazione di fabbrica viene utilizzato il numero di serie (per IT: indirizzo MAC) preceduto da **KS4_** (lasciando questo campo vuoto). È possibile modificare il nome del dispositivo (ad es. nome della macchina EDM). Questo nome viene utilizzato anche per raggiungere il dispositivo in rete (per IT: hostname). È possibile sovrascrivere il nome per ogni canale di rete.