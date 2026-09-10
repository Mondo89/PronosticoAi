# Pronostick — Stato del Progetto
> Aggiorna questo file ogni sessione e ricaricalo nel progetto Claude sostituendo il precedente.
> Se supera le 150 righe, segnalalo e chiedi a Fabio come snellirlo prima di aggiornare.

---

## Stato Attuale

| Campo | Valore |
|-------|--------|
| **Ultimo aggiornamento** | 10/09/2026 |
| **Ultima sessione** | Audit comparativo Pronostick vs Pronostick.Code (sotto-agente Opus, sola lettura) + test funzionale live di `index.html` — ~20 findings, 4 bloccanti risolti in sessione (vedi Task Completate), resto in Task Aperte per sessioni dedicate. PATCH: verifica a campione dei findings di un sotto-agente prima di presentarli come confermati |
| **Deploy** | https://pronostick.netlify.app/ |
| **GitHub** | Mondor89/Pronostick |
| **Tier Anthropic** | Tier 1 (modello consigliato: Haiku) |

---

## Focus Attuale
App funzionante e deployata, nessun bug noto aperto. Roadmap Memoria AI (vedi Task Aperte) ancora ferma al primo gradino per mancanza di dati (pochi pronostici verificati). Dettaglio delle sessioni 15-16/07/2026 (ricerca calendario, fix escaping Verifica Risultato) in Log Sessioni/Archivio Log sotto.

**Pronostick.Code** (`Pronostick.Code/`, avviato 26/07/2026): motore satellite di analisi/verifica pronostici via Claude Code (WebSearch nativo) invece che API a pagamento, isolato dal Pronostick reale, usato da Fabio con soldi reali (KPI/ROI in `dashboard.html`). Sessioni 1-3 completate, primo pronostico reale verificato VINTO (28/07/2026) — dettaglio in Archivio Log/Decisioni Prese. Resta solo il test a mano del selettore di cartella nativo (vedi Task Aperte). **Novità 25/08/2026:** ora esplicitamente coperto dalla verifica di applicabilità dei travasi/pattern-trappola, non solo il Pronostick reale — vedi `CLAUDE.md`.

---

## Navigazione UI — 6 Tab
1. ⚡ Analizza — genera pronostici AI
2. 🎯 Giocata — trova giocata ottimale automaticamente
3. 📅 Calendario — cerca e salva partite della settimana
4. 📚 Storico — storico pronostici + Statistiche + Combinata
5. ❓ Guida — guida completa
6. ⚙️ Menu — API key, modello AI, account Google, backup

---

## Task Aperte

### Pronostick.Code — roadmap (avviato 26/07/2026)
- [ ] **Test a mano del flusso reale di `dashboard.html`** — selettore cartella nativo (File System Access API, lettura/scrittura), campi Importo/Quota editabili, salvataggio su file: non automatizzabile da browser, va fatto da Fabio
- [x] Sessioni 2-3 (dashboard, guida unificata, tracciamento soldi reali) e verifica del primo pronostico reale (Musetti vs Arnaldi, VINTO, 28/07/2026) — dettaglio in Archivio Log/Decisioni Prese

### Priorità Alta — roadmap Memoria AI (analisi 15/07/2026, in ordine di esecuzione)
- [ ] Spot-check affidabilità della verifica automatica (confrontare a mano 5-6 `verifica.nota_apprendimento` col risultato reale) — appena si arriva a 5-6 pronostici verificati. Prerequisito: oggi (15/07/2026) la pipeline di verifica (auto-giudizio AI su web search) non è mai stata validata contro un riscontro umano
- [ ] Estendere la verifica ai singoli mercati (oggi giudica solo `pronostico_principale`, non i mercati Over/Under/1X2/GG in `entry.mercati`) — da fare PRIMA di qualsiasi statistica per-mercato, altrimenti quel dato resta incalcolabile
- [ ] Statistiche di calibrazione aggregate nel prompt (bucket confidenza + bias per sport/mercato, riusando i dati già in `renderStats()`/`renderBiasPanel()` invece delle sole 8 "lezioni" testuali di `buildMemory()`) — quando si arriva a ~15-20 pronostici verificati. Alternativa più semplice al Tag Pattern, da provare prima
- [ ] Sistema Tag Pattern completo per AI Memory — con 30+ pronostici verificati, **solo se** il passo sopra si rivela insufficiente
- [ ] Upgrade modello a Sonnet quando Tier 2 (≥$40 spesi)

### Priorità Bassa
- [ ] Rivedere a mano le ~15 righe segnalate dal nuovo controllo [5] di `check-known-bug-patterns.sh` (blocchi `innerHTML=` senza `escapeHtml()` nelle vicinanze) — probabili falsi positivi (es. `innerHTML=''` per svuotare un contenitore), ma non ancora verificate una per una
- [ ] **Aggiungere `AbortSignal.timeout()` agli 8 `fetch('/api/proxy')` di `index.html`** (righe 2686, 2848, 2917, 3266, 3427, 4637, 4672, 4810). Valore appena sopra il limite Netlify di 26s; catturare `TimeoutError`/`AbortError` e mapparli sul messaggio di timeout già esistente; guardia `typeof AbortSignal.timeout === 'function'` per Safari <16 / Chrome <103. Il timeout lato client **non** annulla la chiamata Anthropic già partita — nessun retry automatico senza valutarne il costo (Principio Prodotto #3). Origine: travaso `U-065`, RECEPISCI del 09/09/2026

### Audit comparativo Pronostick/Pronostick.Code (09-10/09/2026) — 4 bloccanti + 3 dall'audit di chiusura già risolti, vedi Task Completate
🟠 Serio: FAQ/dropdown dicono "Sonnet consigliato di default", il default reale è Haiku (`index.html:1646,1701`) — costi Guida/pannello fissi, non seguono il modello scelto, fino a ~10x di scarto con Opus (`:1463-1464,1638` vs `:2215-2217`) — Cerca Quote (a pagamento, blocca l'analisi se non compilato) e Allega file non documentati in Guida (`:1226-1262,1166` assenti da `:1453-1621`) — pareggio contato nel tab "In Attesa" senza filtro dedicato, bug funzionale non solo di colore (`:4068-4082`, tab `:1327-1341`) — `var(--gold)` con 3-4 significati compresenti in Storico/Analizza (`:199,4170,4202,4218,420,4519,4523,4545,4573`) — `buildPrompt()` senza `note_mancanti`, spinge a "usare conoscenze generali" invece di dichiarare il dato mancante (`:2912` vs `SKILL.md:50-51`) — laboratorio senza tracciabilità di come le lezioni sono state applicate, `lezioni_note` assente (`dashboard.html:783-871` vs `index.html:4519,4523`) — dropdown Modello AI stale, manca `claude-opus-5` (`:1700-1703`, verifica periodica già in `CLAUDE.md`).
🟡 Minore: Guida Calendario non cita l'import gratuito da skill (`:1596-1601` vs `:1846-1862`) — FAQ storico dice "salvato su Firebase", è `localStorage` (Firestore solo sync opzionale, `:1642`) — Guida di `dashboard.html` dice 4 filtri, il codice ne genera 5, manca Pareggio (`dashboard.html:275` vs `:578-584`) — sinonimi da uniformare o annotare come deroga: "Errori"/"Pattern" stesso elenco (`index.html:3905`), `importo_consigliato` con 2 etichette (`:4464,4559` vs `:4971,4995`), 4 nomi per "ricerca web attiva", `attesa` (index.html) vs `in_attesa` (dashboard.html) fra i due motori — codice morto `escapeAttr()` che non escapa nulla (`dashboard.html:344`) — tile "In Attesa"/"Pareggio" stesso colore nella barra statistiche (`dashboard.html:41,62,65`) — `dashboard.html` legge i `.json` senza validazione per campo, uno status arbitrario sparisce dai conteggi (`:382-392`) — l'unica lezione documentata di Pronostick.Code (quota di mercato più accurata della stima) non è in nessuno dei due prompt, decidere se portarla (vedi `pronostick_stato.md` Decisioni Prese 26/07/2026 → 28/07/2026). Dall'audit di chiusura (10/09/2026): nota "N esclusi dal ROI" in `dashboard.html` resta orfana a video se si apre una cartella vuota dopo una con dati (`dashboard.html:421-425` vs `470-482`) — grafico ROI con tutte le entry escluse mostra un punto verde piatto invece di "dati insufficienti", guard `length<2` valutato prima dell'esclusione (`index.html:3873`, `dashboard.html:507`) — Guida dichiara senza condizioni che il badge ⚡ Value Bet "vale matematicamente la pena", ma con `quota_stimata` (AI, non bookmaker) il calcolo è circolare e il margine non è affidabile (`index.html:1551` vs `:2912`).

---

## Task Completate
> Le voci più vecchie/dettagliate sono compresse in Archivio Log.
- [x] App web single-page completa con 6 tab (Analizza, Giocata, Calendario, Storico, Guida, Menu)
- [x] Integrazione Anthropic API via proxy Netlify, Firebase Firestore (sync) + Google Auth
- [x] Dropdown 16 sport + mercati dinamici + pannello costi + Cerca Quote + AI Memory
- [x] Cartella locale collegata al repo GitHub — Claude Code committa/pusha direttamente; Python+Node installati in locale per anteprima prima del push (`.claude/launch.json`, `localhost:8080`)
- [x] Adottato workflow `CLAUDE.md`/`pronostick_sicurezza.md` (comandi RIEPILOGO/REGISTRA/REVISIONA/VERIFICA-SICUREZZA/PATCH) + `scripts/check-known-bug-patterns.sh`
- [x] 14-16/07/2026 — Code review completa (18 problemi: 10 critici/sicurezza + 13 minori/UI, tutti risolti, chiude invariante #4 escaping), Filtro Data Storico, Import/ricerca Calendario (incolla + skill `cerca-calendario`), fix escaping `verificaRisultato()` — dettaglio in Archivio Log/Sessioni precedenti
- [x] Pronostick.Code — Sessioni 1-3 (fondamenta, dashboard, guida/FAQ poi unificata) + skill `analizza-locale` + prima analisi reale Musetti vs Arnaldi + tracciamento soldi reali — dettaglio in Archivio Log (26/07/2026)
- [x] Passo 3 — collegamento al meccanismo di manutenzione dei template: campo `AMBITO` nel comando PATCH, deposito patch verso `Template Claude\patch\_inbox\` in REGISTRA Fase 1, blocco `## Allineamento al template` (baseline 19/08/2026, `Travasi recepiti: U-001`) in `CLAUDE.md` (20/08/2026)
- [x] Recepiti i 7 travasi pendenti dal registro (U-003, U-016–U-021): controlli Gestione modello, sezione sotto-agenti, controllo rimandi interni, riga Stato Attuale sempre aggiornata, pattern `.env`/dotenv — `Travasi recepiti` aggiornato in `CLAUDE.md` (22/08/2026)
- [x] RECEPISCI dei 12 travasi successivi (U-022–U-033): audit pre-scrittura via sotto-agente (Opus 5) su richiesta di Fabio, 2 casi di debito di baseline colmati (U-023 frase "Ambito della regola", U-027 nuova sezione su evolvere in versione online), 3 valutati non applicabili (U-025/U-029/U-030 — nessun server locale con validazione Origin, nessuna richiesta di rete verso URL utente, nessun comando di sistema esterno, verificato su entrambe le basi di codice), 1 bug reale trovato e documentato (`setTimeout` in `index.html:2780`, vedi Bug Noti). PATCH applicata: la verifica di applicabilità di un travaso deve coprire anche `Pronostick.Code/dashboard.html`, non solo il Pronostick reale (25/08/2026)
- [x] RECEPISCI dei 44 travasi successivi (U-034–U-076, U-081): draft con audit sotto-agente Opus 5 prima di scrivere (ogni claim di applicabilità verificato con grep sul codice reale, su entrambe le basi di codice). 33 applicati integralmente, 4 parziali (U-052, U-061, U-064, U-075), 7 non applicabili verificati (U-043, U-047, U-048, U-049, U-066, U-067, U-068), 1 debito di baseline (sezione "Template design doc") lasciato fuori per scelta esplicita di Fabio. `U-065` ha rivelato un buco reale di codice (8 `fetch('/api/proxy')` senza `AbortSignal`) — regola recepita subito, fix rimandato a task dedicato (09/09/2026)
- [x] Audit comparativo Pronostick/Pronostick.Code (sotto-agente Opus, sola lettura) + test funzionale live di `index.html`: 4 bloccanti risolti — `verificaRisultato()` non vietava di inventare il risultato, escaping mancante nel ramo `catch`, Guida disallineata sulla soglia Value Bet (1.05 non 1), ROI/grafico con fallback diversi tra i due motori quando manca `quota_reale` (ora esclusa dal calcolo invece di stimata, nota visibile). **Audit di chiusura** (2° sotto-agente Opus) ha trovato che il fix escaping copriva solo la riga segnalata, non il pattern: `buildCompactCardDOM()` (index.html:4183) renderizzava lo stesso campo `punteggio_reale` senza escaping — corretto, più `evalPrompt` senza la data odierna (index.html:4665) e FAQ ROI resa falsa dal fix ROI stesso (index.html:1650). Tutti e 3 corretti nello stesso giro, verificati a campione prima di applicare, testato live senza errori console. Resto dei findings (🟠/🟡 + 3 minori dall'audit di chiusura) in Task Aperte. PATCH: verifica a campione dei findings di un sotto-agente, depositata per il template (10/09/2026)

---

## Bug Noti

- [ ] `setTimeout(initGiocataSports, 50)` in `index.html:2780` — attesa fissa invece del segnale reale di readiness (`DOMContentLoaded` o ordine di caricamento script). Funziona quasi sempre, non ha mai dato problemi osservati — trovato per applicazione di U-033 (25/08/2026), non ancora corretto, priorità bassa.

I bug precedenti sono compressi in Archivio Log (chiusi tutti in sessione del 14/07/2026).

---

## Decisioni Prese
> Aggiorna ad ogni sessione. Serve a non ripercorrere strade già valutate. Le decisioni più vecchie/consolidate sono in Archivio Log.

| Data | Decisione | Motivazione |
|------|-----------|--------------|
| 26/07/2026 | Avviato progetto satellite separato **Pronostick.Code** (scartata un'estensione ibrida dentro `index.html` per rischio architetturale) — motore Claude Code invece di API, dati isolati su file locali, verifica anch'essa via Claude Code, travaso miglioramenti verso il Pronostick reale sempre manuale. Sessione 2 (dashboard) costruita prima della verifica del test (rischio accettato, scelta esplicita di Fabio). Aggiunto tracciamento soldi reali (`importo_giocato`/`quota_reale`/KPI/ROI, compilati solo da Fabio in dashboard) dopo che Fabio ha chiarito di usarlo con soldi veri, non solo come laboratorio. Poi unificate `dashboard.html`/`istruzioni.html` in un'unica pagina | Fabio vuole affinare il ragionamento a costo zero (piano Pro) prima di spendere credito API — stesso pattern del progetto gemello Bracco. Dettaglio completo in Archivio Log/Log Sessioni 26/07 |
| 26/07/2026 | 2 patch a `CLAUDE.md`: Gestione modello (chiedere sempre il modello/impegno attuale prima di proporre un'escalation) e Definizione "funzionalità completata" (dialoghi nativi del SO vanno sempre testati a mano) | Due gap reali trovati nella sessione: escalation proposta quando Fabio aveva già quel livello; automazione browser non può interagire col selettore di cartella nativo |
| 20/08/2026 | Eseguito il Passo 3 (`Template Claude\docs\passo3_collegamento_progetti.md`): aggiunto campo `AMBITO` al comando PATCH, passo di deposito patch universali in `patch/_inbox/` durante REGISTRA Fase 1, blocco di allineamento con baseline 19/08/2026 (`Travasi recepiti: U-001`) | Pronostick era antecedente al meccanismo di manutenzione dei template — senza questo collegamento una lezione universale trovata qui restava intrappolata nel `CLAUDE.md` locale invece di raggiungere gli altri progetti |
| 22/08/2026 | Recepiti i 7 travasi pendenti (U-003, U-016–U-021) invece di aspettare una sessione dedicata futura; nessuno introduceva conflitti con le regole esistenti | Fabio ha chiesto esplicitamente "recepisci"; il confronto per ID (non per testo) contro il registro non lasciava ambiguità sul cosa applicare |
| 25/08/2026 | Recepiti i 12 travasi successivi (U-022–U-033), inclusi 2 casi di debito di baseline (U-023, U-027) applicati per scelta esplicita di Fabio invece di essere saltati | L'audit pre-scrittura (sotto-agente Opus 5, richiesto da Fabio dato il batch di patch su sezioni condivise) ha trovato correzioni sostanziali su quasi tutti i punti — confermato che vale la pena farlo prima di scrivere, non solo a lavoro fatto |
| 09/09/2026 | Recepiti i 44 travasi successivi (U-034–U-076, U-081) in un'unica sessione, con il draft interamente prodotto da un sotto-agente Opus 5 (verifica di ogni applicabilità con grep sul codice, non solo a tavolino) prima di scrivere nei file veri. Debito di baseline sul "Template design doc" lasciato fuori consapevolmente: Pronostick copre già lo stesso scopo con REVISIONA + VERIFICA-SICUREZZA. Fix di `U-065` (AbortSignal) rimandato a task dedicato invece di essere applicato nella stessa sessione | Scala mai testata prima (batch precedente più grande: 12 ID) — delegare l'intero draft a un sotto-agente ha tenuto la sessione principale entro un turno gestibile; il Limite di complessità per sessione ha guidato la scelta di separare la regola (scritta subito) dal fix di codice (rimandato) |
| 10/09/2026 | Una giocata vinta senza `quota_reale` è ora **esclusa** dal calcolo ROI/grafico in entrambi i motori (invece di stimarla con la quota AI o con 1), con nota visibile del numero di esclusi | Principio permanente "un fallback silenzioso è più pericoloso di un errore esplicito" — le due stime silenziose precedenti (una per motore, diverse fra loro) mostravano a Fabio due ROI diversi sugli stessi dati, su soldi reali |

---

## Alternative Scartate
> Idee o soluzioni valutate e abbandonate. Non riproporre senza nuovi elementi.

| Alternativa | Motivo scarto |
|-------------|---------------|
| Backend custom | Troppo complesso senza esperienza di programmazione |
| Sonnet come modello su Tier 1 | Rate limit più basso, passare solo da Tier 2 |
| Service Worker con blob URL | Crash Android confermato |

---

## Log Sessioni
> Le sessioni più vecchie sono in Archivio Log.

| Data | Attività |
|------|----------|
| 25/08/2026 | RIEPILOGO, poi RECEPISCI dei 12 travasi pendenti (U-022–U-033) in `CLAUDE.md`: audit pre-scrittura via sotto-agente Opus 5 (batch su sezioni condivise), 2 debiti di baseline colmati su scelta di Fabio (U-023, U-027), 3 non applicabili verificati su Pronostick + Pronostick.Code (U-025/029/030), 1 istanza di bug reale citata (`setTimeout` in `index.html:2780`). REGISTRA: Fase 1 trovata 1 PATCH (la verifica di applicabilità di un travaso deve coprire entrambe le basi di codice, non solo `index.html`/`proxy.js` — emerso da una domanda diretta di Fabio), applicata a `CLAUDE.md`; compressa in Archivio Log la voce del 22/08/2026. |
| 09/09/2026 | RIEPILOGO, poi RECEPISCI dei 44 travasi pendenti (U-034–U-076, U-081): escalation a Opus 5 proposta e confermata per la scala del lavoro, draft completo delegato a un sotto-agente Opus 5 (33 applicati integralmente, 4 parziali, 7 non applicabili verificati con grep, 1 debito di baseline). `U-065` ha rivelato un buco reale (8 `fetch('/api/proxy')` senza `AbortSignal`, timeout Netlify 26s): regola + riga sicurezza + task scritti, fix di codice rimandato su decisione di Fabio. Debito di baseline sul "Template design doc" lasciato fuori consapevolmente. `CLAUDE.md`, `pronostick_sicurezza.md`, `pronostick_stato.md` aggiornati. |
| 09-10/09/2026 | RIEPILOGO, poi audit comparativo Pronostick/Pronostick.Code richiesto da Fabio (non seguiva il progetto da un po'): sotto-agente Opus (agente `Plan`, sola lettura) per ragionamento/prompt/verifica/Guida-FAQ/sinonimi/colori, test funzionale live di `index.html` in prima persona (tutte le tab, zero errori console, trovato dropdown Modello AI stale). Findings spot-checkati sui 3 più gravi prima di presentarli — tutti confermati. Affrontati subito i 4 bloccanti (rischio soldi reali): anti-invenzione in `verificaRisultato()`, escaping mancante nel ramo `catch`, soglia Value Bet in Guida allineata a 1.05, ROI/grafico allineati fra i due motori (esclusione invece di stima quando manca `quota_reale`) — testato dal vivo con dati seed. REGISTRA: Fase 1 trovata 1 PATCH (verifica a campione dei findings di un sotto-agente prima di presentarli come confermati), applicata a `CLAUDE.md` e depositata in `patch/_inbox/`. Compresso l'Archivio Log (Sessioni/Decisioni precedenti) per restare sotto le 150 righe nonostante l'aggiunta della lista findings 🟠/🟡 rimasti in Task Aperte — soglia 150 righe confermata valida, backlog grossi in un file dedicato dalla prossima volta che serve. Audit di chiusura (2° sotto-agente Opus, `git diff` sul lavoro non committato) prima del commit: trovati e confermati con grep 3 problemi nati dai fix appena scritti — `buildCompactCardDOM()` (index.html:4183) non applicava l'escaping allo stesso campo `punteggio_reale` già corretto altrove (il primo fix aveva coperto la riga segnalata, non il pattern — proprio quello che la nuova regola PATCH avrebbe dovuto prevenire), `evalPrompt` chiedeva un giudizio su "oggi" senza dire al modello che giorno fosse, la FAQ sul grafico ROI era rimasta vera solo prima del fix ROI. Tutti e 3 corretti e verificati dal vivo (nessun errore console). |

## Archivio Log
> Sessioni e decisioni più vecchie, spostate qui il 14-26/07/2026 per restare sotto le 150 righe — dettaglio ridotto, il codice/git history restano la fonte primaria per i dettagli tecnici.

### Sessioni precedenti
> Dettaglio completo nei messaggi di commit (`git log`) — qui solo l'essenziale non ovvio.
- **25/04–16/07/2026** — Sviluppo iniziale (Cerca Quote, dropdown bookmaker) → adottato workflow `CLAUDE.md`/PATCH/REGISTRA → code review completa (18 problemi, chiude invariante #4 escaping) + 13 bug minori/UI in sessione unica autorizzata → Filtro Data Storico, ricerca Calendario (incolla + skill `cerca-calendario`; primo test reale trovò nome/data inventati da un riepilogo aggregato, non da escaping) → fix escaping mancante in `verificaRisultato()`.
- **26/07–28/07/2026** — Avviato **Pronostick.Code** (satellite separato e reversibile, scartata estensione ibrida di `index.html` per rischio architetturale): fondamenta, dashboard, guida/FAQ (poi unificata), tracciamento soldi reali. Primo pronostico reale verificato VINTO (Musetti-Arnaldi) — lezione: la quota di mercato più accurata della stima interna.
- **20/08–25/08/2026** — Passo 3 (collegamento al meccanismo di manutenzione dei template) e primi 19 travasi recepiti (U-001, U-003, U-016–U-033), audit sotto-agente Opus dal secondo batch in poi.

### Decisioni precedenti
- **25/04–16/07/2026** — Proxy Netlify/BYOK, Firebase Firestore per sync, Haiku default Tier 1, single-file HTML (Principi Prodotto in `CLAUDE.md`); regole Firestore verificate solo via copia-incolla manuale (niente credenziali a Claude Code).
- **15/07/2026** — Roadmap Memoria AI a 4 step gated da soglie di pronostici verificati (spot-check → verifica per-mercato → statistiche aggregate → Tag Pattern), invece del Tag Pattern diretto — vedi Task Aperte.

> Bug risolti dalla code review 14/07/2026 (A1-A5, B1-B5, C2) — dettaglio completo nella voce "Sessioni precedenti" sopra e nel commit.

---

## Note Tecniche
- index.html: singolo file ~4900 righe, tutto inline
- Proxy Netlify timeout: 26s max (non aumentabile senza piano Pro)
- Non usare innerHTML per card DOM (preservare event listener)
- Attenzione virgolette singole in stringhe JS con HTML
- Python 3.12 e Node.js LTS installati in locale (14/07/2026) — server di anteprima disponibile con `.claude/launch.json` (`localhost:8080`), utile per testare modifiche prima del push
- Il tool di lettura file di Claude Code può mostrare `<\div>`/`<\span>` invece di `</div>`/`</span>` nel suo output per righe molto lunghe — è un artefatto di visualizzazione, non il contenuto reale del file. Verificare sempre con grep sul file prima di considerarlo un bug (falso allarme scoperto 14/07/2026)
