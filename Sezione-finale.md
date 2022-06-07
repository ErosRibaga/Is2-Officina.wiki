# Sezione finale
## Diagramma infrastrutturale del deploy finale
 
L’architettura generale del progetto è uguale a quella spiegata durante le lezioni, quindi riportiamo l’immagine presente nelle slide. 

<img src="https://user-images.githubusercontent.com/29599452/172273533-caea3552-530e-4821-adfb-7277d94b09ac.png" align="center" width="800" ></img>

### Risorse esterne utilizzate
- **Heroku:** per l'hosting del web service e della parte grafica del software
- **Mongodb atlas:** per l'hosting del database

### Risorse esterne utilizzate nel frontend
- bootstrap v5.2.0
- jQuery 3.6.0 
- fullcalendar


## CI/CD
- GitHub Actions (NodeJS)
- Jest per testing
- Heroku per deployment

## Stack tecnologico utilizzato 
- **Database:**
  - MongoDB 
  - MongoDB atlas (DB hosting)
- **Sviluppo API:**
  - Node.js
  - Express
  - JSON Web Token
- **Test API:**
  - Jest
  - MongoMemoryServer
- **Frontend:**
  - Bootstrap
  - Fullcalendar
  - jQuery

