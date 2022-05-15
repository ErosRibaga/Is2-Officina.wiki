## Membri: 
 - Eros Ribaga: 209197 ([ErosRibaga](https://github.com/ErosRibaga))
 - Roberto Cobbe: 209237 ([robertocobbe](https://github.com/robertocobbe))
 - Pierre Folgarait: 209801 ([PrNotGood](https://github.com/PrNotGood))

## Project idea
#### Gestionale officina 
Software che permette al proprietario di un’officina e ai suoi dipendenti di organizzare il proprio lavoro.

## Generale
- Organizzazione Repository (Commentare organizzazione del repo, ad es: cartelle principali)
- Strategia di Branching (indicare quale strategia è stata adottata dal team nello sviluppo sw. Evitare “Master only strategy”)
- Product backlog: 

<table>
<thead>
  <tr>
   <td>ID
   </td>
   <td>NAME
   </td>
   <td>USER STORY
   </td>
   <td>HOW TO DEMO
   </td>
   <td>IMPORTANCE
   </td>
   <td>ESTIMATE
   </td>
  </tr>
</thead>
<tbody>
  <tr>
   <td>1
   </td>
   <td>Login - Admin
   </td>
   <td>Come amministratore voglio poter accedere al mio account per poter usare le funzionalità del sito
   </td>
   <td>Dalla pagina iniziale dopo aver inserito i miei dati personali e clickato sul tasto "Login", se le credenziali sono corrette e corrispondono a quelle di un admin, verrò rediretto alla pagina Agenda
   </td>
   <td>160
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>Login - Dipendente
   </td>
   <td>Come dipendente voglio poter accedere al mio account per poter usare le funzionalità del sito
   </td>
   <td>Dalla pagina iniziale dopo aver inserito i miei dati personali e clickato sul tasto "Login", se le credenziali sono corrette e corrispondono a quelle di un dipendente, verrò rediretto alla pagina Agenda
   </td>
   <td>170
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>Log out
   </td>
   <td>Come utente voglio poter effettuare la disconnessione dal mio account per evitare che altre persone lo utilizzino
   </td>
   <td>Dalla pagina "Impostazione utente", clickando il pulsante "Logout", il mio account verrà disconnesso dal dispositivo e verrò rediretto alla pagina iniziale di Login
   </td>
   <td>180
   </td>
   <td>1
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>Sign in
   </td>
   <td>Come amministratore voglio poter creare un account dipendente per accedere alle funzionalità del sito
   </td>
   <td>Dalla pagina "Impostazione utente", clickando il pulsante "Crea utente", disponibile solo per account amministratore, si verrà ricondotti ad una pagina in cui inserire tutti i dati del dipendente che si vuole aggiungere (nome, cognome, codice fiscale etc), a fondo pagina ci sarà un pulsante "Crea utente", che genererà l'utente in questione e ci riporterà alla pagina "Impostazioni Utente"
   </td>
   <td>150
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>Lista dei clienti
   </td>
   <td>Come amministratore voglio visualizzare la lista dei clienti dell'officina per tenerne traccia
   </td>
   <td>Nella pagina "Clienti" verrà mostrata una lista contenente tutti i clienti aggiunti in precedenza da un amministratore
   </td>
   <td>40
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Lista delle auto
   </td>
   <td>Come amministratore voglio avere una lista delle auto per poter controllare quante sono nel garage
   </td>
   <td>Nella pagina "Auto" verrà mostrata una lista contenente tutte le auto aggiunte in precedenza da un amministratore
   </td>
   <td>50
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>Agenda
   </td>
   <td>Come amministratore voglio conoscere quanto tempo servirà per completare le operazioni su ogni auto per poter organizzare meglio il lavoro
   </td>
   <td>Nella pagina "Agenda" verrà mostrato un calendario contenente tutte le operazioni precedentemente pianificate da uno o più amministratori, ogni operazione avrà un colore differente a seconda del dipendente a cui è stata assegnata
   </td>
   <td>10
   </td>
   <td>13
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>Elimina riparazione
   </td>
   <td>Come amministratore voglio poter eliminare una riparazione dalla lista in caso quella riparazione non debba più essere effettuata
   </td>
   <td>Dalla pagina "Le tue riparazioni", con un account amministratore, selezionando un'operazione (clickando su di essa), sarà possibile, clickando il tasto "Elimina operazione", cancellarla dalla lista delle operazioni
   </td>
   <td>90
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>Modifica riparazione
   </td>
   <td>Come amministratore voglio poter modificare un'operazione aggiunta alla lista, in caso abbia sbagliato a scriverne la descrizione o abbia capito male in cosa consisteva la riparazione
   </td>
   <td>Dalla pagina "Le tue riparazioni", se fatto l'accesso con un account admin, selezionando un'operazione (clickando su di essa), sarà possibile, clickando il tasto "Modifica operazione", si verrà ricondotti in un'altra scheda, nella quale saranno presenti tutti i dati dell'operazione in questione e sarà possibile modificarli, una volta terminato, premendo il tasto "Salva modifiche", queste verranno salvate e si verrà riportati alla pagina "Le tue operazioni"
   </td>
   <td>80
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>Aggiunta riparazione
   </td>
   <td>Come amministratore voglio poter aggiungere operazioni da fare alla mia agenda così da poter organizzare il lavoro mio e dei miei dipendenti
   </td>
   <td>Dalla pagina "Le tue riparazioni", se fatto l'accesso con un account admin, clickando il pulsante "Aggiungi Operazione", si verrà ricondotti in un'altra scheda, nella quale saranno presenti dei campi vuoti, da riempire con i dettagli dell'operazione che si vuole aggiungere (macchina, dipendente che prenderà in carico l'operazione, etc), una volta terminato, premendo il tasto "Aggiungi operazione", questa verrà aggiunta e si verrà riportati alla pagina "Le tue operazioni"
   </td>
   <td>30
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>Cronologia riparazioni - admin
   </td>
   <td>Come amministratore voglio poter vedere la cronologia di tutte le operazioni completate sulle auto per poter controllare interventi fatti precedentemente, in caso di controversie
   </td>
   <td>Dalla pagina "Cronologia riparazioni", se fatto l'accesso con un account admin, verremo portati ad una pagina in cui sarà presente una lista di tutte le operazioni fatte con rispettivi dettagli.
   </td>
   <td>140
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>Cronologia riparazioni - dipendente
   </td>
   <td>Come dipendente voglio poter vedere la cronologia delle operazioni completate da me sulle auto per poter controllare interventi fatti precedentemente, nel caso il mio capo mi domandi informazioni a riguardo, o per una mia curiostà personale
   </td>
   <td>Dalla pagina "Cronologia riparazioni", se fatto l'accesso con un account dipendente, sarà possibile visualizzare solo la cronologlia delle proprie operazioni.
   </td>
   <td>145
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>Elimina cliente
   </td>
   <td>Come amministratore voglio poter eliminare un cliente dalla lista in caso, per colpa di qualche scherzo o per una distrazione, abbia inserito una persona inventata
   </td>
   <td>Dalla pagina "Clienti", con un account amministratore, selezionando un cliente (clickando su di esso), sarà possibile, clickando il tasto "Elimina cliente", cancellarlo dalla lista dei clienti
   </td>
   <td>110
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>Modifica cliente
   </td>
   <td>Come amministratore voglio poter modificare un cliente aggiunto alla lista, in caso abbia sbagliato ad inserirne il nome, il cognome, o qualsiasi altro dato
   </td>
   <td>Dalla pagina "Clienti", con un account amministratore, selezionando un cliente (clickando su di esso), clickando il tasto "Modifica cliente", si verrà portati ad un'altra pagina in cui saranno presenti i dettagli del cliente che potremmo andare a modificare, una volta terminato, premendo il tasto "Salva modifiche", queste verrano salvate e si verrà riportati alla pagina "Clienti"
   </td>
   <td>100
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>15
   </td>
   <td>Aggiunta cliente
   </td>
   <td>Come amministratore voglio poter aggiungere persone nella lista dei clienti dell'officina per sapere chi contattare una volta finito l'intervento o in caso di problemi
   </td>
   <td>Dalla pagina "Clienti" o "Aggiungi auto", con un account amministratore, clickando il tasto "Aggiungi cliente", si verrà portati ad un'altra pagina in cui saranno si potranno aggiungere tutti i dettagli di un cliente, una volta terminato, premendo il tasto "Aggiungi Cliente", questo verrà aggiunto e si verrà riportati alla pagina precedente
   </td>
   <td>60
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>16
   </td>
   <td>Lista riparazioni
   </td>
   <td>Come dipendente voglio poter visualizzare le riparazioni che mi sono state fissate, così da poter fare il mio lavoro senza dover chiedere ad altre persone e rallentare l'azienda
   </td>
   <td>Dalla pagina "Agenda", si vedrà una lista di operazioni assegnate al singolo dipendente, con i relativi dettagli, quali tipo di operazione, durata prevista, ora di inizio etc. in un menu a tendina laterale
   </td>
   <td>20
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>17
   </td>
   <td>Modifica auto
   </td>
   <td>Come amministratore voglio poter modificare un'auto aggiunta alla lista in caso abbia sbagliato a scriverne la targa, o qualsiasi altro elemento descrittivo associato ad essa
   </td>
   <td>Dalla pagina "Auto", con un account amministratore, clickando su un'auto, clickando il tasto "Modifica", si verrà portati ad un'altra pagina in cui saranno presenti i dettagli del'auto che potremmo andare a modificare, una volta terminato, premendo il tasto "Salva modifiche", queste verrano salvate e si verrà riportati alla pagina "Auto"
   </td>
   <td>120
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>18
   </td>
   <td>Elimina auto
   </td>
   <td>Come amministratore voglio poter cancellare un'auto dalla lista in caso venga ritirata dall'utente prima che qualsiasi riparazione su di essa venga effettuata
   </td>
   <td>Dalla pagina "Auto", con un account amministratore, clickando su un'auto, sarà possibile, in seguito ad aver clickato il tasto "Elimina" e una riconferma, cancellare l'auto dalla lista
   </td>
   <td>130
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>19
   </td>
   <td>Aggiunta auto
   </td>
   <td>Come amministratore voglio poter aggiungere auto nella lista delle macchine riparate o in riparazione, per tenere traccia di tutte le macchine riparate nell'officina per motivi logistici o in caso di controversie
   </td>
   <td>Nella pagina "Auto" o "Aggiungi operazione", con un account amministratore, clickando il pulsante aggiungi auto, si verrà ricondotti ad un'altra scheda, nella quale sarà possibile inserire tutti i dati riguardanti l'auto da aggiungere (targa, proprietario, etc.). Una volta terminato l'inserimento dei dati, clickando il tasto "Aggiungi auto", quest'ultima verrà creata e inserita nella lista delle auto
   </td>
   <td>70
   </td>
   <td>8
   </td>
  </tr>
</tbody>
</table>

- Definizione di “Done” (riportare la definizione di “done” adottata dal team)

