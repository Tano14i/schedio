# Schedio (flowops) — messa in sicurezza per la beta con clienti reali

Data: 2026-12-09 · Stato: bozza da approvare

## Intento

Fabio vuole decidere se lanciare la beta di Schedio con clienti reali. L'analisi
ha trovato tre falle che bloccano il lancio. Questo lavoro le chiude, con test
che dimostrano che sono chiuse, così la beta chiusa con 3–5 clienti di fiducia
può partire (strada A, scelta da Fabio).

## Obiettivi

1. Nessuno entra in un account senza la password vera di quell'account.
2. Un utente vede e modifica solo i dati della propria azienda, su ogni route API
   autenticata.
3. Gli invii automatici (promemoria fatture, follow-up preventivi, richieste
   recensione, automazioni) partono davvero in produzione, e solo lo scheduler
   può avviarli.
4. Una sessione rubata smette di funzionare dopo 8 ore.
5. `tsc --noEmit` passa senza errori.

## Non-obiettivi

- Aspetti legali (GDPR, accordo con OpenAI, informativa privacy): da fare, ma
  fuori da questo lavoro.
- Sito `sampietrino` e il suo chatbot.
- Rate limiting, logout lato server, refactoring, modifiche grafiche.

## Anti-obiettivi (fallimento anche se "funziona")

- Rompere i flussi esistenti: i 13 test attuali devono restare verdi.
- Cambiare il comportamento dei link pubblici di preventivi, fatture e
  appuntamenti (`/public/*`, `/api/public/*`): restano accessibili via token.
- Un controllo di appartenenza che si possa dimenticare in silenzio su una route
  nuova.

## Vincoli

- Next.js 15 App Router, Prisma 6, PostgreSQL. Hosting previsto: Vercel (README).
- Quasi tutti i modelli Prisma hanno `companyId`; fanno eccezione
  `EstimateItem` e `InvoiceItem`, che dipendono dal documento padre.
- I test attuali sono puri (nessun database), eseguiti con `tsx`.

## Approcci considerati per la separazione tra aziende

| Approccio | Pro | Contro |
|---|---|---|
| **A. `companyId` obbligatorio in ogni funzione `lib/*-server.ts` che riceve un ID** (scelto) | TypeScript obbliga ogni chiamante a passarlo: impossibile dimenticarlo | Molte firme da cambiare |
| B. Funzione di controllo nella route prima di ogni azione | Modifica più piccola | Facile dimenticarla su una route nuova (anti-obiettivo) |
| C. Estensione Prisma che aggiunge `companyId` in automatico | Centralizzato | Non copre `EstimateItem`/`InvoiceItem` né le query SQL dirette; comportamento nascosto |

Scelta (mia, correggibile): **A**, perché è l'unica in cui il compilatore impedisce
di dimenticare il controllo.

## Progetto

### 1. Login demo
- Eliminare `app/api/auth/demo/route.ts`: l'interfaccia non la usa (il login passa
  da `/api/auth/login-password` con bcrypt).
- Il riquadro "Account demo" in `components/login-tabs.tsx` compare solo se
  `NEXT_PUBLIC_DEMO_MODE=true`.
- README: non eseguire `seed` sul database di produzione con clienti reali.

### 2. Separazione tra aziende
- Ogni funzione esportata in `lib/*-server.ts` che riceve l'ID di una risorsa
  riceve anche `companyId: string` obbligatorio e cerca con
  `findFirst({ where: { id, companyId } })`. Se non trova nulla, la route
  risponde **404** (non 403, per non rivelare che l'ID esiste).
- Le scritture verificano prima l'appartenenza, poi aggiornano per `id`.
- `EstimateItem` e `InvoiceItem` sono protetti tramite il documento padre.
- Le route autenticate usano tutte `requireSession(request)` e passano
  `session.companyId`. I controlli esistenti sui lavoratori (`WORKER` vede solo i
  lavori assegnati) restano.
- Gli ID passati nel corpo della richiesta (es. `customerId`, `assignedTo`,
  `templateId`) vengono verificati come appartenenti alla stessa azienda.
- Le funzioni dei job automatici (`sendDueInvoiceReminders` ecc.) restano
  trasversali alle aziende: sono chiamate solo dallo scheduler (punto 3).
- Route pubbliche via token: invariate.

### 3. Invii automatici
- `/api/internal/*` esce dal controllo di sessione nel middleware e richiede
  `Authorization: Bearer <CRON_SECRET>`, confrontato a tempo costante; senza o con
  chiave errata → 401.
- Aggiungere l'handler `GET` (Vercel Cron usa GET e invia quel header in
  automatico se `CRON_SECRET` è impostata); `POST` resta per avvii manuali.
- Aggiungere `flowops/vercel.json` con le 4 esecuzioni pianificate e
  `CRON_SECRET` in `.env.example` e README.
- Frequenza: una volta al giorno di mattina (compatibile con il piano Vercel
  gratuito). *Mia scelta: da alzare se il piano lo consente.*

### 4. Scadenza sessione
- Il cookie firmato include `exp` (8 ore). `decodeSessionCookie` rifiuta sessioni
  scadute. Le sessioni esistenti diventano invalide: gli utenti rifanno il login.

### 5. Tipi
- Correggere i 2 errori in `tests/beta-core-flows.test.ts`.
- Aggiungere lo script `typecheck` (`tsc --noEmit`).

## Test

- Unitari (senza database), dentro `npm test`: scadenza sessione; controllo di
  `CRON_SECRET`; route demo assente.
- Integrazione (database Postgres reale, script `npm run test:db`):
  - Due aziende A e B. Con una sessione di A, chiamare direttamente gli handler di
    **ogni** route `[id]` sulle risorse di B: atteso 404, e dati di B invariati.
  - Stesse chiamate sulle risorse di A: funzionano.
  - Un test controlla che ogni file `app/api/**/[id]/**/route.ts` compaia
    nell'elenco dei casi coperti: una route nuova senza test fa fallire la suite.
  - `/api/internal/*` senza chiave → 401; con chiave → 200.
- Prima di dire "fatto": `npm test`, `npm run test:db`, `npm run typecheck`,
  `next build`, `security-review` e `code-review` sulle modifiche.

## Cosa resta a chi lo realizza

- Il nome esatto dei parametri e degli helper.
- L'ordine dei commit, ma uno per punto (1–5).
- Come avviare Postgres per `test:db` in locale/CI.

## Domande aperte

Nessuna. L'app non è ancora online (confermato da Fabio, 2026-12-09): nessuna
rotazione di `SESSION_SECRET` né controllo dei log necessari. Al primo deploy
generare un `SESSION_SECRET` e un `CRON_SECRET` nuovi e non eseguire `seed` sul
database di produzione.
