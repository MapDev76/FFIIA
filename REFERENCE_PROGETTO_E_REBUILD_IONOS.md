# Reference Progetto MarsAI + Rebuild IONOS

## 1) Obiettivo del documento
Questo file riassume in modo operativo:
- le funzioni principali del progetto attuale,
- l'architettura tecnica,
- i flussi critici (upload film, YouTube, ruoli, media),
- la base di lavoro per il nuovo progetto con refactoring completo e rebuild orientato a IONOS.

Data aggiornamento: 19 marzo 2026.

---

## 2) Struttura del repository
Monorepo con due applicazioni:
- `back/`: API Node.js + Express + Sequelize (MySQL), upload file, watcher YouTube.
- `front/`: React + Vite, routing per ruoli (ADMIN, JURY, PRODUCER), i18n e UI pubblica.

Documentazione utile già presente:
- `README.md`
- `README_WATCHER.md`
- `back/README.md`
- `front/README.md`

---

## 3) Funzioni principali del backend (`back/`)

### API e infrastruttura
- Entry point: `back/index.js`.
- Middleware principali:
  - CORS configurabile tramite `FRONTEND_URL`.
  - JSON parsing.
  - static files su `/uploads`.
- Router centralizzato con risorse separate (`src/routes`).

### Database
- ORM: Sequelize.
- DB: MySQL.
- Migrations versionate in `back/migrations/`.
- Modelli e associazioni in `back/src/models/`.

### Upload e gestione media
- Upload multipart via multer.
- Film/trailer salvati in `back/uploads/medias` (nuovo standard).
- Altri asset (thumbnail/sponsor/subtitle) in sotto-percorsi `uploads/`.

### Watcher YouTube
- Servizio di watching basato su chokidar.
- Monitora i trailer in `uploads/medias`.
- Coda upload seriale con retry.
- Inizializzazione token OAuth2 YouTube.
- Aggiornamento stato film in DB (`youtube_status`, link/id video).
- Recovery in startup per film pendenti/falliti/non processati.

### Autenticazione e ruoli
- JWT + middleware ruoli.
- Policy route per ADMIN/JURY/PRODUCER.

---

## 4) Funzioni principali del frontend (`front/`)

### Routing e guardie
- Entry: `front/src/main.jsx`.
- Route pubbliche + route protette per ruolo.
- `RoleGuard` basata sul ruolo salvato in localStorage.

### API e comunicazione
- Axios come client standard API.
- Interceptor per token Bearer.
- Query management con TanStack Query.

### Media playback e immagini
- Player video in-app (admin/jury/producer).
- Supporto URL locali (`/uploads/...`) e fallback YouTube.
- Strategia blob per compatibilita con ambienti tunnel/proxy.
- Componente immagini sicure per poster/thumbnail nei listing.

### UX mobile
- Navbar responsive mobile-first.
- Vista film admin con card dedicate su mobile (poster sempre visibile).

### i18n
- i18next + react-i18next.
- Lingue correnti: FR/EN.

---

## 5) Flussi funzionali critici

### Flusso A: caricamento film
1. Producer carica film (multipart).
2. Backend salva file trailer in `uploads/medias`.
3. DB film aggiornato con path trailer/poster.
4. Front visualizza film da sorgente locale (prioritaria) o YouTube fallback.

### Flusso B: upload automatico YouTube
1. Watcher rileva trailer in `uploads/medias`.
2. Verifica stabilita file e mette in coda.
3. Carica su YouTube con OAuth2.
4. Aggiorna stato su DB (`uploaded`/`failed`/`processing`).
5. Front mostra link/stato aggiornato.

### Flusso C: visibilita film in dashboard
1. Admin/Jury apre listing film.
2. Poster risolto con priorita locale.
3. Trailer riprodotto inline nel player.
4. In caso di problemi media: fallback controllati.

---

## 6) Comandi operativi (stato attuale)

### Backend
```bash
cd back
npm install
npm start
```

### Frontend
```bash
cd front
npm install
npm run dev
```

### Migrazioni
```bash
cd back
npm run migrate
```

---

## 7) Deploy attuale (sviluppo)
- Frontend deploy su Vercel.
- Backend esposto temporaneamente via ngrok.
- URL API/media configurati da variabili ambiente nel front.

Nota: questa strategia e buona per test/demo, non come target definitivo produzione.

---

## 8) Nuovo progetto: Refactoring completo + Rebuild per IONOS

Obiettivo: trasformare il sistema in una piattaforma stabile, mantenibile e pronta per hosting IONOS (VPS/Cloud), eliminando dipendenze da tunnel temporanei.

### 8.1 Refactoring totale (codebase)
- Standardizzare naming, struttura cartelle e convenzioni.
- Separare chiaramente layer: routes, controllers, services, repositories.
- Centralizzare config env (dev/stage/prod) con validazione obbligatoria.
- Consolidare gestione errori/log in middleware unificati.
- Uniformare strategia media URL/path (single source of truth).
- Ridurre logica duplicata frontend (poster/trailer resolver centrali).
- Pulizia dipendenze obsolete e aggiornamento librerie critiche.

### 8.2 Rebuild architetturale per IONOS
- Containerizzazione completa (Docker) di front/back/db.
- Reverse proxy (Nginx) con dominio stabile e HTTPS.
- Servizio backend su porta privata, pubblico solo tramite proxy.
- Storage media persistente (volume dedicato) con backup pianificato.
- Variabile `UPLOAD_BASE_URL` stabile (niente URL ngrok rotante).
- Pipeline CI/CD (build, test, deploy) per release ripetibili.

### 8.3 Sicurezza e resilienza
- Hardening CORS su domini reali (niente wildcard).
- Secret management serio (env server-side, rotazione chiavi).
- Rate limit e protezione endpoint sensibili.
- Backup DB automatico + retention policy.
- Monitoraggio errori/app health + alerting.

### 8.4 YouTube pipeline (nuovo assetto)
- Watcher come servizio separato o worker dedicato.
- Retry con backoff progressivo e DLQ/log avanzato.
- Dashboard stato upload con filtri (`pending/processing/failed/uploaded`).
- Recovery automatica robusta all'avvio (idempotente).

### 8.5 Obiettivo finale
- Piattaforma pronta produzione su IONOS.
- Deploy stabile su dominio proprietario.
- Nessuna dipendenza da ngrok per funzionalita core.

---

## 9) Piano di migrazione consigliato (step-by-step)
1. Freeze branch attuale e tag release stabile.
2. Avvio branch `refactor/ionos-rebuild`.
3. Refactoring strutturale backend + test API.
4. Refactoring frontend + test UI/role/media.
5. Dockerizzazione e compose completo.
6. Setup VPS IONOS (Nginx, SSL, env, backup).
7. Deploy staging, validazione end-to-end.
8. Cutover produzione con piano rollback.

---

## 10) Checklist di riferimento rapido
- [ ] Tutti i path media puntano a `uploads/medias`.
- [ ] Front usa solo base URL da env (no hardcode localhost).
- [ ] Watcher YouTube avvia recovery pending a startup.
- [ ] CORS allineato al dominio frontend reale.
- [ ] HTTPS attivo in produzione.
- [ ] Backup DB e upload testato con restore.
- [ ] Logging/monitoring attivi.
- [ ] Documento runbook deploy aggiornato.

---

## 11) Decisione strategica per il nuovo progetto
Per il nuovo progetto si adotta ufficialmente:
- **Refactoring completo dell'intero progetto** (backend + frontend + pipeline media).
- **Rebuild dell'infrastruttura** per predisposizione e deploy stabile su **IONOS**.

Questo file e il riferimento iniziale per pianificazione tecnica, sviluppo e rilascio del nuovo ciclo progetto.
