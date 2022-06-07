# Sprint #2
### Goal (Inserire breve descrizione del goal dello sprint)
Il goal di questo sprint sarà quello di creare una versione funzionante del software, cioè contenente le tutte funzionalità principali che ci permettono di definire questo un prodotto completo:
- login (e differenziazione delle funzionalità tra account amministratore e account dipendente)
- logout
- gestione di inserimento, cancellazione, aggiornamento e recupero dati per:
  - operazioni
  - utenti
  - auto
  - clienti
Inoltre abbiamo aggiunto qualche funzionalità extra, quali:
- poter visualizzare auto appartenenti ad un cliente
- poter visualizzare operazioni effettuate da un utente
Abbiamo aggiunto la possibilità di effettuare il logout dal sito, per potervi accedere con un altro account o semplicemente proteggere la privacy dell’utente


### Sprint Planning 

[Sprint backlog #2 + burndown chart](https://docs.google.com/spreadsheets/d/1P7sgF1koZF_ZzCQRpO5zt3x_52IoyU6YtM7V8vO18z0/edit?usp=sharing)

Durante lo svolgimento dello sprint #1 ci siamo accorti di aver gestito male il branching della repository, così abbiamo deciso di modificare la nostra strategia ed utilizzare il metodo di branching ***"Git feature branch"*** considerando come feature, una funzionalità/modifica di poche righe del codice, come l’aggiunta di una lista, di un pulsante, o la sistemazione/documentazione del codice. 

Al contrario di prima, dove andavamo a dedicare un branch per tutta la creazione di una pagina come la lista degli utenti e le sue funzionalità (inserimento, modifica e eliminazione).

Ora abbiamo preferito fare branch anche meno “importanti”, cioè singoli branch per inserimento, modifica, etc.

Così facendo, nel momento in cui dovevamo fare piccole modifiche per permettere ad un altra funzionalità di venir aggiornata o anche solo creata, potevamo caricare solo lo stretto necessario e farne il merge nel main.


### Test cases 
[Test cases](https://docs.google.com/spreadsheets/d/19MlqyvTLdx1CqUNicrjoSXE3ONaJhCrCiQiiiuMgAec/edit?usp=sharing)

### Sprint review
Con la conclusione del primo sprint pensiamo di aver compreso le capacità del team e crediamo di aver capito quale sia la modalità di branching che ci permette di lavorare più efficacemente.
Abbiamo migliorato sensibilmente la percezione delle nostre capacità e la nostra abilità nel predire il tempo che verrà richiesto per l’implementazione degli use cases, anche se alla fine di questo sprint abbiamo notato come le ore utilizzate per lo sviluppo, fossero di più di quelle previste.

### Product backlog refinement 
Abbiamo deciso di modificare l’importance di alcune user stories, che ci sembravano più importanti di altre durante lo sviluppo del software, infatti alcune funzionalità bloccavano lo sviluppo di altre. Ad esempio l’implementazione delle auto nell’API bloccava lo sviluppo delle operazioni, che possiedono un riferimento all’auto interessata dall’operazione.

Sono state inoltre aggiunte due user stories che secondo noi erano fondamentali, cioè la possibilità di vedere tutte le auto di un cliente, e tutte le operazioni di un utente.
Altre funzionalità non sono state implementate (possibilità di terminare un’operazione prima del tempo previsto e l’aggiunta dei commenti alle operazioni), perché ritenute meno importanti e potenzialmente dannose per il progetto stesso, in quanto la loro implementazione a prima vista ci sembrava ostica e time consuming per l’effettiva utilità delle stesse.

Inoltre abbiamo deciso di eliminare le due user stories riguardanti la cronologia delle operazioni, perché abbiamo notato che era molto più facile e intuitivo unirle all’agenda, e cioè alla lista delle operazioni.

### Sprint retrospective 
La filosofia di lavoro è rimasta pressoché invariata rispetto a quella dello sprint 1.
Abbiamo deciso di organizzare il nostro lavoro integrando anche le project cards fornite da github, in modo da poter segnare i nostri progressi giorno per giorno (anche se abbiamo dovuto rifarle, per trovare un layout soddisfacente).

Parecchie ore sono state utilizzate per compilare e correggere i documenti di testing etc., perlopiù per inaccortezze o fraintendimenti in fase di creazione degli stessi, abbiamo notato che avremmo dovuto definire uno standard più chiaro per quanto riguarda questo lato del progetto. 

L’errore più grande che abbiamo commesso è stato il compilare il primo sprint backlog in modo errato, non segnando le ore stimate rimanenti per le diverse task, bensì le ore impiegate per lo sviluppo del software, cosa che abbiamo poi corretto nel secondo sprint.

In aggiunta, più di una volta ci è capitato di considerare una task conclusa, quando poi questa necessitava di ulteriori modifiche (spesso dovute al fatto di dover sistemare dei bug o delle dimenticanze).

##### Propositi per lo Sprint #3
Migliorare ulteriormente l’interfaccia grafica, utilizzando vue invece che con html+js.
Aggiungere la possibilità di commentare le operazioni (per permettere in questo modo una comunicazione tra dipendente e amministratore), inoltre aggiungere la possibilità di segnare come completata un’operazione prima della data di fine prevista.
