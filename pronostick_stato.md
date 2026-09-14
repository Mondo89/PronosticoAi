# Pronostick — Stato del Progetto
> Aggiorna questo file ogni sessione e ricaricalo nel progetto Claude sostituendo il precedente.
> Nessun tetto fisso di righe: la leggibilità si mantiene comprimendo le voci più vecchie in Archivio Log, **mai cancellandole senza lasciare traccia**. (A differenza del template — nessuna soglia, perché `[nome]_stato.md` non è caricato ad ogni sessione — qui la `⚡ REGOLA DI AVVIO` legge i `.md` ad ogni apertura: il criterio sotto resta per la leggibilità umana quando il file si apre direttamente, non per il costo di contesto.) `Stato Attuale`/`Focus Attuale`/`Task Aperte`/`Bug Noti` restano sempre compatti per costruzione (stato vivo, non registro). `Log Sessioni`/`Task Completate`/`Decisioni Prese` sono registri che crescono per natura: tengono al massimo le **6 voci più recenti** ciascuno — oltre, la voce più vecchia va compressa (non eliminata) in una riga di sintesi nella sottosezione corrispondente di Archivio Log (`Sessioni precedenti`/`Task completate precedenti`/`Decisioni precedenti`), che riporta almeno **data + cosa + l'eventuale motivazione/decisione** — il succo, non il dettaglio tecnico completo (quello resta in `git log`). Il controllo scatta ad ogni `REGISTRA` (vedi `CLAUDE.md` → Checklist obbligatoria), ma vale anche per un aggiornamento manuale del file: chi tocca uno dei tre registri verifica la soglia prima di chiudere. Il criterio è sul numero di voci, non sulla lunghezza di ognuna: una voce densa di dettaglio tecnico è preferibile a una vaga, ed è la compressione a tenerla sotto controllo nel tempo — non è un tetto rigido da riempire fino a 6: comprimere anche di più in un colpo solo va bene, purché ogni voce rimossa lasci una riga di sintesi.

---

## Stato Attuale

| Campo | Valore |
|-------|--------|
| **Ultimo aggiornamento** | 14/09/2026 |
| **Ultima sessione** | Repository messo in pausa: lavoro attivo spostato su `Pronostick.Code`, ora repository separato (`github.com/Mondor89/Pronostick.Code`) e registrato in Template Claude; audit di chiusura sull'integrità dello split superato — vedi Focus Attuale, Decisioni Prese e Log Sessioni |
| **Deploy** | https://pronostick.netlify.app/ |
| **GitHub** | Mondor89/Pronostick |
| **Tier Anthropic** | Tier 1 (modello consigliato: Haiku) |

---

## Focus Attuale
**In pausa dal 14/09/2026** — per decisione di Fabio, questo repository (il motore via API Anthropic a
pagamento) resta online com'è ma non si lavora più qui: il lavoro attivo si è spostato su
**Pronostick.Code** (`github.com/Mondor89/Pronostick.Code`), ora repository separato e indipendente,
non più una sotto-cartella di questo. Nessun automatismo di rientro: Fabio deciderà quando e se
riprendere Pronostick, con un criterio di validazione concordato sul motore Code (vedi lì,
`pronosticocode_stato.md` → Focus Attuale). Dettaglio della decisione in Decisioni Prese, 14/09/2026.

App funzionante e deployata, nessun bug noto aperto al momento della pausa. Roadmap Memoria AI (vedi
Task Aperte) ancora ferma al primo gradino — confermato il 12/09/2026: **zero** pronostici verificati
nello Storico dell'app reale. Nota di chiarimento: l'etichetta "BETA" visibile nell'header di
`index.html` è solo un badge UI dell'app stessa, non una versione/deploy separato. Dettaglio delle
sessioni 15-16/07/2026 (ricerca calendario, fix escaping Verifica Risultato) in Archivio Log/Sessioni
precedenti sotto.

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

> **Repository in pausa dal 14/09/2026** — le task sotto restano aperte ma non attive; vedi Focus
> Attuale. La roadmap di Pronostick.Code (motore Claude Code) è migrata al repository separato,
> non più elencata qui.

### Priorità Alta — roadmap Memoria AI (analisi 15/07/2026, in ordine di esecuzione — in pausa)
- [ ] Spot-check affidabilità della verifica automatica (confrontare a mano 5-6 `verifica.nota_apprendimento` col risultato reale) — appena si arriva a 5-6 pronostici verificati. Prerequisito: oggi (15/07/2026) la pipeline di verifica (auto-giudizio AI su web search) non è mai stata validata contro un riscontro umano
- [ ] Estendere la verifica ai singoli mercati (oggi giudica solo `pronostico_principale`, non i mercati Over/Under/1X2/GG in `entry.mercati`) — da fare PRIMA di qualsiasi statistica per-mercato, altrimenti quel dato resta incalcolabile
- [ ] Statistiche di calibrazione aggregate nel prompt (bucket confidenza + bias per sport/mercato, riusando i dati già in `renderStats()`/`renderBiasPanel()` invece delle sole 8 "lezioni" testuali di `buildMemory()`) — quando si arriva a ~15-20 pronostici verificati. Alternativa più semplice al Tag Pattern, da provare prima
- [ ] Sistema Tag Pattern completo per AI Memory — con 30+ pronostici verificati, **solo se** il passo sopra si rivela insufficiente
- [ ] Upgrade modello a Sonnet quando Tier 2 (≥$40 spesi)

---

## Task Completate
> Le voci più vecchie sono compresse in Archivio Log quando superano le 6 voci recenti (criterio in header del file).
- [x] Verificate a mano tutte le 15 righe segnalate dal controllo `[5]` di `check-known-bug-patterns.sh` (12/09/2026): tutti falsi positivi — `innerHTML=''` per svuotare un contenitore (6 casi), messaggi statici senza dati utente/AI interpolati (9 casi), o valori interni calcolati (settimana ISO, conteggi) nel caso restante. Nessun gap di escaping reale trovato, nessuna modifica al codice necessaria. Audit indipendente a posteriori (sotto-agente `Explore`, Opus 5, sola lettura) su segnalazione di Fabio — proposta di audit di chiusura inizialmente saltata giudicando la sessione solo-documentazione, corretto come gap di applicazione della regola (vedi Decisioni Prese): confermate tutte e 15, incluso il caso più delicato (riga 4273, verificata l'intera catena `g.label`→`isoW`/`range`→`getISOWeek()`/`getWeekRange()`, solo numeri/date interne)
- [x] Chiuso il debito `U-065` (11/09/2026): `AbortSignal.timeout(28000)` su tutti gli 8 `fetch('/api/proxy')` di `index.html`, con helper condivisi `proxyAbortSignal()` (guardia `typeof AbortSignal.timeout === 'function'`) e `normalizeProxyError()` (mappa `TimeoutError`/`AbortError` sul messaggio di timeout già esistente, senza duplicare la logica 8 volte — in 6 punti su 8 la mappatura sostituisce l'errore mostrato all'utente, nei 2 punti a degrado silenzioso già esistente — `fetchWebData()`, ricerca web di `verificaRisultato()` — resta solo il `signal`). Audit indipendente (sotto-agente Opus 5, sola lettura) prima del commit: nessun bloccante, 1 finding serio (testo pattern-trappola in `CLAUDE.md` rimasto stale sul vecchio stato "non corretto", sistemato) + alcuni minori (estesa la copertura try/catch di `callAI()`/`callProxy()` anche a `res.text()`, margine timeout alzato a 28s). Test dal vivo in anteprima locale: nessuna regressione sul percorso normale/errore — limite dichiarato sul comportamento reale a timeout ≥26s, non riproducibile senza la vera funzione Netlify
- [x] Risolti tutti gli 11 finding 🟡 Minori residui dell'audit comparativo (11/09/2026): Guida Calendario cita l'import gratuito da skill, FAQ storico corretta (localStorage, non Firebase), Guida `dashboard.html` allineata a 5 filtri, sinonimi UI uniformati ("Altro errore" invece di "Pattern", "Quanto mettere" invece di "Importo consigliato") o annotati come deroga esplicita in codice (`importo_consigliato` testo vs numero fra schemi AI diversi, `attesa`/`in_attesa` fra i due motori — dati già persistiti, non rinominabili senza migrazione), badge "LIVE"/"STORICO" uniformato a "DATI LIVE"/"DATI STORICI", rimosso codice morto `escapeAttr()`, `dashboard.html` valida ora lo status letto dai `.json` (normalizza a `in_attesa` con avviso invece di sparire dai conteggi), nota "N esclusi dal ROI" non resta più orfana su cartella vuota, grafico ROI mostra "dati insufficienti" invece di un punto piatto quando tutte le vincite mancano di quota reale (in entrambi i motori), lezione "quota di mercato più affidabile della stima" aggiunta a entrambi i prompt AI (motivata come principio generale di mercato, non dal singolo campione), pareggi ora inclusi come puntata persa in Statistiche/ROI (in entrambi i motori, decisione di Fabio). Test dal vivo in anteprima locale (dati sintetici via localStorage/variabile globale) su entrambi i motori, nessuna regressione
- [x] Audit di chiusura (sotto-agente Opus 5) sui fix sopra: 2 Serio + 5 Minori trovati e corretti nello stesso giro (11/09/2026). Serio: (1) `dashboard.html` normalizzava `status` non riconosciuto **in-place** sull'oggetto poi serializzato da `writeEntry()` — un salvataggio successivo (Importo/Quota) avrebbe cancellato il valore originale dal `.json` — corretto separando normalizzazione-in-lettura (`normalizedStatus()`) da dato persistito, mai mutato; (2) `renderRoiChart()` in `index.html` distruggeva permanentemente `<canvas id="roiChart">` quando mostrava "dati insufficienti" — il grafico non tornava più visibile fino a un reload, anche inserendo dati validi dopo — corretto ricreando il canvas da un wrapper stabile a inizio funzione, nuova regola pattern-trappola in `CLAUDE.md`. Minori: guida "Come Giocarla" ancora su "Importo consigliato" invece di "Quanto mettere", guida Value Bet non citava le quote reali trovate via web search come terza fonte valida, `renderBiasPanel()` escludeva ancora PAREGGIO dagli errori (incoerente con la stessa scelta appena fatta in Statistiche/ROI), sotto-testo "% win rate" non segnalava che il denominatore ora include i pareggi, file legacy senza campo `status` generavano un avviso rosso invece del fallback silenzioso legittimo — tutti corretti e testati dal vivo
- [x] RECEPISCI dei 6 travasi pendenti (U-086, U-088, U-090, U-091, U-092, U-093, 11/09/2026): `U-086` (controllo automatico su frase esatta è fragile — usare un'ancora stabile), `U-088` (nominare il livello di impegno col nome esatto, mai una parafrasi), `U-090` (salvare in memoria persistente l'ultimo modello/livello come ipotesi di partenza, mai come sostituto della verifica) nuovi in *Gestione modello*/*Principi di debug*; `U-091` già presente verbatim (nato da una sessione Pronostick precedente, solo ID aggiunto); `U-092` e `U-093` estendono due bullet pattern-trappola già scritti in questo progetto (danno collaterale ai "fratelli" DOM nell'`innerHTML` di fallback; causa tecnica corretta — CORS, non "JS non eseguito" — sullo snapshot `file://`, rimosso un rimando rotto al `PostToolUse` hook). Audit indipendente (sotto-agente `Plan`, Opus 5, sola lettura) prima della chiusura: 5 ID OK, 1 finding minore su `U-090` (una frase citata come "qui sopra" che in realtà parafrasava, non citava, il blockquote — verificato con grep e corretto). Audit di chiusura REGISTRA saltato su valutazione esplicita: nessuna modifica successiva a quella già coperta dall'audit appena fatto
- [x] Sostituito il limite fisso di 150 righe in `pronostick_stato.md` con un criterio meccanico (11/09/2026): i tre registri che crescono (`Log Sessioni`/`Task Completate`/`Decisioni Prese`) tengono al massimo le 6 voci più recenti, oltre la voce più vecchia si comprime (mai cancella) in una riga di sintesi sotto Archivio Log — nuova riga nella checklist REGISTRA di `CLAUDE.md`. Audit indipendente (sotto-agente `Plan`, Opus 5, sola lettura, 1 istanza): 10 finding, 4 Seri (la prima applicazione aveva cancellato 11 voci di `Task Completate` senza riga di sintesi, mancava la sottosezione "Task completate precedenti" in Archivio Log, 2 rimandi orfani pre-esistenti "Archivio Log/Decisioni Prese"→"Decisioni precedenti", criterio di sintesi non specificato) — tutti corretti nello stesso giro con spot-check diretto sui file prima di applicare. REGISTRA Fase 1: 1 PATCH non banale (verificato contro la baseline del template — nessuna soglia di righe lì, perché `[nome]_stato.md` non è caricato ad ogni sessione — non applicabile 1:1 a Pronostick per via della `⚡ REGOLA DI AVVIO`), applicata come chiarimento nell'header

---

## Bug Noti

- [ ] `setTimeout(initGiocataSports, 50)` in `index.html:2780` — attesa fissa invece del segnale reale di readiness (`DOMContentLoaded` o ordine di caricamento script). Funziona quasi sempre, non ha mai dato problemi osservati — trovato per applicazione di U-033 (25/08/2026), non ancora corretto, priorità bassa.

I bug precedenti sono compressi in Archivio Log (chiusi tutti in sessione del 14/07/2026).

---

## Decisioni Prese
> Aggiorna ad ogni sessione. Serve a non ripercorrere strade già valutate. Le decisioni più vecchie/consolidate sono in Archivio Log.

| Data | Decisione | Motivazione |
|------|-----------|--------------|
| 11/09/2026 | Il pareggio conta ora come puntata persa in Statistiche/ROI (entrambi i motori) — prima era escluso silenziosamente | Per una scommessa 1X2 standard il pareggio (se non era l'esito puntato) è una puntata persa a tutti gli effetti; l'app non modella scommesse void/push, quindi "perso" è l'approssimazione corretta per il caso comune. Decisione di Fabio su proposta esplicita |
| 11/09/2026 | Aggiunta a entrambi i prompt AI l'istruzione di dare più peso a una quota bookmaker reale rispetto alla stima interna, quando disponibile | Principio generale di efficienza di mercato (una quota reale aggrega le puntate di migliaia di scommettitori), non dedotto dal singolo pronostico verificato di Pronostick.Code — campione troppo piccolo per giustificarlo da solo. Decisione di Fabio su proposta esplicita |
| 11/09/2026 | Sostituito il tetto fisso di 150 righe in `pronostick_stato.md` con un criterio meccanico: i tre registri comprimono (mai cancellano) la voce più vecchia in Archivio Log quando superano le 6 voci recenti | Il numero fisso non scalava con la crescita del progetto (Pronostick.Code, ciclo travasi/audit); un audit indipendente (Opus 5) ha trovato che la prima applicazione aveva cancellato invece di comprimere, corretto nello stesso giro. Verificato anche contro la baseline del template (nessuna soglia lì, perché il file non è caricato ad ogni sessione) — non applicabile 1:1 a Pronostick per via della `⚡ REGOLA DI AVVIO` |
| 12/09/2026 | L'obbligo di proporre un audit indipendente in chiusura REGISTRA vale anche quando l'unico lavoro sostanziale della sessione è una conclusione di sicurezza/escaping, non solo quando codice/regole/config sono stati modificati | Fabio ha segnalato che il commit di questa sessione era partito senza proposta di audit — il criterio letterale ("codice/regole/config modificati") escludeva proprio il caso che la regola dovrebbe coprire, una conclusione di sicurezza non riverificata da nessun altro. Audit fatto a posteriori (confermato, nessuna divergenza), correzione salvata anche in memoria persistente Claude Code |
| 14/09/2026 | Pronostick.Code diventa repository indipendente (`github.com/Mondor89/Pronostick.Code`), non più sotto-cartella di questo repo. Pronostick (questo repo, motore via API) resta online ma **in pausa**: nessun aggiornamento attivo finché Fabio non decide di riprenderlo, senza criterio di rientro automatico | Fabio: concentrare il lavoro in un solo posto ("sessioni Code collegate direttamente all'app"), riprendere Pronostick solo a un punto di maturità del motore Code concordato (volume minimo 15-20 pronostici verificati, ROI reale + coerenza ragionamento — dettaglio in `Pronostick.Code/pronosticocode_stato.md`). Repository non rinominato: resta congelato con la sua identità, nessun rischio per il deploy live |
| 14/09/2026 | La sezione "Evolvere questo progetto" di `CLAUDE.md` ora impone di registrare un nuovo progetto derivato nella tabella "Il perimetro" di `Template Claude\docs\registro_travasi.md` (in una sessione dedicata lì) e di verificare con un diff che i file copiati corrispondano all'originale, prima di considerare lo split concluso | Gap reale vissuto in prima persona: lo split di Pronostick.Code è stato eseguito seguendo la procedura esistente, ma nessun passo imponeva la registrazione — fatta solo perché Fabio l'ha chiesta esplicitamente dopo. Patch applicata qui e depositata per il template (`AMBITO: da portare nel template`) |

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
| 11/09/2026 (parte 1) | Chiuso il debito `U-065` rimandato dal RECEPISCI del 09/09: `AbortSignal.timeout(28000)` su tutti gli 8 `fetch('/api/proxy')`, con 2 helper condivisi (`proxyAbortSignal()`/`normalizeProxyError()`) invece di duplicare la guardia/mappatura 8 volte. Fix singolo e localizzato, nessuna escalation di modello. Test dal vivo in anteprima locale (pulsante Testa chiave + verifica console/helper): nessuna regressione, comportamento reale sul timeout non testabile senza la vera funzione Netlify — limite dichiarato. REGISTRA: Fase 1 PATCH senza nulla di non banale da segnalare; prima del commit, audit indipendente (sotto-agente Opus 5, sola lettura) — nessun bloccante, spot-check confermato su 3 finding (CLAUDE.md rimasto stale sul vecchio stato "non corretto"; `try/catch` di `callAI()`/`callProxy()` non copriva `res.text()`; ordine cronologico di una riga in `pronostick_sicurezza.md`), tutti corretti nello stesso giro. |
| 11/09/2026 (parte 2) | Risolti gli 11 finding 🟡 Minori residui dell'audit comparativo, raggruppati in un'unica sessione su scelta esplicita di Fabio (nonostante l'eterogeneità: doc, sinonimi, codice morto, validazione dati, grafico ROI, prompt AI, calcolo ROI). Corretto un mio errore di conteggio in chiusura sessione (avevo detto "3 residui", erano 11 — segnalato e corretto prima di procedere). Due dei findings erano decisioni di prodotto, non bug: chiesta esplicita raccomandazione a Fabio e sua conferma prima di implementare (lezione mercato-vs-stima nei prompt AI; pareggio=perso nel ROI, applicato a entrambi i motori per parità). Tutti gli altri 9 corretti direttamente (documentazione, sinonimi uniformati o annotati come deroga esplicita in codice, codice morto rimosso, validazione status in `dashboard.html`, grafico ROI "dati insufficienti"). Test dal vivo su entrambi i motori con dati sintetici iniettati via localStorage/variabile globale (bypassando il picker nativo non automatizzabile) — un tab di anteprima aperto su `file://` si è rivelato uno snapshot statico non eseguibile, risolto servendo la pagina dal server Python già attivo. |
| 11/09/2026 (parte 3) | RIEPILOGO, poi `RECEPISCI` dei 6 travasi pendenti individuati al controllo di apertura (U-086, U-088, U-090, U-091, U-092, U-093 — confronto per identificatore contro il registro, non ce n'erano altri oltre U-081 per il template APP). Applicati in `CLAUDE.md`: 3 nuovi (Gestione modello/Principi di debug), 1 già presente (solo ID aggiunto), 2 estensioni di bullet propri di Pronostick. Audit indipendente (sotto-agente `Plan`, Opus 5, sola lettura, 1 istanza) prima della chiusura: 5 ID OK, 1 finding minore corretto (citazione parafrasata presentata come letterale in U-090). Sessione tenuta separata dal prossimo task su valutazione esplicita (Limite di complessità per sessione) — nessun lavoro applicativo in questa sessione oltre al RECEPISCI. Audit di chiusura REGISTRA saltato: le uniche modifiche della sessione sono le stesse già coperte dall'audit indipendente appena fatto. |
| 11/09/2026 (parte 4) | Discussione su richiesta di Fabio: il limite fisso di 150 righe in `pronostick_stato.md` giudicato non scalabile con la crescita del progetto (Pronostick.Code, ciclo travasi/audit) — proposta a parole prima di scrivere codice, come da regola sulle domande aperte. Sostituito con criterio meccanico (6 voci recenti per `Log Sessioni`/`Task Completate`/`Decisioni Prese`, oltre si comprime in Archivio Log, mai si cancella) in `CLAUDE.md` (nuova riga checklist REGISTRA) e nell'header di `pronostick_stato.md`, applicato subito su richiesta di Fabio. Audit indipendente (sotto-agente `Plan`, Opus 5, sola lettura, 1 istanza): 10 finding — 4 Seri (prima applicazione aveva cancellato 11 voci senza riga di sintesi, mancava la sottosezione "Task completate precedenti" in Archivio Log, 2 rimandi orfani pre-esistenti, criterio di sintesi non specificato), spot-check diretto sui file prima di correggere tutti nello stesso giro. REGISTRA: Fase 1 PATCH, 1 finding non banale (verifica contro la baseline del template, che non ha soglia per lo stesso file per un motivo diverso — non applicabile 1:1 qui), applicato come chiarimento nell'header. |
| 12/09/2026 | RIEPILOGO (1 patch in attesa nel template — non di Pronostick — nessun travaso mancante). Verificate a mano le 15 righe di `check-known-bug-patterns.sh` [5]: tutti falsi positivi, task Priorità Bassa chiusa. Verificata la soglia Roadmap Memoria AI su richiesta esplicita (regola sulle task gated da dati non osservabili): confermato 0 pronostici verificati nello Storico reale, task resta bloccata. Discussione (nessun codice) su richiesta di Fabio: chiarito che Pronostick (badge "BETA" nell'header, solo etichetta UI) e Pronostick.Code sono due basi di codice/dataset indipendenti per costruzione, allineate solo dallo stesso workflow `CLAUDE.md`/REGISTRA — nessun sync automatico di dati o logica tra i due. |
| 14/09/2026 | Discussione su richiesta di Fabio: confronto onesto tra i due motori (modello diverso, single-shot vs agentico) su domanda esplicita "sii schietto". Proposta e concordata la messa in pausa di questo repository a favore di un lavoro concentrato su Pronostick.Code, con criteri di validazione del motore Code (volume 15-20 pronostici verificati, ROI reale + coerenza ragionamento). Eseguito lo split in repository separato `Mondor89/Pronostick.Code` (cartella copiata, nuovo `CLAUDE.md`/stato dedicati, git init + push su repo creato da Fabio) — dettaglio completo in `Pronostick.Code/pronosticocode_stato.md`. Rimossa la cartella `Pronostick.Code/` e la skill `analizza-locale` da questo repo, aggiornati `.gitignore`, `CLAUDE.md` (sezione dedicata sostituita con rimando al repo nuovo, struttura file aggiornata) e questo file per riflettere la pausa. Nessuna escalation di modello (Sonnet 5 medio, lavoro di ristrutturazione già pianificato nei turni precedenti). Su richiesta di Fabio, registrato Pronostick.Code nella tabella "Il perimetro" di Template Claude — fatto da una sessione dedicata aperta lì (mai da questa, per lo stesso principio di non modificare i template da fuori), verificato qui con `grep` che la riga sia coerente e corretta. REGISTRA: Fase 1 trovata 1 PATCH non banale (la sezione "Evolvere questo progetto" non imponeva quel passo di registrazione — gap reale appena vissuto), applicata e depositata per il template. Audit di chiusura su richiesta esplicita di Fabio (sotto-agente `Explore`, Opus 5, 1 istanza, sola lettura): verificata l'integrità dello split fra i due repository (diff byte-per-byte dei file copiati, nessun riferimento pendente, nessun segreto, entrambi funzionanti e autosufficienti) — PASS, 2 note archivistiche innocue (skill v1.2 mai committata nel repo vecchio prima della rimozione; JSON storico senza baseline verificabile perché gitignored), nessuna azione richiesta. Spot-check di 2 finding del sotto-agente confermati esatti prima di accettarli. |

## Archivio Log
> Sessioni e decisioni più vecchie, compresse qui man mano che `Log Sessioni`/`Task Completate`/`Decisioni Prese` superano le 6 voci recenti (criterio in header del file) — dettaglio ridotto, il codice/git history restano la fonte primaria per i dettagli tecnici.

### Sessioni precedenti
> Dettaglio completo nei messaggi di commit (`git log`) — qui solo l'essenziale non ovvio.
- **25/04–16/07/2026** — Sviluppo iniziale (Cerca Quote, dropdown bookmaker) → adottato workflow `CLAUDE.md`/PATCH/REGISTRA → code review completa (18 problemi, chiude invariante #4 escaping) + 13 bug minori/UI in sessione unica autorizzata → Filtro Data Storico, ricerca Calendario (incolla + skill `cerca-calendario`; primo test reale trovò nome/data inventati da un riepilogo aggregato, non da escaping) → fix escaping mancante in `verificaRisultato()`.
- **26/07–28/07/2026** — Avviato **Pronostick.Code** (satellite separato e reversibile, scartata estensione ibrida di `index.html` per rischio architetturale): fondamenta, dashboard, guida/FAQ (poi unificata), tracciamento soldi reali. Primo pronostico reale verificato VINTO (Musetti-Arnaldi) — lezione: la quota di mercato più accurata della stima interna.
- **20/08–25/08/2026** — Passo 3 (collegamento al meccanismo di manutenzione dei template) e primi 19 travasi recepiti (U-001, U-003, U-016–U-033), audit sotto-agente Opus dal secondo batch in poi.
- **09/09/2026** — RECEPISCI dei 44 travasi successivi (U-034–U-076, U-081), draft delegato a sotto-agente Opus 5 con verifica grep su entrambe le basi di codice. `U-065` ha rivelato un buco reale (8 `fetch('/api/proxy')` senza `AbortSignal`), regola recepita subito, fix rimandato.
- **09-10/09/2026** — Audit comparativo Pronostick/Pronostick.Code (sotto-agente Opus, sola lettura) + test live: 4 bloccanti + 3 dall'audit di chiusura risolti nella stessa sessione — patch depositata per il template su verificare a campione i findings di un sotto-agente prima di presentarli come confermati (poi diventata `U-091`). Sessione successiva: risolti tutti gli 8 finding 🟠 rimasti (dropdown/costi/Guida/filtro Pareggio/colori/schema AI dei due motori), REGISTRA con audit combinato (patch + chiusura) che ha trovato altri 3 Serio + 7 Minori, corretti nello stesso giro — 2 nuove regole in `CLAUDE.md`.
- **10/09/2026 (parte 2)** — Risolti tutti gli 8 finding 🟠 rimasti dall'audit comparativo (dropdown Modello AI, costi dinamici, Guida, filtro Pareggio, colori, schema AI dei due motori), testati dal vivo. REGISTRA con 2 PATCH approvate (valore nuovo in insieme categorico, parità schema JSON fra motori) e audit combinato (patch + chiusura, 3 Serio + 7 Minori corretti).

### Task completate precedenti
> Voci compresse da `Task Completate` quando superavano le 6 recenti — dettaglio completo in `git log`.
- **14/07–16/07/2026** — Fondamenta prodotto consegnate: dropdown 16 sport + mercati dinamici + pannello costi + Cerca Quote + AI Memory, cartella locale collegata a GitHub, workflow `CLAUDE.md`/`pronostick_sicurezza.md` adottato (vedi anche Sessioni precedenti sopra).
- **09-10/09/2026** — Audit comparativo, dettaglio fixes: sicurezza (anti-invenzione risultato, escaping `catch`/`buildCompactCardDOM()`) tracciati in `pronostick_sicurezza.md`; prodotto — soglia Value Bet, ROI allineato fra motori, `evalPrompt` senza data, dropdown Modello AI + `WEB_SEARCH_DYNAMIC_MODELS` allineato, bug sync `<select>` Haiku dopo reload, `MODEL_PRICING` con prezzi reali, collisioni colore risolte (rischio MEDIO→arancio, pareggio→blu, lezioni→viola), `note_mancanti`/`lezioni_note` allineati fra motori con istruzione esplicita al modello.

### Decisioni precedenti
- **25/04–16/07/2026** — Proxy Netlify/BYOK, Firebase Firestore per sync, Haiku default Tier 1, single-file HTML (Principi Prodotto in `CLAUDE.md`); regole Firestore verificate solo via copia-incolla manuale (niente credenziali a Claude Code).
- **15/07/2026** — Roadmap Memoria AI a 4 step gated da soglie di pronostici verificati (spot-check → verifica per-mercato → statistiche aggregate → Tag Pattern), invece del Tag Pattern diretto — vedi Task Aperte.
- **26/07/2026** — Avviato **Pronostick.Code** come satellite separato e reversibile (scartata un'estensione ibrida dentro `index.html` per rischio architetturale); esteso a soldi reali (`importo_giocato`/`quota_reale`/KPI/ROI) dopo che Fabio ha chiarito di usarlo con soldi veri, non solo come laboratorio — dettaglio in Sessioni precedenti sopra.
- **26/07/2026** — 2 patch a `CLAUDE.md` da gap reali della sessione: *Gestione modello* (chiedere sempre il modello/impegno attuale prima di proporre un'escalation) e *Definizione "funzionalità completata"* (dialoghi nativi del SO vanno sempre testati a mano).
- **20-25/08/2026** — Passo 3 (collegamento al meccanismo di manutenzione dei template) + RECEPISCI di 19 travasi (U-001–U-033), 2 debiti di baseline colmati per scelta di Fabio — dettaglio in Sessioni precedenti sopra.
- **09/09/2026** — Recepiti i 44 travasi successivi (U-034–U-076, U-081), draft prodotto da un sotto-agente Opus 5; fix di `U-065` (AbortSignal) rimandato a task dedicato invece di essere applicato subito.
- **10/09/2026** — Una giocata vinta senza `quota_reale` esclusa dal calcolo ROI/grafico (invece di stimarla, entrambi i motori), con nota visibile del numero di esclusi — principio "fallback silenzioso più pericoloso di un errore esplicito", le stime precedenti mostravano ROI diversi sugli stessi dati.
- **10/09/2026** — `MODEL_PRICING` memorizza i prezzi $/MTok reali per modello, non un moltiplicatore già calcolato — resta verificabile ad ogni riverifica prezzi (30gg).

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
