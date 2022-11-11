# Introduzione

Il software viene regolarmente aggiornato e ampliato. È stato previsto un meccanismo di aggiornamento per caricare sul proprio dispositivo gli ampliamenti e le correzioni di errori più recenti. Gli aggiornamenti sono acquistabili via Internet o tramite scheda SD. Per l’aggiornamento tramite Internet occorre disporre di una scheda SD sulla quale salvare temporaneamente i dati scaricati. La scheda SD deve avere almeno 20 MB di spazio libero.

> Vedere anche [Rete](Manuale-configurazione-rete) e [Connessione alla rete](Manuale-Connessione-alla-rete)

> Vedere anche [Schede SD](APPENDICE-Schede-SD) in appendice per maggiori informazioni sulle caratteristiche della scheda di memoria e sulla preparazione.

> **Raccomandiamo espressamente di adottare sempre gli ultimi aggiornamenti.** 

> L’aggiornamento, secondo le dimensioni, potrebbe durare da pochi minuti a circa mezz’ora. Gli aggiornamenti che durano più di alcuni minuti sono provvisti di una nota [Versioni](Versioni).

> L’aggiornamento riconosce in base alla versione attuale a quale versione aggiornare. Se non è stato effettuato un aggiornamento per molto tempo, potrebbe essere necessario effettuare più aggiornamenti. In questo caso occorre ripetere il processo di aggiornamento. Al link [Versioni](Versioni) sono elencati tutti gli aggiornamenti disponibili.

## Come avvengono le notifiche di nuovi aggiornamenti?
* È possibile verificare se esistono nuovi aggiornamenti tramite **Korrostop**. 
* Se esistono nuove versioni, sul touchscreen di **E.KO IONISER** viene visualizzata una nota.
* Sul sito web [**easymetal**](https://www.easymetal.com/it.html) e su [GitHub](https://github.com/easymetal/Korrostop4.0-IT/) al link [Versioni](Versioni).
* Naturalmente, anche i **rivenditori** vengono notificati in merito ai nuovi aggiornamenti.

## Come funziona un aggiornamento

Esistono 2 possibilità:

### tramite Internet
* Inserire la scheda SD per il salvataggio temporaneo dei dati
* Collegarsi alla rete (Internet o rete locale - tramite il reparto IT della propria azienda) 
  * Configurare STA/LAN per accedere al server sul quale si trova l’aggiornamento
* Quindi scaricare i dati sulla scheda SD e installare
* Installare
* Dopo l’aggiornamento, i dati vengono automaticamente eliminati dalla scheda SD.
* Il sistema effettua un nuovo avvio per 2 volte

### tramite scheda SD - senza Internet

* Preparare la scheda SD 
  * Formattare/suddividere la scheda SD
  * Scaricare l’aggiornamento da Internet, decomprimerlo e copiarlo sulla scheda SD
* Il dispositivo di misurazione non deve essere collegato ad altri dispositivi tramite USB durante il processo di aggiornamento.
* Installare
* Dopo l’aggiornamento, i dati vengono automaticamente eliminati dalla scheda SD. 
* Il sistema effettua un nuovo avvio per 2 volte

# Guida per l’utente

## Situazione di partenza

![Immagine](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2010%20-%20github.png)
* 1 - Schermata precedente
* 2 - Impostazione per il server di aggiornamento specifici dell’azienda e il percorso d’accesso WEB (solo dopo autorizzazione e messa a disposizione da parte del reparto IT della propria azienda)
* 3 - Salvare le impostazioni indicate sopra
* 4 - Informazioni sulla versione attualmente installata
* 5 - Avviare la ricerca di aggiornamenti sulla scheda SD e Internet.

## Ricerca di aggiornamenti e aggiornamento trovato

Dopo la selezione di `5 - Avviare la ricerca di aggiornamenti sulla scheda SD e Internet.` viene visualizzato quanto segue:

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgUpdate1_small.jpg)
* 1 - Schermata precedente
* 2 - Nessun aggiornamento sulla scheda SD
* 3 - Versione SYS202002 pronta da scaricare da Internet
* 4 - Avviare il download

Dopo `4 - Avviare il download` viene visualizzato il seguente messaggio: Attendere fino al termine del download.

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgUpdateA_small.jpg)

## Download dei dati terminato

Ora il sistema è pronto per l’installazione:

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgUpdate2_small.jpg)
* 1 - L’aggiornamento sulla scheda SD è SYS202002
* 2 - L’aggiornamento su Internet è SYS202002
* 3 - Iniziare l’installazione

Dopo `3 - Iniziare l’installazione` viene visualizzata la seguente immagine (simile alla schermata di boot, ma con altre informazioni):

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgUpdate3_small.jpg)

Alla fine segue la normale schermata di boot. 
### L’installazione è ora terminata!

## Esempio di possibili problemi

Se non esiste un aggiornamento sulla scheda SD e il dispositivo non è connesso a Internet, viene visualizzata la schermata seguente:

![Immagine](https://github.com/easymetal/Korrostop4.0-IT/blob/master/Images/pgUpdate_small.jpg)
* 1 - Informazione che non esiste un aggiornamento sulla scheda SD
* 2 - Informazione che non è stato possibile accedere a un server per l’aggiornamento
* 3 - Altre informazioni ...

In questo modo vengono visualizzati eventuali problemi.