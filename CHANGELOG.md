# Changelog

Tutte le modifiche rilevanti del repository sono registrate in questo file.

Il formato segue [Keep a Changelog](https://keepachangelog.com/it/1.1.0/).
Il repository non ha ancora versioni rilasciate.

## Non rilasciato

### 2026-12-29

#### Modificato

- SolidCraft per macOS aggiornato da 0.69.0 a 0.75.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello di `SHA256SUMS.txt`
  della release. I progetti salvati passano al formato 104 e i disegni al 36:
  i file vecchi si convertono all'apertura, le versioni precedenti
  probabilmente non aprono quelli nuovi. Tra la 0.70.0 e la 0.75.0 arrivano
  superfici T-spline, strumenti per carpenteria (angoli tagliati, giunti a
  45°, offset dei profili), norma e quote di saldatura come espressioni,
  schede materiale v4, masse dei corpi, note di progetto, cavi e, nei
  disegni, GD&T sugli assi dei fori, simboli di saldatura e unità alternative.
- Open CAD Studio per macOS aggiornato da v2026.52 a v2026.53
  (`scripts/setup-mac.sh`). La release non pubblica checksum: l'hash SHA-256
  è calcolato sul dmg scaricato. Novità principali: riferimenti esterni
  rinominabili, testi alle larghezze del formato DWG, `SECTIONSHEETS`,
  comandi per nuvole di punti, `PARTSLIST`/`AUTOBALLOON`.

### 2026-12-21

#### Modificato

- SolidCraft per macOS aggiornato da 0.64.0 a 0.69.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello di `SHA256SUMS.txt`
  della release. I progetti salvati passano al formato 98 e i disegni al 31:
  i file vecchi si convertono all'apertura, le versioni precedenti
  probabilmente non aprono quelli nuovi. La 0.69.0 introduce le saldature
  costruite sul modello, con simboli 3D.
- Open CAD Studio per macOS aggiornato da v2026.51 a v2026.52
  (`scripts/setup-mac.sh`). La release non pubblica checksum: l'hash SHA-256
  è calcolato sul dmg scaricato. Le release settimanali escono ora il lunedì
  alle 00:05 UTC.

### 2026-12-17

#### Modificato

- REA aggiornato da `rea-agents@7.1.0` a `rea-agents@7.2.0` (`.mcp.json`,
  `CLAUDE.md`, `README.md` e i tre script di installazione). Requisiti
  invariati: Node `^22.23.4 || ^24.22.1 || >=26.12.1`, Ghidra 12.2 o
  successivo con JDK 25. Modifiche incompatibili per chi legge i risultati:
  `read_bytes` e `inspect_sqlite_database` restituiscono un riepilogo se il
  risultato completo supera il limite (`detail: "complete"` per averlo
  intero), i limiti di `--filter-output` vanno scritti in decimale, l'analisi
  ELF Xtensa è più restrittiva e cambiano alcuni campi di
  `inspect_il2cpp_metadata`, `inspect_binary_hardening`,
  `inspect_elf_debug_link`, `inspect_plist` e NuGet. Le opzioni di
  `rea setup` usate dagli script restano valide.

### 2026-12-14

#### Modificato

- SolidCraft per macOS aggiornato da 0.57.0 a 0.64.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello di `SHA256SUMS.txt`
  della release. I progetti salvati passano al formato 91 e i disegni al 26:
  i file vecchi si convertono all'apertura, le versioni precedenti
  probabilmente non aprono quelli nuovi.
- Open CAD Studio per macOS aggiornato da v2026.49 a v2026.51 (non esiste una
  v2026.50; `scripts/setup-mac.sh`). La release non pubblica checksum: l'hash
  SHA-256 è calcolato sul dmg scaricato. OLEOPEN non avvia più programmi o
  script incorporati.

### 2026-12-10

#### Modificato

- REA aggiornato da `rea-agents@7.0.0` a `rea-agents@7.1.0` (`.mcp.json`,
  `CLAUDE.md`, `README.md` e i tre script di installazione). Requisiti
  invariati: Node `^22.23.4 || ^24.22.1 || >=26.12.1`, Ghidra 12.2 o
  successivo con JDK 25. Modifiche incompatibili per chi legge i risultati:
  import e risorse PE e pacchetti Debian restituiscono un riepilogo se il
  risultato completo supera il limite (`detail: "complete"` per averlo
  intero), il riepilogo sta in `summary` con le indicazioni in `delivery`,
  `read_bytes` legge al massimo 1 MiB per chiamata, `retry_class` sostituisce
  `retry` negli errori e gli strumenti `inspect_managed_*` vogliono `path` a
  ogni chiamata. Le opzioni di `rea setup` usate dagli script restano valide.

### 2026-12-09

#### Modificato

- SolidCraft per macOS aggiornato da 0.54.1 a 0.57.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello di `SHA256SUMS.txt`
  della release. I progetti salvati passano al formato 80 e i disegni al 17:
  le versioni precedenti probabilmente non li aprono. Parti, assiemi e disegni
  possono essere salvati in file separati (`.scprt`, `.scasm`, `.scdwg`).
- Open CAD Studio per macOS aggiornato da v2026.48 a v2026.49
  (`scripts/setup-mac.sh`). La release non pubblica checksum: l'hash SHA-256
  è calcolato sul dmg scaricato.

### 2026-12-04

#### Modificato

- REA aggiornato da `rea-agents@6.10.1` a `rea-agents@7.0.0` (`.mcp.json`,
  `CLAUDE.md`, `README.md` e i tre script di installazione). Requisiti
  invariati: Node `^22.23.4 || ^24.22.1 || >=26.12.1`, Ghidra 12.2 o
  successivo con JDK 25. La 7.0 cambia il formato dei risultati: i riepiloghi
  stanno entro 32 KiB salvo `detail: "complete"`, la CLI conserva nella cache i
  risultati che superano il limite (`--no-retain` per evitarlo), accetta solo
  opzioni in kebab-case, `failure_kind` sostituisce `format_failure` e le
  slice `arm64e` vanno scelte esplicitamente. Le opzioni di `rea setup` usate
  dagli script (`--client`, `--skill-client`, `--yes`) restano valide.
- SolidCraft per macOS aggiornato da 0.47.0 a 0.54.1 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello di `SHA256SUMS.txt`
  della release. I progetti salvati passano al formato 77 e i disegni al 14:
  le versioni precedenti probabilmente non li aprono.
- Open CAD Studio per macOS aggiornato da v2026.47 a v2026.48
  (`scripts/setup-mac.sh`). La release non pubblica checksum: l'hash SHA-256
  è calcolato sul dmg scaricato.

### 2026-11-23

#### Modificato

- SolidCraft per macOS aggiornato da 0.45.0 a 0.47.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Dalla 0.46 il programma raccoglie
  statistiche d'uso anonime; dalla 0.47.0 non conta né invia nulla finché non
  si accetta l'avviso del primo avvio (si disattivano da Preferenze › Privacy
  o con la variabile `DO_NOT_TRACK`).
- Open CAD Studio per macOS aggiornato da v2026.46 a v2026.47
  (`scripts/setup-mac.sh`). La release non pubblica checksum: l'hash SHA-256
  è calcolato sul dmg scaricato.

### 2026-11-20

#### Modificato

- REA aggiornato da `rea-agents@6.9.0` a `rea-agents@6.10.1` (`.mcp.json`,
  `CLAUDE.md`, `README.md` e i tre script di installazione). Requisito di
  Node invariato. REA 6.10 accetta solo Ghidra 12.2 o successivo con JDK 25:
  Ghidra passa da 12.1.4 a 12.2 (`ghidra_12.2_PUBLIC_20261016.zip`, hash
  SHA-256 calcolato sull'archivio scaricato) e il JDK da 21 a 25 (apt nel
  cloud, `openjdk@25` di Homebrew sul Mac, Temurin 25 con winget su Windows).
  REA legge il JDK da `JAVA_HOME`: gli script lo impostano o lo indicano.
  Le evidenze e gli snapshot creati con REA 6.9 vanno rifatti (formato 2).
- SolidCraft per macOS aggiornato da 0.44.1 a 0.45.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Il formato dei progetti passa alla
  versione 63.

### 2026-11-18

#### Modificato

- SolidCraft per macOS aggiornato da 0.43.0 a 0.44.1 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Il formato dei progetti passa alla
  versione 58: i progetti delle versioni precedenti si aprono nella 0.44.
  Spariscono `solvecraft-cli`, le variabili `SOLVECRAFT_*` e l'associazione
  ai file `.solvecraft`, che il repository non usa.

### 2026-11-16

#### Modificato

- SolidCraft per macOS aggiornato da 0.41.0 a 0.43.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Il formato dei progetti passa alla
  versione 57: i progetti delle versioni precedenti si aprono nella 0.43.
- Open CAD Studio per macOS aggiornato da v2026.45 a v2026.46
  (`scripts/setup-mac.sh`, nuovo hash SHA-256 del dmg). Novità principali:
  georeferenziazione (`GEOGRAPHICLOCATION`, GeoPDF), gestore dei tipi di
  linea, `EATTEDIT`, `GROUPEDIT`, oggetti Civil 3D.

#### Corretto

- `README.md`: SolidCraft non risulta firmato né notarizzato da Apple (lo
  dicono le note di rilascio del progetto); la nota indicava il contrario.

### 2026-11-13

#### Aggiunto

- Progetto `Test_Universe_CMC356`: ProvaRelè, programma in Rust per le prove
  sui relè di protezione con la cassetta OMICRON CMC 356. Dati della prova,
  un modulo per ognuna delle 14 funzioni ANSI richieste, calcolo dei punti di
  prova e degli esiti attesi, report HTML. Non comanda ancora lo strumento:
  gli esiti misurati si inseriscono a mano.
- `.github/workflows/provarele.yml`: test e compilazione di ProvaRelè su
  Windows a ogni caricamento; l'eseguibile si scarica dagli Artifacts.

#### Modificato

- SolidCraft per macOS aggiornato da 0.40.1 a 0.41.0 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg scaricato coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Novità principali: plugin installabili da
  file zip, punti di aggancio negli schizzi e nei giunti, un solo sistema di
  pannelli per Design e Render, esportazione GLB con i componenti per nome.

### 2026-11-12

#### Aggiunto

- `scripts/setup-windows.ps1`: installa su Windows Git e Node 22 (se mancano),
  REA con la registrazione in Claude Code e la skill, JDK 21 e Ghidra 12.1.4
  (hash SHA-256 verificato). Provato su un PC Windows x64 con Node 24 già installato: REA 6.9.0 collegata a Claude Code e Ghidra rilevato.

#### Modificato

- REA aggiornato da `rea-agents@6.8.0` a `rea-agents@6.9.0` (`.mcp.json`,
  `CLAUDE.md`, `README.md`, `scripts/setup-cloud.sh`, `scripts/setup-mac.sh`).
  Requisito di Node invariato; Ghidra resta 12.1.4 (REA 6.9.0 accetta solo
  12.1.x). Novità principali: estrazione di eseguibili .NET single-file, Bun
  e Deno, firmware (Intel HEX, S-record, U-Boot, ESP, UF2, DfuSe), archivi
  UnityFS e Godot, acquisizioni NTFS, contratti OpenAPI/GraphQL e cache di
  codice V8; risultati paginati per le analisi native.
- SolidCraft per macOS aggiornato da 0.30.1 a 0.40.1 (`scripts/setup-mac.sh`).
  L'hash SHA-256 del dmg coincide con quello pubblicato nel file
  `SHA256SUMS.txt` della release. Il formato dei progetti passa alla
  versione 52: i progetti delle versioni precedenti si aprono nella 0.40.

### 2026-11-09

#### Modificato

- Open CAD Studio per macOS aggiornato da v2026.44 a v2026.45
  (`scripts/setup-mac.sh`, nuovo hash SHA-256 del dmg).

### 2026-11-03

#### Modificato

- SolidCraft per macOS aggiornato da 0.30.0 a 0.30.1 (`scripts/setup-mac.sh`,
  nuovo hash SHA-256 del dmg).

### 2026-11-02

#### Modificato

- SolidCraft per macOS aggiornato da 0.27.1 a 0.30.0 e Open CAD Studio da
  v2026.43 a v2026.44 (`scripts/setup-mac.sh`, nuovi hash SHA-256 dei dmg).

### 2026-10-30

#### Modificato

- SolidCraft per macOS aggiornato da 0.26.0 a 0.27.1 (`scripts/setup-mac.sh`,
  nuovo hash SHA-256 del dmg).

### 2026-10-29

#### Modificato

- SolidCraft per macOS aggiornato da 0.25.1 a 0.26.0 (`scripts/setup-mac.sh`,
  nuovo hash SHA-256 del dmg).

### 2026-10-28

#### Modificato

- SolidCraft per macOS aggiornato da 0.24.0 a 0.25.1 (`scripts/setup-mac.sh`,
  nuovo hash SHA-256 del dmg). I nuovi progetti si salvano come `.sc` e
  l'identificativo dell'app diventa `io.tangencylabs.solidcraft`.

### 2026-10-27

#### Modificato

- REA aggiornato da `rea-agents@6.7.0` a `rea-agents@6.8.0` (`.mcp.json`,
  `scripts/setup-cloud.sh`, `scripts/setup-mac.sh`, `README.md`, `CLAUDE.md`).
  Richiede Node `^22.23.4 || ^24.22.1 || >=26.12.1`: entrambi gli script
  controllano la versione; `setup-cloud.sh` installa Node 22.23.4 dalla
  release ufficiale (hash SHA-256 verificato), `setup-mac.sh` usa Homebrew.
  Ghidra resta 12.1.4 (REA 6.8.0 accetta solo 12.1.x). Modifiche
  incompatibili solo nella forma di alcuni risultati (`analyze_function` con
  riepilogo di default, formato `--format jsonl`, schemi MCP compatti).
- SolidCraft per macOS aggiornato da 0.20.0 a 0.24.0 (`scripts/setup-mac.sh`);
  dalla 0.23 l'app è firmata e notarizzata.

#### Aggiunto

- `scripts/setup-mac.sh` installa Open CAD Studio v2026.43 (dmg Apple Silicon
  della release GitHub, opzione `--senza-opencadstudio`) e verifica l'hash
  SHA-256 dei dmg di SolidCraft e Open CAD Studio.

### 2026-10-23

#### Aggiunto

- `scripts/setup-mac.sh`: installazione su macOS di REA 6.7.0 con la skill per
  Claude Code, SolidCraft 0.20.0 (dmg della release GitHub), OpenSCAD compilato
  dai sorgenti GitHub (tag `openscad-2026.10-TEST4`) e, facoltativo, Ghidra
  12.1.4.

### 2026-10-19

#### Modificato

- REA aggiornato da `rea-agents@6.5.0` a `rea-agents@6.7.0` (include la
  6.6.0, non pubblicata su npm), con la skill per Claude Code reinstallata.
  Requisiti invariati (Node 22.19+, Ghidra 12.1.4, JDK 21). Modifiche
  incompatibili solo nella forma di alcuni risultati (evidenze salvate,
  catture del browser, `version_code` Android come stringa, errori tipizzati
  degli scenari UI nativi).

### 2026-10-15

#### Modificato

- REA aggiornato da `rea-agents@6.4.0` a `rea-agents@6.5.0` (`.mcp.json`,
  `scripts/setup-cloud.sh`, `README.md`, `CLAUDE.md`). Requisiti invariati
  (Node 22.19+, Ghidra 12.1.4, JDK 21); `rea doctor` riconosce Ghidra.
  Modifiche incompatibili della 6.5.0 solo nella forma di alcuni risultati
  (campi che possono valere `null`, `get_call_graph`, `--filter-output`).
- `scripts/setup-cloud.sh` installa anche la skill di REA per Claude Code
  (`rea setup --skill-client claude_code`), segnalata come mancante da
  `rea doctor`; viene reinstallata quando cambia la versione di REA.

### 2026-10-14

#### Aggiunto

- Portate IEC 60287 dei cavi tripolari con schermi separati sulle anime e
  armatura a fili in acciaio o acciaio inossidabile: cordatura delle anime,
  perdite nell'armatura, fattore geometrico dei riempitivi, secondo le
  indicazioni della CIGRE TB 880; verifica sui casi sottomarini a 30 kV e
  220 kV (opzione `layup_on_conductor` per la cordatura sul conduttore).

- Dimensionamento dei cavi: circuiti monofase (campo `phases`), con portata a
  2 conduttori caricati e caduta di tensione fase-neutro.
- Affidabilità: verifica facoltativa delle contro-alimentazioni con il flusso
  di potenza (`check_transfer`, `--verifica-contro-alimentazione`); le
  manovre che superano la tensione minima o il carico ammesso dei rami sono
  respinte e i carichi attendono la manovra successiva o la riparazione.
- Affidabilità: mancato intervento di interruttori e fusibili
  (`stuck_probability`, `--mancato-intervento`) con intervento della
  protezione di riserva e restituzione dopo l'apertura manuale.
- Affidabilità: guasto durante la manutenzione di un altro elemento
  (`maintenance_rate`, `maintenance_time_h`), formule di Billinton–Allan.

#### Corretto

- Avviamento dei motori: legenda del grafico SVG spostata sotto il grafico,
  non più sovrapposta alle curve.
- Portate MT: interasse dell'effetto di prossimità per la formazione in
  piano (distanza tra fasi adiacenti, non moltiplicata per √2).

### 2026-10-12

#### Aggiunto

- Portate dei cavi MT/AT secondo IEC 60287 in `iec60909.iec60287`, riga di
  comando `python -m iec60909.portate_mt`: cavi unipolari descritti per
  strati, resistenza in c.a., perdite dielettriche e negli schermi (correnti
  di circolazione e parassite, trifoglio e piano con o senza trasposizione),
  posa interrata, in tubi e in aria (anche in canaletta), mutuo riscaldamento,
  portata del cavo più caldo; collegamento al dimensionamento dei cavi;
  verifica sui casi della CIGRE TB 880.
- Dimensionamento dei cavi BT in `iec60909.cables`, riga di comando
  `python -m iec60909.cavi`: portata con le tabelle dell'allegato B della
  IEC 60364-5-52 e i fattori di correzione (temperatura, terreno,
  raggruppamento), coordinamento con la protezione, caduta di tensione,
  tenuta al cortocircuito (anche del conduttore di protezione) e
  interruzione automatica nei sistemi TN con le correnti IEC 60909, conduttori
  in parallelo, applicazione delle sezioni alla rete; tabelle da trascrizioni
  pubbliche con fonti e confidenza di ogni valore; verifica con calcoli a mano
  ed esempi pubblicati. Nuova funzione `io.network_to_dict`.
- Affidabilità in `iec60909.reliability`, riga di comando
  `python -m iec60909.affidabilita`: analisi dei modi di guasto con
  intervento delle protezioni, sezionamento e contro-alimentazione dai punti
  normalmente aperti, guasti transitori, sovrapposizioni del secondo ordine,
  indici dei carichi e di sistema (SAIFI, SAIDI, CAIDI, ASAI, MAIFI, ENS,
  AENS, costo), contributo di ogni elemento; nuove sezioni `reliability_data`
  e `switches`, clienti e carico medio nei carichi; verifica sul Roy
  Billinton Test System Bus 2 (indici pubblicati), con calcoli a mano,
  Markov e Monte Carlo.
- Avviamento dei motori in `iec60909.motorstart`, riga di comando
  `python -m iec60909.avviamento`: circuito equivalente stimato dai dati di
  targa (anche con la coppia di spunto), avviamento diretto, stella-triangolo,
  autotrasformatore e soft starter con limite di corrente, flusso di potenza
  a ogni passo, caduta di tensione, tempo di avviamento, stallo, verifiche dei
  limiti, grafici; verifica con calcoli a mano e integrazione indipendente.
- Armoniche in `iec60909.harmonics`, riga di comando
  `python -m iec60909.armoniche`: sorgenti di corrente armonica con spettri
  predefiniti o propri, reti di sequenza alla frequenza h·f con gli
  sfasamenti dei trasformatori, tensioni e correnti armoniche, THD, fattore K,
  filtri accordati (anche nel flusso di potenza), scansione in frequenza,
  limiti EN 50160 e IEEE 519 (tensione e correnti al punto di consegna);
  verifica con calcoli a mano e con OpenDSS.
- Stabilità transitoria in `iec60909.stability`, riga di comando
  `python -m iec60909.stabilita`: generatori con modello classico o a un asse,
  regolatori di tensione e di velocità, rete esterna di potenza infinita,
  carichi ad ammettenza costante, eventi (guasto, eliminazione, apertura di
  rami, distacco di generatori, variazioni di carico), tempo critico di
  eliminazione, grafico degli angoli; verifica con il criterio delle aree
  uguali, con un'integrazione indipendente e con ANDES sul sistema di Kundur.
- Coordinamento delle protezioni, estensioni: correnti nei rami per guasti
  trifase, bifase, bifase a terra e monofase con gli sfasamenti dei gruppi
  vettoriali; protezioni di terra (corrente residua); relè direzionali;
  correnti di interruzione Ib (decadimento delle macchine); bande di
  tolleranza; limiti di selettività energetica dei costruttori; convertitori
  pieni e guasti interni ai gruppi di generazione nelle correnti nei rami.
- Flusso di potenza, estensioni: sfasamenti dei gruppi vettoriali; prese e
  magnetizzazione dei trasformatori a tre avvolgimenti; regolazione automatica
  delle prese; regolazione remota della tensione dei generatori; saldo
  distribuito; carichi ZIP; confronto con pandapower.
- Arc flash, estensioni: metodo di Lee oltre 15 kV; arco in corrente continua
  (Doan, Stokes-Oppenlander/Ammerman, NFPA 70E); scelta della corrente Ibf;
  calcolo a più intervalli con decadimento del contributo dei motori;
  avvisi sotto 240 V e sotto 2 kA.
- Coordinamento delle protezioni in `iec60909.coordination`, riga di comando
  `python -m iec60909.coordinamento`: relè IEC 60255-151/IEEE C37.112 con
  soglie a tempo definito, interruttori BT L-S-I, fusibili per punti;
  correnti di guasto nei rami (`fault_currents`), sequenza di intervento,
  selettività anche sull'intero campo di correnti, sensibilità, correnti di
  carico dal flusso di potenza, curve tempo-corrente in SVG; arc flash con il
  tempo di intervento dei dispositivi.
- Arc flash secondo IEEE 1584-2018 in `iec60909.arcflash`, riga di comando
  `python -m iec60909.arco`: corrente d'arco piena e ridotta, fattore
  dell'involucro, energia incidente e confine dell'arco, Ibf dal cortocircuito
  IEC 60909, tempo d'arco da tempo fisso o relè IEC 60255-151; verifica con
  gli esempi dell'allegato D e con arcflash-calc.
- Flusso di potenza (Newton-Raphson) in `iec60909.loadflow`, riga di comando
  `python -m iec60909.flusso`: reti esterne di saldo, generatori PV/PQ con
  limiti di Q, carichi, motori, generatori statici, condensatori, linee con
  capacità, trasformatori con prese e magnetizzazione, trasformatori a tre
  avvolgimenti; confronto con pandapower e soluzione in forma chiusa.
- Deroga del metodo B in `iec60909`: senza il fattore 1,15 quando tutti i
  rami hanno R/X < 0,3; confronto con pandapower.
- Fattore n della corrente termica equivalente Ith in `iec60909`
  (decadimento della componente alternata per i guasti alimentati da un solo
  generatore).
- Trasformatori dei servizi ausiliari dei gruppi di generazione in
  `iec60909`: guasti sul lato ausiliario e nelle reti a valle calcolati con
  K_G,S/K_T,S (trasformatori ausiliari con il loro K_T).
- Avvolgimenti a zig-zag nei trasformatori a due e a tre avvolgimenti e
  trasformatori di messa a terra in `iec60909`.
- Generatori statici in `iec60909`: convertitori pieni (sorgenti di corrente,
  confronto con pandapower) ed eolico a doppia alimentazione (Z_WD).
- Impedenza di guasto Z_F in `iec60909` (in serie a ogni fase guasta) per
  tutte le grandezze; opzioni `--rf`/`--xf`; confronto con pandapower.
- Componente continua i_DC (frequenza equivalente in base a f·t) e corrente
  di interruzione asimmetrica in `iec60909`; confronto con ETAP.
- Gruppi di generazione con trasformatore dedicato in `iec60909`: K_S/K_SO
  per i guasti esterni, K_G,S/K_T,S per i guasti tra generatore e
  trasformatore; confronto con pandapower.
- Ib con i fattori μ e q (formula per reti magliate, tmin a scelta) e Ik con
  la regola delle reti magliate o con λ per i guasti alimentati da un solo
  generatore; confronto con lo studio di duty di ETAP.
- Importatore degli studi di cortocircuito IEC di ETAP (`iec60909.etap`):
  conversione della rete dai database SQLite `.SI2S`/`.SI1S` e confronto dei
  risultati; lo studio SC_909 della demo di ETAP 2024 è riprodotto entro
  lo 0,025 % (lo studio IEC-909 di Example-New entro lo 0,005 % con una
  conversione dedicata).
- Generatori con sequenza inversa di targa e neutro a terra; motori con
  sequenza inversa di targa.
- Analisi della demo di ETAP 2024 e del formato dei suoi file di uscita
  (`analisi/02`–`06`).
- Test automatici su GitHub Actions (Python 3.10 e 3.13).
- Licenza MIT.
- Presentazione del repository: README riscritto, `CONTRIBUTING.md`,
  `CHANGELOG.md`, `.editorconfig`, modelli per pull request e issue in
  `.github/`.
- Progetto Electrical Power Simulator Software: calcolo delle correnti di
  cortocircuito secondo IEC 60909-0:2016 nel pacchetto Python `iec60909`
  (guasti trifase, bifase, bifase a terra e monofase; correnti massime e
  minime; ip con metodi B e C, Ib, Ik, Ith).
- Correzione: correnti di fase del guasto bifase a terra senza percorso verso
  terra (ora pari a I"k2 invece di zero).
- Verifica indipendente dei tre avvolgimenti con 20 test di calcolo a mano;
  controlli espliciti su dati omopolari incoerenti e avvolgimenti a zig-zag.
- Trasformatori a tre avvolgimenti in `iec60909` (schema a stella con
  K_TAB, K_TAC, K_TBC; sequenza zero secondo il gruppo vettoriale), con
  confronto contro pandapower e rete di esempio.
- Test di `iec60909` contro calcoli a mano e validazione contro pandapower su
  una rete magliata 110/20/0,4 kV.
- Documentazione delle formule IEC 60909, istruzioni d'uso e stato del
  progetto.
- Apertura del primo progetto (inizialmente `ETAP_Power_Simulator`).
- Ghidra 12.1.4 per l'analisi di binari nativi, installato nelle sessioni
  cloud da `scripts/setup-cloud.sh`.
- Flusso di lavoro documentato in `CLAUDE.md`.
- Modello `_MODELLO_PROGETTO/` per i progetti in `PROGRAMMAZIONE`.
- Predisposizione del repository per il reverse engineering con REA
  (`rea-agents@6.4.0` registrato come server MCP in `.mcp.json`, `.gitignore`,
  README iniziale).

#### Modificato

- Progetto rinominato da `ETAP_Power_Simulator` a
  `Electrical_Power_Simulator_Software`, per chiarire che si tratta di un
  software proprio ispirato a ETAP e non di un'analisi di ETAP.
