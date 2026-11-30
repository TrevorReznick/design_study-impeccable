# DEV ONBOARDING — Open Nexus Platform

```text
Document class:  ONBOARDING / TECHNICAL CONTEXT
Audience:        Sviluppatore platform (TypeScript, Astro + React, FastAPI)
Version:         0.1 — draft per review (rev 2026-11-30: FE stack = Astro + React; §3 riformulato — dove si potrebbe intervenire; correzione Owner)
Date:            2026-11-05
Authority:       contesto tecnico; le decisioni di scope restano Owner/Peer
```

---

## 0. In cosa stai entrando (5 minuti)

Open Nexus è una piattaforma che trasforma informazioni sparse (documenti, conversazioni,
persone, processi, eventi) in **conoscenza navigabile**. Non è un'app CRUD: il prodotto è lo
strato di conoscenza — entità, relazioni, eventi, stato — e le sue proiezioni per utenti e agenti.

Quattro strati tecnici, più un control plane:

```text
SOURCES  (documenti, web, conversazioni, sistemi esterni)
   ↓  estrazione / materializzazione
FOUNDATION        contratti di application/pagine/content — produce PageData
   ↓
BACKEND           FastAPI · PostgreSQL · S3      ← authority API + persistenza
   ↓  PageData + OpenAPI
ASSISTANT (Roy)   Astro + React — interfaccia utente
SUPER AGENT       producer/worker in parallelo a Roy — produce artefatti verificabili
   ·  ·  ·
CONTROL PLANE     (CLI + Project Management: orchestrazione, receipt, gate Git)
                  — non lo tocchi, ma ne vedrai gli artefatti in review
```

Due frasi che spiegano il prodotto:

- **PageData è il linguaggio delle knowledge experience** — il frontend renderizza PageData, non "JSON dell'API".
- **Il runtime non osserva mai il repository direttamente** — il backend legge da database e storage, non da sorgente.

---

## 1. Le invarianze (non si violano, si fa eccezione solo per atto Owner)

1. PageData è il linguaggio delle knowledge experience.
2. Foundation produce, Execution esegue.
3. Il runtime non osserva mai il repository direttamente.
4. L'infrastruttura è riutilizzabile; il Domain è sostituibile.
5. Il gate deterministico blocca; il giudizio decide (umano).
6. L'AI entra in scena una volta sola: nell'interpretazione. Estrazione e verifica sono deterministiche.
7. Script misura. Agent propone. Owner decide. Git preserva.

Se una task che ti viene assegnata sembra richiedere di violarne una: **STOP**, non lavori "intorno".

---

## 2. Stack

### Backend — direzione Owner-decided (non negoziabile)

| Componente | Tecnology | Nota |
|---|---|---|
| API | **FastAPI** (async) | il contratto è OpenAPI; il frontend consuma il contratto, non l'implementazione |
| Database | **PostgreSQL** via **asyncpg** | — |
| ORM | **SQLAlchemy 2.x** (async) | — |
| Migrations | **Alembic** | l'unico percorso per ogni cambio schema |
| Storage | **boto3** → S3 (o MinIO locale via `S3_ENDPOINT`) | oggetti, asset, receipt |

### Frontend

- **Astro + React** (TypeScript), parla col backend solo via contratto OpenAPI.
- Renderizza **PageData**.
- Stato osservato del checkout Assistant attuale (Debian): TypeScript con struttura
  `src/pages/` e API route locali (`src/pages/api/v1/assistant/`), client `src/api/*`.
  Il target della tua entry è la UI Astro + React + backend FastAPI dedicato: **la riconciliazione
  tra i due stati è esplicitamente parte delle tue prime task** (vedi §6, T5).

### Regole d'ambiente

- `.env` è locale, mode 0600, **mai in Git**. Il repo contiene `.env.example` senza valori.
- Variabili previste: `DATABASE_URL`, `S3_ENDPOINT` (assente = AWS), `S3_BUCKET`, `AWS_REGION`, credenziali.
- Binding di macchina (path locali, remoti effettivi) restano gitignored.

---

## 3. Dove si potrebbe intervenire (lane ownership)

**Zona di intervento:**
- Assistant (Roy): UX, proiezioni consumer, rendering delle risposte, stato di interazione
- Backend: endpoint API, persistenza, storage adapter, migrations

**Fuori zona — intervento solo con escalation:**
- Kernel Foundation (path protetti — elenco nel repo): solo RFC + gate Owner
- Autorità agenti, dispatch, release, promotion
- Contratti cross-progetto: un contratto nuovo è un'**escalation con decisione minima**, non una PR

---

## 4. Regole di lavoro — la parte che ti salverà dai STOP

### Git
- Un branch per task. **Un solo writer per branch — vale per umani e agenti**.
  Se un branch ha un dispatch agente attivo, tu non ci scrivi; il reverse è identico.
- `ff-only` per ogni merge. Mai force push, mai riscrittura di storia pubblicata.
- Staging di path esatti: **mai `git add .` / `git add -A`**.
- Commit veritieri: `wip:` = trasferimento/in corso, mai completamento.
- Prima di ogni push: identità (repo/branch/HEAD), path changed, test, exit code.

### Codice
- Ogni cambio schema = migration Alembic + test. Niente DDL manuale.
- Niente bucket mutation, niente cambio credenziali, niente deploy senza gate esplicito.
- Niente refactoring del kernel "mentre ci sei". Se lo vedi necessario: lo scrivi in un documento, non lo esegui.
- Niente contratti inventati. Se il contratto non esiste: STOP + richiesta di decisione minima.

### Verifica
- Test repository-native prima del commit, sempre.
- Quando il lavoro è agent-driven, esiste un **receipt** (comandi, cwd, exit code, path, SHA) —
  quando lavori in coppia con un agente, il receipt è il vostro contratto di consegna.
- Catena che qui è legge: *test verdi ≠ wired ≠ feature disponibile ≠ runtime verificato*.
  Ogni anello va dimostrato, non inferito.

### Segreti
- `.env`, token, chiavi: mai in Git, mai nei receipt, mai nei log.
- Se un segreto finisce in un ref raggiungibile: è un incidente, si segnala subito, non si "pulisce" in silenzio.

---

## 5. Stato attuale (osservato, novembre 2026)

| Area | Stato | Implicazione per te |
|---|---|---|
| Foundation | 0.8.2 in closure; **v0.9.0 divergente — non da usare** | Ti basi su 0.8.2/master misurato; mai su 0.9.0 |
| Backend | Direzione stack decisa, nessun blocco aperto | Puoi partire subito |
| Assistant (Roy) | Prototype; item base aperti (system prompt, storage, nomi, `.env`) | Sono le tue prime task |
| Super Agent | Lab; esperimento di ricostruzione dimostrato (n=1) | Contesto, non il tuo scope |
| Macchine | Mac = execution host (in riconciliazione); Debian = clone puliti (`~/prod-new/`) | Chiedi quale è la tua execution machine prima di iniziare |

### Come acquisisci il codice (protocollo standard)

```bash
# su checkout pulito dedicato
git fetch origin "refs/heads/<BRANCH>:refs/remotes/origin/<BRANCH>"
git merge --ff-only "refs/remotes/origin/<BRANCH>"
# se non è fast-forward: STOP, non forzare, segnala
```

---

## 6. Prime task (concrete, in ordine)

Ogni task segue lo stesso schema: **scope → implementazione → verifica → receipt**.
Nessuna task senza scope; nessuna consegna senza verifica.

### T1 — System prompt da storage (endpoint + client)
- FastAPI: `GET /v1/assistant/system-prompt` — lettura da S3 via adapter boto3.
- TypeScript: client Roy che consuma l'endpoint.
- Il system prompt va **persistito con identificatore + digest (SHA-256)**: è un artefatto, non una stringa.
- Test: happy path, key assente, adapter failure.

### T2 — Storage cleanup con cancellazione esplicita
- **GATED**: parte solo con allowlist esplicita dei key da cancellare (dispatch).
- Adapter: delete esplicito + verifica post (HeadObject → 404 atteso).
- Receipt: key cancellate, digest prima/dopo.

### T3 — Nomi leggibili da receipt
- Ricostruzione del nome umano leggibile dai dati del receipt (oggi: ID opachi).
- React (Astro): rendering del nome nel contesto Roy.

### T4 — Compatibilità `.env`
- Contratto locale documentato: variabili, formati, preload senza rompere FastAPI né Astro/React.
- `.env.example` nel repo (senza valori) + nota nella doc.

### T5 — Riconciliazione superficie API di Roy
- Stato osservato: API route locali dentro il frontend (`src/pages/api/...`).
- Target: endpoint FastAPI con contratto OpenAPI stabile, envelope di errore uniforme, test.
- Deliverable: mappa endpoint → stato (mantenere/migrare/ritirare) + piano, prima di toccare codice.

Dopo T1–T5: la tua lane è operativa; le task successive vengono da backlog e dispatch, non da intuizione.

---

## 7. Vocabolario (cheat sheet)

| Termine | Significato |
|---|---|
| **PageData** | Formato-contratto delle proiezioni di conoscenza |
| **Roy** | Agent assistant — interfaccia per l'utente |
| **Super Agent** | Producer/worker in parallelo a Roy; produce artefatti verificabili |
| **Foundation** | Strato che produce i contratti application/content |
| **Receipt** | Record immutabile di un'esecuzione: comandi, cwd, exit, path, SHA |
| **Gate** | Verifica deterministica PASS/BLOCK |
| **Dispatch** | Autorizzazione esplicita ed eseguita a una mutazione |
| **Anchor** | SHA misurato usato per verificare uno stato — mai assunto |
| **Lane** | Area di ownership (Foundation / Backend / Assistant / CLI / Execution) |
| **ff-only** | L'unico merge ammesso: fast-forward |
| **STOP_*** | Condizione di blocco nominata: si segnala, non si ripara in silenzio |

---

## 8. Come funziona lo sviluppo qui (in una pagina)

Questo progetto si sviluppa **in coppia con agenti**: parte del lavoro arriva da agenti
autorizzati (con dispatch e receipt), parte da te. Le regole che rendono il modello funzionante:

1. **Un writer per branch** — umano o agente, ma uno. Il possessore del ruolo lo cede con rilascio esplicito.
2. **Ogni mutazione ha un scope** — path esatti o zona semantica dichiarata, nient'altro.
3. **Ogni consegna ha evidenza** — test + (se agent-driven) receipt; tu chiedi il receipt all'agente come l'agente chiede i test a te.
4. **Le decisioni non sono codice** — un dubbio cross-lane, un kernel protetto, un contratto nuovo: STOP + decisione minima, mai workaround.
5. **Git preserva** — la storia è append-only: ciò che è stato pubblicato non si riscrive, si corregge con commit nuovo.

Se dovessi tenere a mente una sola cosa: **misura prima di agire, dichiara lo scope, consegna con evidenza**.

---

## 9. Escalation (quando e a chi)

| Situazione | Azione |
|---|---|
| Ambiguità tecnica dentro la tua lane | decidi, documenta, avanti |
| Kernel protetto / cross-lane / contratto nuovo | STOP + decisione minima richiesta |
| Segreto in ref raggiungibile | STOP immediato + segnalazione: è incidente |
| Branch occupato da writer diverso | STOP_CONFLICTING_CODE_WRITERS — non scrivere, non "risolvere" |
| Remoto divergente | STOP_REMOTE_BRANCH_DIVERGENCE — mai force |

---

## 10. Cosa questo progetto non è

- Non è CRUD con UI carina.
- Non è il posto per rifare l'architettura "mentre ci sei".
- Non è un prodotto da mercato generico — è una piattaforma di conoscenza; i verticali sono storia a parte.
- Non è un posto dove l'autorità si infersce: qui l'autorità si dichiara, sempre.
