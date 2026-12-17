<!--
Sync Impact Report
- Versione: (template non compilato) → 1.0.0
- Principi definiti (prima adozione):
  - I. Modello dati unico e condiviso
  - II. Privacy: solo dati inventati, nessuna cancellazione, tutto registrato
  - III. Accesso per ruoli e segreti fuori dal codice
  - IV. Validazione doppia e messaggi chiari in italiano
  - V. Test, semplicità e accessibilità
- Sezioni aggiunte: Vincoli tecnologici e struttura del progetto; Flusso di sviluppo e controlli di qualità
- Sezioni rimosse: nessuna
- Template dipendenti: non modificati (leggono la costituzione a runtime)
- TODO rimandati: nessuno
-->

# Gestionale Reparti Ospedalieri — Costituzione

Progetto di prova: gestionale semplificato di un ospedale per gestire reparti, posti letto,
pazienti, ricoveri e personale.

## Core Principles

### I. Modello dati unico e condiviso

Tutte le aree (reparti, pazienti, personale) MUST usare le stesse definizioni dei dati, descritte
una sola volta nello schema Prisma e nei tipi TypeScript della cartella `comune`.

Entità e tabelle del database:

| Entità | Tabella | Campi |
|---|---|---|
| Reparto | `reparti` | codice, nome (es. Cardiologia), piano, numero di posti letto, primario |
| Posto letto | `posti_letto` | codice, reparto, stato (`libero` / `occupato` / `fuori servizio`) |
| Paziente | `pazienti` | codice, nome, cognome, data di nascita, codice fiscale |
| Ricovero | `ricoveri` | codice, paziente, reparto, posto letto, data di ingresso, data di dimissione |
| Personale | `personale` | codice, nome, cognome, ruolo (`medico` / `infermiere` / `amministrativo`), reparto |
| Registro | `registro` | chi, cosa, quando (vedi Principio II) |

- Frontend e backend MUST importare i tipi da `comune`; è vietato ridefinire localmente
  la stessa entità.
- Ogni modifica a un'entità MUST aggiornare insieme schema Prisma e tipi in `comune`.
- Ulteriori campi tecnici (es. stato annullato/dismesso, chiavi esterne) sono ammessi purché
  aggiunti in entrambi i punti.

**Motivazione**: un'unica fonte di verità evita incoerenze tra le aree sviluppate in parallelo.

### II. Privacy: solo dati inventati, nessuna cancellazione, tutto registrato

- Il sistema MUST contenere SOLO dati inventati; è vietato inserire, importare o usare come
  esempio dati di pazienti o persone reali.
- I dati MUST NOT essere cancellati fisicamente: nessuna operazione `DELETE` né API di
  cancellazione definitiva. I record si possono solo segnare come "annullati" o "dismessi".
- Ogni creazione o modifica MUST essere registrata nella tabella `registro` con: utente che
  l'ha fatta (chi), entità/record e tipo di modifica (cosa), data e ora (quando).
- Il registro MUST essere consultabile dall'interfaccia (dai ruoli autorizzati) e MUST NOT
  essere modificabile né cancellabile.

**Motivazione**: anche in un progetto di prova si applicano le abitudini corrette per dati
sanitari: tracciabilità completa e nessuna perdita di informazioni.

### III. Accesso per ruoli e segreti fuori dal codice

- Esistono tre ruoli utente: `amministrativo`, `infermiere`, `medico`.
- Ogni ruolo MUST vedere e modificare solo ciò che gli serve (minimo privilegio); i permessi
  MUST essere verificati nel backend su ogni API, non solo nascondendo elementi nel frontend.
- Password, credenziali e configurazioni del database MUST stare in un file `.env`, MUST NOT
  essere scritte nel codice e MUST NOT essere caricate su GitHub (`.env` in `.gitignore`;
  si versiona solo un `.env.example` con valori fittizi).

**Motivazione**: separare i permessi e i segreti dal codice è la base della sicurezza.

### IV. Validazione doppia e messaggi chiari in italiano

- Ogni dato inserito MUST essere controllato sia nel frontend sia nel backend; il backend è
  l'ultima difesa e MUST rifiutare dati non validi anche se il frontend li ha accettati.
- Controlli minimi obbligatori:
  - codice fiscale formalmente valido;
  - date coerenti (es. dimissione non precedente all'ingresso, nascita non futura);
  - un posto letto non può avere due pazienti contemporaneamente;
  - un posto letto "fuori servizio" non può essere assegnato.
- Le regole di validazione SHOULD essere definite una sola volta (es. schemi condivisi in
  `comune`) e riusate da frontend e backend.
- I messaggi di errore MUST essere in italiano, chiari e indicare cosa correggere.

**Motivazione**: dati sbagliati in un gestionale ospedaliero causano errori operativi gravi.

### V. Test, semplicità e accessibilità

- I test MUST usare Vitest: React Testing Library per il frontend, test delle API per il backend.
- Ogni funzione principale MUST avere almeno un test; una funzionalità senza test non è completa.
- Il codice MUST essere semplice e commentato nei punti non ovvi; si MUST preferire una
  libreria esistente e consolidata invece di riscrivere funzionalità già pronte.
- L'interfaccia MUST essere accessibile: testi leggibili, interamente usabile da tastiera,
  contrasto adeguato (riferimento WCAG 2.1 AA), etichette sui campi dei moduli.

**Motivazione**: è un progetto di prova pensato per essere capito, mantenuto e usato da tutti.

## Vincoli tecnologici e struttura del progetto

- **Frontend**: React + TypeScript, creato con Vite; componenti grafici da Material UI.
  Niente CSS scritto da zero: stile solo tramite tema e props di Material UI.
- **Backend**: Node.js + TypeScript con Express, che espone API REST.
- **Database**: PostgreSQL, in esecuzione in Docker. Accesso SOLO tramite Prisma:
  niente SQL scritto a mano.
- **Dati di prova**: all'avvio un seed carica automaticamente dati inventati
  (reparti, posti letto, pazienti, ricoveri, personale, utenti dei tre ruoli).
- **Struttura delle cartelle**:
  - `frontend/` e `backend/`, ognuna con una sottocartella per area:
    `reparti`, `pazienti`, `personale`;
  - `comune/` con i tipi TypeScript (e le regole di validazione) condivisi.
- **Lingua e formati**: interfaccia e testi in italiano; date mostrate nel formato
  `gg/mm/aaaa`.

## Flusso di sviluppo e controlli di qualità

- Le funzionalità seguono il flusso Spec Kit: specifica → piano → task → implementazione.
- Ogni piano MUST includere un "Constitution Check" che verifica i Principi I–V.
- Prima di considerare completa una modifica:
  - tutti i test Vitest passano;
  - schema Prisma e tipi in `comune` sono allineati;
  - nessun segreto è presente nel codice o nei commit;
  - nessuna operazione di cancellazione fisica è stata introdotta;
  - le modifiche ai dati scrivono nel `registro`.
- Le deroghe a un principio MUST essere motivate per iscritto nel piano della funzionalità.

## Governance

- Questa costituzione prevale su qualsiasi altra pratica o convenzione del progetto.
- Le modifiche alla costituzione si fanno tramite `/speckit-constitution`, documentando il
  motivo e aggiornando versione e data.
- Versionamento semantico:
  - MAJOR: rimozione o ridefinizione incompatibile di un principio;
  - MINOR: nuovo principio o sezione, o ampliamento sostanziale;
  - PATCH: chiarimenti, correzioni di forma.
- Ogni revisione di codice e ogni piano MUST verificare la conformità ai principi.

**Version**: 1.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
