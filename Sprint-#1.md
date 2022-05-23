# Sprint #1
### Goal 
Creare uno scheletro del sito, con un’interfaccia grafica basilare e le pagine principali, cioè le pagine che vengono utilizzate per visualizzare le varie liste (auto, clienti, etc.) con l’implementazione delle loro funzionalità base (aggiungi auto, modifica auto, …)

### Sprint Planning 
[Sprint Backlog](https://docs.google.com/spreadsheets/d/1rkIA3ZEr0E3BL5lHKXLemjICcBqCdUW0LpByOqcrnSA/edit?usp=sharing)

Durante lo sprint planning abbiamo deciso il goal, e preparato lo sprint backlog.
La divisione delle user stories in task, con la relativa stima delle ore che servono per portarle a termine, sono state la cosa più complicata da analizzare, perchè non abbiamo alcuna esperienza con gli strumenti che andremo ad utilizzare e nemmeno con questa tipologia di suddivisione del lavoro.

Abbiamo inoltre deciso alcuni **standard** da implementare nel nostro codice:
- commenti in inglese
- nomi dei file in inglese
- nomi delle variabili in inglese
- url api in inglese
- nomi delle collezioni in mongodb in minuscolo e inglese al plurale
- nomi dei campi minuscoli e in inglese

### Test cases
[Link google sheets](https://docs.google.com/spreadsheets/d/1RGpQDx6V5Jb71RGUV8bR1FIofd5CMIa20-UPro5ncPI/edit?usp=sharing)

### Sprint review 

**Operazioni**: Integrata aggiunta, rimozione, modifica (parziali)
- Pagina Agenda: Integrata la visualizzazione della lista operazioni nell’agenda
- Pagina Operazione: Integrata la visualizzazione dettagliata della singola operazione

**Clienti**:
- Pagina Clienti: Integrata aggiunta (parziale) e rimozione, completata lista dei clienti

(mancano i vincoli e controlli sulle aggiunte e sulle modifiche)

**API**:
Creata una documentazione della parte di API implementata.

### Product backlog refinement
Aggiunte user story ritenute mancanti nel product backlog consegnato nella milestone #1.

Modificate le Importance, data più importanza alla creazione delle liste rispetto alle altre operazioni.


### Sprint retrospective
#### Cosa ha funzionato
- La divisione in task, ci ha permesso di concentrarsi ognuno sul proprio lavoro senza compromettere gli avanzamenti altrui, riuscendo inoltre a organizzare meglio il proprio tempo
- Gli estimate nel product backlog (ottenuti tramite planning poker) si sono rivelati sufficientemente precisi per quanto riguarda il lavoro richiesto da ogni user story

#### Problemi
- Utilizzo di GitHub:
  - il sistema di branching er poco delineato, che ha creato confusione nello sviluppo del progetto, d’ora in poi faremo un ramo per ogni feature, contenente sia frontend che backend
  - non è stato ben definito come e quando fare un commit del lavoro svolto
- Coerenza nello stile dello sviluppo:
  - non è stata decisa in maniera abbastanza esaustiva come organizzare i file del proprio progetto, non è stato adattato uno standard (nomi variabili, 
    commenti, …) per tutti, questo ha generato difficoltà nell'interpretare codice altrui
- Stima delle ore per le varie task errata, sottovalutato il tempo richiesto per le varie tasks, il che ha portato a sovrastimare le nostre capacità e a non completare correttamente il piano stimato nello sprint backlog

#### Altro
Il daily scrum meeting è stato fatto quasi tutti i giorni ed è stato utile per chiarire e mantenere aggiornati i membri del gruppo su come progredissero gli altri nei loro lavori

Utilizzato la metodologia agile (limitata alle task che abbiamo designato) per ogni feature (Analysis → Design → Coding) e effettuati cambiamenti rapidi nel momento in cui questi si erano visti necessari (struttura del DB, struttura comune delle pagine HTML)
