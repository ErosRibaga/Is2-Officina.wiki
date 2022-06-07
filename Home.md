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
- [Test cases #1](https://docs.google.com/spreadsheets/d/1RGpQDx6V5Jb71RGUV8bR1FIofd5CMIa20-UPro5ncPI/edit?usp=sharing)
- [Test cases #2](https://docs.google.com/spreadsheets/d/19MlqyvTLdx1CqUNicrjoSXE3ONaJhCrCiQiiiuMgAec/edit?usp=sharing)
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
