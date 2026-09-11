# Pronostick — Stato del Progetto
> Aggiorna questo file ogni sessione e ricaricalo nel progetto Claude sostituendo il precedente.
> Se supera le 150 righe, segnalalo e chiedi a Fabio come snellirlo prima di aggiornare.

---

## Stato Attuale

| Campo | Valore |
|-------|--------|
| **Ultimo aggiornamento** | 11/09/2026 |
| **Ultima sessione** | Chiuso il debito `U-065`: `AbortSignal.timeout(28000)` aggiunto a tutti gli 8 `fetch('/api/proxy')` di `index.html` (helper condivisi `proxyAbortSignal()`/`normalizeProxyError()`), test dal vivo in anteprima locale senza regressioni (comportamento reale su timeout ≥26s non testabile in locale, limite dichiarato) |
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

### Audit comparativo Pronostick/Pronostick.Code (09-10/09/2026) — tutti gli 8 🟠 e i 4 bloccanti risolti, vedi Task Completate
🟡 Minore (ancora aperti): Guida Calendario non cita l'import gratuito da skill (`:1596-1601` vs `:1846-1862`) — FAQ storico dice "salvato su Firebase", è `localStorage` (Firestore solo sync opzionale, `:1642`) — Guida di `dashboard.html` dice 4 filtri, il codice ne genera 5, manca Pareggio (`dashboard.html:275` vs `:578-584`) — sinonimi da uniformare o annotare come deroga: "Errori"/"Pattern" stesso elenco (`index.html:3905`), `importo_consigliato` con 2 etichette (`:4464,4559` vs `:4971,4995`), 4 nomi per "ricerca web attiva", `attesa` (index.html) vs `in_attesa` (dashboard.html) fra i due motori — codice morto `escapeAttr()` che non escapa nulla (`dashboard.html:344`) — `dashboard.html` legge i `.json` senza validazione per campo, uno status arbitrario sparisce dai conteggi (`:382-392`) — l'unica lezione documentata di Pronostick.Code (quota di mercato più accurata della stima) non è in nessuno dei due prompt, decidere se portarla (vedi Decisioni Prese 26/07/2026 → 28/07/2026) — nota "N esclusi dal ROI" in `dashboard.html` resta orfana a video su cartella vuota dopo una con dati (`dashboard.html:421-425` vs `470-482`) — grafico ROI con tutte le entry escluse mostra un punto verde piatto invece di "dati insufficienti" (`index.html:3873`, `dashboard.html:507`) — Guida dichiara senza condizioni che il badge ⚡ Value Bet "vale matematicamente la pena", ma con `quota_stimata` (AI, non bookmaker) il calcolo è circolare (`index.html:1551` vs `:2912`) — i pareggi restano fuori da Statistiche/ROI (`verified` filtra solo vinto/perso, `index.html:3846`), discrepanza ora più visibile avendo "Pareggio" un suo tab in Storico (trovato nell'audit di chiusura 10/09/2026).
> Risolti in sessione (10/09/2026, audit di chiusura): tile "In Attesa"/"Pareggio" stesso colore in `dashboard.html` — ora era anche un 🟠 Serio duplicato, corretto insieme al resto.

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
- [x] Passo 3 (template) + RECEPISCI di 19 travasi (U-001–U-033) in 3 sessioni (20-25/08/2026) — dettaglio in Archivio Log
- [x] RECEPISCI dei 44 travasi successivi (U-034–U-076, U-081): draft con audit sotto-agente Opus 5, ogni claim verificato con grep sul codice reale su entrambe le basi. 33 integrali, 4 parziali, 7 non applicabili, 1 debito di baseline lasciato fuori per scelta di Fabio. `U-065` ha rivelato un buco reale (8 `fetch('/api/proxy')` senza `AbortSignal`), fix rimandato a task dedicato (09/09/2026)
- [x] Audit comparativo Pronostick/Pronostick.Code (sotto-agente Opus) + test live: 4 bloccanti + 3 dall'audit di chiusura risolti (anti-invenzione risultato, escaping `catch` e `buildCompactCardDOM()`, soglia Value Bet, ROI allineato fra motori, `evalPrompt` senza data). PATCH: verifica a campione dei findings di un sotto-agente (10/09/2026)
- [x] Risolti tutti gli 8 finding 🟠 rimanenti dello stesso audit (10/09/2026): dropdown Modello AI (+ `WEB_SEARCH_DYNAMIC_MODELS` allineato), FAQ/dropdown default Haiku (+ bug reale: `<select>` non sincronizzato con `localStorage` dopo reload), pannello costi dinamico per modello (`MODEL_PRICING`, prezzi verificati su claude.com/pricing), Guida Cerca Quote/Allega file, 4° filtro Pareggio nello Storico, collisioni `var(--gold)` risolte (rischio MEDIO→arancio, pareggio→blu, lezioni→viola, su **entrambe** le basi di codice), `note_mancanti`/`lezioni_note` allineati fra i due motori **con istruzione esplicita al modello**, non solo il campo. REGISTRA con audit combinato (patch + chiusura, sotto-agente Opus): altri 3 Serio (testo rate-limit ancora consigliava Sonnet, stesso bug di colore mai portato in `dashboard.html`, moltiplicatore costi non derivato da prezzi reali) + 7 Minori corretti nello stesso giro. 2 nuove regole in `CLAUDE.md` (propagazione di un valore nuovo su tutte le strutture dati chiavate sullo stesso insieme; parità di schema JSON fra i due motori con istruzione al modello, non solo il campo)
- [x] Chiuso il debito `U-065` (11/09/2026): `AbortSignal.timeout(28000)` su tutti gli 8 `fetch('/api/proxy')` di `index.html`, con helper condivisi `proxyAbortSignal()` (guardia `typeof AbortSignal.timeout === 'function'`) e `normalizeProxyError()` (mappa `TimeoutError`/`AbortError` sul messaggio di timeout già esistente, senza duplicare la logica 8 volte — in 6 punti su 8 la mappatura sostituisce l'errore mostrato all'utente, nei 2 punti a degrado silenzioso già esistente — `fetchWebData()`, ricerca web di `verificaRisultato()` — resta solo il `signal`). Audit indipendente (sotto-agente Opus 5, sola lettura) prima del commit: nessun bloccante, 1 finding serio (testo pattern-trappola in `CLAUDE.md` rimasto stale sul vecchio stato "non corretto", sistemato) + alcuni minori (estesa la copertura try/catch di `callAI()`/`callProxy()` anche a `res.text()`, margine timeout alzato a 28s). Test dal vivo in anteprima locale: nessuna regressione sul percorso normale/errore — limite dichiarato sul comportamento reale a timeout ≥26s, non riproducibile senza la vera funzione Netlify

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
| 20-25/08/2026 | Passo 3 (template) + RECEPISCI di 19 travasi (U-001–U-033), 2 debiti di baseline colmati per scelta di Fabio | Dettaglio in Archivio Log/Decisioni precedenti |
| 09/09/2026 | Recepiti i 44 travasi successivi (U-034–U-076, U-081), draft prodotto da un sotto-agente Opus 5. Fix di `U-065` (AbortSignal) rimandato a task dedicato invece di essere applicato subito | Scala mai testata prima — delegare l'intero draft a un sotto-agente ha tenuto la sessione principale gestibile; Limite di complessità per sessione ha separato la regola (scritta subito) dal fix (rimandato) |
| 10/09/2026 | Una giocata vinta senza `quota_reale` è ora **esclusa** dal calcolo ROI/grafico in entrambi i motori (invece di stimarla), con nota visibile del numero di esclusi | "Un fallback silenzioso è più pericoloso di un errore esplicito" — le due stime silenziose precedenti mostravano a Fabio due ROI diversi sugli stessi dati, su soldi reali |
| 10/09/2026 | `MODEL_PRICING` memorizza i prezzi $/MTok reali per modello, non un moltiplicatore già calcolato — il moltiplicatore si deriva a runtime | Trovato dall'audit di chiusura: un moltiplicatore salvato da solo non dà modo a una riverifica futura (controllo 30gg) di sapere se il prezzo assunto è ancora giusto |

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
| 09-10/09/2026 (parte 1) | RIEPILOGO, poi RECEPISCI dei 44 travasi pendenti (U-034–U-076, U-081) — dettaglio in Archivio Log. Poi audit comparativo Pronostick/Pronostick.Code richiesto da Fabio: sotto-agente Opus (`Plan`, sola lettura), test live di `index.html`, 4 bloccanti + 3 dall'audit di chiusura risolti (rischio soldi reali: anti-invenzione risultato, escaping `catch`/`buildCompactCardDOM()`, soglia Value Bet, ROI allineato fra motori, `evalPrompt` senza data). PATCH: verifica a campione dei findings di un sotto-agente prima di presentarli come confermati, depositata per il template. |
| 10/09/2026 (parte 2) | Risolti uno per uno tutti gli 8 finding 🟠 rimasti dall'audit comparativo (dropdown Modello AI + `WEB_SEARCH_DYNAMIC_MODELS`, FAQ/dropdown default Haiku + bug sync `<select>`, pannello costi dinamico per modello con prezzi verificati su claude.com/pricing, Guida Cerca Quote/Allega file, 4° filtro Pareggio in Storico, collisioni `var(--gold)`, `note_mancanti`/`lezioni_note` allineati fra i due motori) — ciascuno testato dal vivo. REGISTRA: Fase 1 → 2 PATCH proposte e approvate (valore nuovo in un insieme categorico → grep su un membro esistente, non sul nuovo; parità di schema JSON fra i due motori con istruzione al modello). Toccando una sezione condivisa con più patch nello stesso turno → audit combinato (patch + chiusura) su sotto-agente Opus, eccezione "a ridosso della chiusura" (REGISTRA già in corso, nessun lavoro sostanziale dopo). Spot-check dei 3 Serio prima di agire: 2 confermati, 1 (moltiplicatore costi "anomalo") smentito dal fetch pricing già fatto in sessione — corretta comunque la critica strutturale (memorizzare prezzi, non solo il rapporto). Applicati 3 Serio + 7 Minori nello stesso giro, tutti testati dal vivo (`index.html` e `dashboard.html`), zero errori console. |
| 11/09/2026 | Chiuso il debito `U-065` rimandato dal RECEPISCI del 09/09: `AbortSignal.timeout(28000)` su tutti gli 8 `fetch('/api/proxy')`, con 2 helper condivisi (`proxyAbortSignal()`/`normalizeProxyError()`) invece di duplicare la guardia/mappatura 8 volte. Fix singolo e localizzato, nessuna escalation di modello. Test dal vivo in anteprima locale (pulsante Testa chiave + verifica console/helper): nessuna regressione, comportamento reale sul timeout non testabile senza la vera funzione Netlify — limite dichiarato. REGISTRA: Fase 1 PATCH senza nulla di non banale da segnalare; prima del commit, audit indipendente (sotto-agente Opus 5, sola lettura) — nessun bloccante, spot-check confermato su 3 finding (CLAUDE.md rimasto stale sul vecchio stato "non corretto"; `try/catch` di `callAI()`/`callProxy()` non copriva `res.text()`; ordine cronologico di una riga in `pronostick_sicurezza.md`), tutti corretti nello stesso giro. |

## Archivio Log
> Sessioni e decisioni più vecchie, spostate qui il 14-26/07/2026 per restare sotto le 150 righe — dettaglio ridotto, il codice/git history restano la fonte primaria per i dettagli tecnici.

### Sessioni precedenti
> Dettaglio completo nei messaggi di commit (`git log`) — qui solo l'essenziale non ovvio.
- **25/04–16/07/2026** — Sviluppo iniziale (Cerca Quote, dropdown bookmaker) → adottato workflow `CLAUDE.md`/PATCH/REGISTRA → code review completa (18 problemi, chiude invariante #4 escaping) + 13 bug minori/UI in sessione unica autorizzata → Filtro Data Storico, ricerca Calendario (incolla + skill `cerca-calendario`; primo test reale trovò nome/data inventati da un riepilogo aggregato, non da escaping) → fix escaping mancante in `verificaRisultato()`.
- **26/07–28/07/2026** — Avviato **Pronostick.Code** (satellite separato e reversibile, scartata estensione ibrida di `index.html` per rischio architetturale): fondamenta, dashboard, guida/FAQ (poi unificata), tracciamento soldi reali. Primo pronostico reale verificato VINTO (Musetti-Arnaldi) — lezione: la quota di mercato più accurata della stima interna.
- **20/08–25/08/2026** — Passo 3 (collegamento al meccanismo di manutenzione dei template) e primi 19 travasi recepiti (U-001, U-003, U-016–U-033), audit sotto-agente Opus dal secondo batch in poi.
- **09/09/2026** — RECEPISCI dei 44 travasi successivi (U-034–U-076, U-081), draft delegato a sotto-agente Opus 5 con verifica grep su entrambe le basi di codice. `U-065` ha rivelato un buco reale (8 `fetch('/api/proxy')` senza `AbortSignal`), regola recepita subito, fix rimandato.
- **09-10/09/2026** — Audit comparativo Pronostick/Pronostick.Code (sotto-agente Opus, sola lettura) + test live: 4 bloccanti + 3 dall'audit di chiusura risolti nella stessa sessione. Sessione successiva: risolti tutti gli 8 finding 🟠 rimasti (dropdown/costi/Guida/filtro Pareggio/colori/schema AI dei due motori), REGISTRA con audit combinato (patch + chiusura) che ha trovato altri 3 Serio + 7 Minori, corretti nello stesso giro — 2 nuove regole in `CLAUDE.md`.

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
- **Ultima verifica modelli/prezzi Anthropic: 10/09/2026** — model ID nel dropdown Menu ⚙️ e prezzi $/MTok in `MODEL_PRICING` (`index.html`), controllati su claude.com/pricing. Controllo automatico ogni sessione (soglia 30 giorni) in `CLAUDE.md` → `⚡ REGOLA DI AVVIO`. Aggiornare questa data ad ogni riverifica, anche se non cambia nulla
