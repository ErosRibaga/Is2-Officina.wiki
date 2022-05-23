# Gestore Officina
## Membri: 
 - Eros Ribaga: 209197 ([ErosRibaga](https://github.com/ErosRibaga))
 - Roberto Cobbe: 209237 ([robertocobbe](https://github.com/robertocobbe))
 - Pierre Folgarait: 209801 ([PrNotGood](https://github.com/PrNotGood))

## Project idea
#### Gestionale officina 
Software che permette al proprietario di un’officina e ai suoi dipendenti di organizzare il proprio lavoro.

## Links
**[Apiary](https://officina.docs.apiary.io/)**

## Generale
### Organizzazione Repository 
Cartelle principali:
- app (contiene il codice riguardante l'API) 
  - models (contiene i modelli descritti utilizzando mongoose)
- frontend (contiente il codice riguardante l'UI e la connessione all'API)
  - js
  - css

### Strategia di Branching 
Git Feature Branch Workflow

### Definition of done
- Codice ben commentato
- Codice leggibile, ordinato e formattato correttamente
- Codice che è stato testato per trovare bug, glitch e vulnerabilità (e non mostra la presenza di nessuni di questi)
- Codice visto/revisionato da un’altro membro del gruppo
- Documentazione scritta e revisionata
- Le modifiche effettuate al codice sono accuratamente descritte nel momento del commit su github

### Product backlog: 
<table>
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
   <td>210
   </td>
   <td>1
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>Lista utenti - amministratore
   </td>
   <td>Come aministratore voglio poter visualizzare tutta la lista degli utenti creati nel gestionale, così da poter vedere quante persone lavorano attualmente nell'officina e organizzarle al meglio
   </td>
   <td>Nella pagina "Utenti" verrà mostrata una lista contente tutti gli utenti che sono stati creati nel gestionale
   </td>
   <td>45
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>Elimina utente
   </td>
   <td>Come amministratore voglio poter eliminare il profilo di qualsiasi dipendente, in caso abbia creato l'utente di un dipendente prima che iniziasse a lavorare con noi, ma che poi non si è mai presentato
   </td>
   <td>Dalla pagina "Modifica utente", clickando il pulsante "Elimina utente", una finestra di dialogo comparirà per richiedere la conferma dell'eliminazione, cioè chiedendo di inserire il nome completo del dipendente e clickare "Conferma". Fatto ciò l'utente sarà eliminato e verrò rediretto alla pagina "Utenti"
   </td>
   <td>200
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Modifica utente
   </td>
   <td>Come amministratore voglio poter modificare le informazioni riguardanti il mio profilo o quello dei dipendenti, in caso abbia sbagliato ad inserirne qualcuna
   </td>
   <td>Dalla pagina "Utenti", selezionando un utente (clickando su di esso), e clickando il tasto "Modifica utente", verrò reindirizzato alla pagina "Modifica utente" in cui saranno presenti i dettagli del cliente che potremmo modificare, una volta terminato, premendo il tasto "Salva modifiche", queste verranno salvate e si verrà riportati alla pagina "Utenti"
   </td>
   <td>190
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>Crea utente
   </td>
   <td>Come amministratore voglio poter creare un account dipendente per far accedere i dipendenti alle funzionalità del sito
   </td>
   <td>Dalla pagina "Impostazione utente", clickando il pulsante "Crea utente", disponibile solo per account amministratore, si verrà ricondotti ad una pagina in cui inserire tutti i dati del dipendente che si vuole aggiungere (nome, cognome, codice fiscale etc), a fondo pagina ci sarà un pulsante "Crea utente", che genererà l'utente in questione e ci riporterà alla pagina "Impostazioni Utente"
   </td>
   <td>150
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>Lista dei clienti
   </td>
   <td>Come amministratore voglio visualizzare la lista dei clienti dell'officina per tenerne traccia
   </td>
   <td>Nella pagina "Clienti" verrà mostrata una lista contenente tutti i clienti aggiunti in precedenza da un amministratore
   </td>
   <td>30
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>Lista delle auto
   </td>
   <td>Come amministratore voglio avere una lista delle auto per poter controllare quante sono nel garage
   </td>
   <td>Nella pagina "Auto" verrà mostrata una lista contenente tutte le auto aggiunte in precedenza da un amministratore
   </td>
   <td>40
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>Agenda
   </td>
   <td>Come utente voglio conoscere quanto tempo servirà per completare le riparazioni su ogni auto per poter organizzare meglio il lavoro
   </td>
   <td>Nella pagina "Agenda" verrà mostrato un calendario contenente tutte le riparazioni precedentemente pianificate da uno o più amministratori, ogni riparazione avrà un colore differente a seconda del dipendente a cui è stata assegnata
   </td>
   <td>10
   </td>
   <td>13
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>Elimina riparazione
   </td>
   <td>Come amministratore voglio poter eliminare una riparazione dalla lista in caso quella riparazione non debba più essere effettuata
   </td>
   <td>Dalla pagina "Agenda", con un account amministratore, selezionando una riparazione (clickando su di essa), sarà possibile, clickando il tasto "Elimina riparazione", cancellarla dalla lista delle riparazioni
   </td>
   <td>90
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>Modifica riparazione
   </td>
   <td>Come amministratore voglio poter modificare una riparazione aggiunta alla lista, in caso abbia sbagliato a scriverne la descrizione o abbia capito male in cosa consisteva la riparazione
   </td>
   <td>Dalla pagina "Agenda", se fatto l'accesso con un account admin, selezionando una riparazione (clickando su di essa), sarà possibile, clickando il tasto "Modifica riparazione", si verrà ricondotti in un'altra scheda, nella quale saranno presenti tutti i dati della riparazione in questione e sarà possibile modificarli, una volta terminato, premendo il tasto "Salva modifiche", queste verranno salvate e si verrà riportati alla pagina "Le tue riparazioni"
   </td>
   <td>80
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>Aggiunta riparazione
   </td>
   <td>Come amministratore voglio poter aggiungere riparazioni da fare alla mia agenda così da poter organizzare il lavoro mio e dei miei dipendenti
   </td>
   <td>Dalla pagina "Agenda", se fatto l'accesso con un account admin, clickando il pulsante "Aggiungi riparazione", si verrà ricondotti in un'altra scheda, nella quale saranno presenti dei campi vuoti, da riempire con i dettagli della riparazione che si vuole aggiungere (macchina, dipendente che prenderà in carico la riparazione, etc), una volta terminato, premendo il tasto "Aggiungi riparazione", questa verrà aggiunta e si verrà riportati alla pagina "Le tue riparazioni"
   </td>
   <td>50
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>Cronologia riparazioni - admin
   </td>
   <td>Come amministratore voglio poter vedere la cronologia di tutte le riparazioni completate sulle auto per poter controllare interventi fatti precedentemente, in caso di controversie
   </td>
   <td>Dalla pagina "Cronologia riparazioni", se fatto l'accesso con un account admin, verremo portati ad una pagina in cui sarà presente una lista di tutte le riparazioni fatte con rispettivi dettagli.
   </td>
   <td>140
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>15
   </td>
   <td>Cronologia riparazioni - dipendente
   </td>
   <td>Come dipendente voglio poter vedere la cronologia delle riparazioni completate da me sulle auto per poter controllare interventi fatti precedentemente, nel caso il mio capo mi domandi informazioni a riguardo, o per una mia curiostà personale
   </td>
   <td>Dalla pagina "Cronologia riparazioni", se fatto l'accesso con un account dipendente, sarà possibile visualizzare solo la cronologlia delle proprie riparazioni.
   </td>
   <td>145
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>16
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
   <td>17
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
   <td>18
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
   <td>19
   </td>
   <td>Lista riparazioni - dipendente
   </td>
   <td>Come dipendente voglio poter visualizzare le riparazioni che mi sono state fissate, così da poter fare il mio lavoro senza dover chiedere ad altre persone e rallentare l'azienda
   </td>
   <td>Dalla pagina "Agenda", si vedrà una lista di riparazioni assegnate al singolo dipendente, con i relativi dettagli, quali tipo di riparazione, durata prevista, ora di inizio etc. in un menu a tendina laterale
   </td>
   <td>25
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>20
   </td>
   <td>Lista riparazioni - amministratore
   </td>
   <td>Come amministratore voglio poter visualizzare tutte le riparazioni fissate, così da poter organizzare il lavoro dei dipendenti in modo ottimale
   </td>
   <td>Dalla pagina "Agenda", si vedrà una lista di tutte riparazioni assegnate ai dipendenti, con i relativi dettagli, quali tipo di riparazione, durata prevista, ora di inizio etc. in un menu a tendina laterale
   </td>
   <td>20
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>21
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
   <td>22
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
   <td>23
   </td>
   <td>Aggiunta auto
   </td>
   <td>Come amministratore voglio poter aggiungere auto nella lista delle macchine riparate o in riparazione, per tenere traccia di tutte le macchine riparate nell'officina per motivi logistici o in caso di controversie
   </td>
   <td>Nella pagina "Auto" o "Aggiungi riparazione", con un account amministratore, clickando il pulsante aggiungi auto, si verrà ricondotti ad un'altra scheda, nella quale sarà possibile inserire tutti i dati riguardanti l'auto da aggiungere (targa, proprietario, etc.). Una volta terminato l'inserimento dei dati, clickando il tasto "Aggiungi auto", quest'ultima verrà creata e inserita nella lista delle auto
   </td>
   <td>70
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>24
   </td>
   <td>Termina riparazione
   </td>
   <td>Come utente voglio poter dichiarare se una riparazione è stata completata, in modo da comunicare se una riparazione è finita prima del tempo stabilito e ricordarmi quali riparazioni sono completate e di non cercare di rifarle per sbaglio
   </td>
   <td>Nella pagina "Agenda", clickando su una riparazione e clickando il tasto "Termina", la durata di questa riparazione sarà modificata e visibile sull'agenda, e sarà contrassegnata come finita
   </td>
   <td>95
   </td>
   <td>8
   </td>
  </tr>
  <tr>
   <td>25
   </td>
   <td>Visualizza commento riparazione - amministratore
   </td>
   <td>Come amministratore voglio poter visualizzare i commenti aggiunti da me o dai miei dipendenti per sapere di informazioni importanti riguardo alle riparazioni
   </td>
   <td>Nella pagina "Agenda", se fatto accesso con account amministratore, clickando su una riparazione qualsiasi nella "Lista riparazioni" su una riparazione all'interno del calendario, comparirà una lista di commenti con i relativi autori
   </td>
   <td>240
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>26
   </td>
   <td>Visualizza commento riparazione - dipendente
   </td>
   <td>Come dipendente voglio poter visualizzare i commenti aggiunti da me o dall'amministratore riguardo le mie riparazioni per vedere se ci sono informazioni che dovrei sapere
   </td>
   <td>Nella pagina "Agenda", se fatto accesso con account dipendente, clickando su una riparazione a noi assegnata nella "Lista riparazioni" su una riparazione all'interno del calendario, comparirà una lista di commenti con i relativi autori
   </td>
   <td>250
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>27
   </td>
   <td>Aggiungi Commento riparazione - amministratore
   </td>
   <td>Come amministratore, voglio poter aggiungere dei commenti o delle note a qualsiasi riparazione per comunicare al dipendente che deve eseguirla se c'è qualche dettaglio che deve sapere prima di iniziare a lavorare.
   </td>
   <td>Nella pagina "Agenda", se fatto accesso con account amministratore, clickando su una riparazione qualsiasi nella "Lista riparazioni" oppure su una riparazione all'interno del calendario, comparirà una finistra di testo nella quale si potrà digitare un testo e, premendo un tasto OK/"spunta", questo verrà aggiunto come commento alla riparazione
   </td>
   <td>220
   </td>
   <td>5
   </td>
  </tr>
  <tr>
   <td>28
   </td>
   <td>Aggiungi Commento riparazione - dipendente
   </td>
   <td>Come dipendente, voglio poter aggiungere dei commenti o delle note ad una mia riparazione per utilizzarli come dei post-it, in questo modo posso scrivere qualsiasi cosa mi serva ricordarmi per completare quella riparazione.
   </td>
   <td>Nella pagina "Agenda", se fatto accesso con account dipendente, clickando su una riparazione a noi assegnata nella "Lista riparazioni" oppure su una riparazione all'interno del calendario, comparirà una finistra di testo nella quale si potrà digitare un testo e, premendo un tasto OK/"spunta", questo verrà aggiunto come commento alla riparazione
   </td>
   <td>230
   </td>
   <td>5
   </td>
  </tr>
</table>