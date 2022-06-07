# Gestionale Officina
## Membri: 
 - Eros Ribaga: 209197 ([ErosRibaga](https://github.com/ErosRibaga))
 - Roberto Cobbe: 209237 ([robertocobbe](https://github.com/robertocobbe))
 - Pierre Folgarait: 209801 ([PrNotGood](https://github.com/PrNotGood))

## Project idea
### Gestionale officina 
Software che permette al proprietario di un’officina e ai suoi dipendenti di organizzare il proprio lavoro.

Il software è pensato per essere utilizzato all’interno di un’unica azienda, quindi non è possibile registrarsi autonomamente, ma un account admin preinserito avrà il compito di creare tutti gli altri utenti (amministratori e non) che andranno ad utilizzare il software.
### Ruoli
Ci sono due tipi di account: 
- admin
- dipendente

#### Admin
Può visualizzare, inserire, aggiornare ed eliminare operazioni, macchine, utenti e clienti
(non può eliminare macchine con associate delle operazioni e utenti che possiedono delle macchine, in modo da evitare l’eliminazione di dati fondamentali per la consistenza del database, inoltre non può eliminare sè stesso). 
#### Dipendente
Può solamente accedere all’agenda e visualizzare le operazioni a lui assegnate che siano in corso o terminate, e non gli è permesso visualizzare altri dati o modificare qualsiasi elemento del database.

## Links
- [Apiary](https://officina.docs.apiary.io/)
- [Heroku](https://is2-officina.herokuapp.com/)
- [Product Backlog](https://docs.google.com/spreadsheets/d/1Rxgqnzxd16mnJ1sWZQrAiKBwOcGFDVcsiDx-pP-A-rM/edit?usp=sharing)
- [Test cases](https://docs.google.com/spreadsheets/d/19MlqyvTLdx1CqUNicrjoSXE3ONaJhCrCiQiiiuMgAec/edit?usp=sharing)
- [Sprint Backlog #1](https://docs.google.com/spreadsheets/d/1rkIA3ZEr0E3BL5lHKXLemjICcBqCdUW0LpByOqcrnSA/edit?usp=sharing)
- [Sprint Backlog #2](https://docs.google.com/spreadsheets/d/1P7sgF1koZF_ZzCQRpO5zt3x_52IoyU6YtM7V8vO18z0/edit?usp=sharing)

## Generale
### Organizzazione Repository 

Vista la semplicità della parte grafica del nostro progetto, abbiamo deciso di mantenere sia il codice backend
che quello frontend nella stessa repository.

Cartelle principali:
- **app** 
  - models
- **frontend**  
  - img
  - js
  - css

##### App
Contiene il codice riguardante l'API, sviluppato principalmente con nodejs e express, e il codice usato per testare l'API stessa.

La sottocartella **Models** contiene i modelli che strutturano il database.

#### Frontend
Contiente il codice riguardante l'UI sviluppato in modo basilare con html + js, e la connessione all'API creata tramite javascript

### Strategia di Branching 
Git Feature Branch Workflow

### Definition of done
- Codice ben commentato
- Codice leggibile, ordinato e formattato correttamente
- Codice che è stato testato per trovare bug, glitch e vulnerabilità (e non mostra la presenza di nessuni di questi)
- Codice visto/revisionato da un’altro membro del gruppo
- Documentazione scritta e revisionata
- Le modifiche effettuate al codice sono accuratamente descritte nel momento del commit su github

### Product backlog
[Product Backlog](https://docs.google.com/spreadsheets/d/1Rxgqnzxd16mnJ1sWZQrAiKBwOcGFDVcsiDx-pP-A-rM/edit?usp=sharing)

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
