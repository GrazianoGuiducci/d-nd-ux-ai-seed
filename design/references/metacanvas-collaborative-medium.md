# MetaCanvas Studio 20 — riferimento D-ND Design per un medium collaborativo

Data: 13 novembre 2026.  
Owner del **metodo di design**: D-ND Design Kernel (`GrazianoGuiducci/d-nd-ux-ai-seed`).  
Owner **del prodotto, del codice e dello stato del documento**: K-UX-AI / Collaborative Communication Medium (`GrazianoGuiducci/k-ux-ai`).  
Stato: **esercizio progettuale documentato, tool pubblico verificato in GitHub; non componente distribuito dal package Agentic UX Seed**.

## Studio 21 — la demo e la distribuzione linguistica sono distinte

**Fonte:** l'operatore ha fornito una nuova pagina Consulenza AI e richiesto di convertirla in rappresentazione presentabile dentro MetaCanvas, poi ha precisato che MAIOS.it avrà due pagine di risorsa, una IT e una EN, ciascuna riferita al rispettivo HTML autonomo **nella repository K-UX-AI**.

**Relazione di Design:** non si tratta di duplicare la pagina né di imporre una traduzione con toggle al pubblico. Un contenuto sorgente viene trasformato in sette scene leggibili/editabili, senza forzare le possibilità MAIOS in una sequenza commerciale obbligata. La lingua è parte dell'incontro con il ricevente: testo delle scene, toolbar, guida e template devono restare comprensibili nella versione destinata a quel percorso. Il selettore bilingue era un'ipotesi di interazione, poi sostituita dall'architettura IT/EN determinata dall'operatore.

**Oggetti pubblici:** [MetaCanvas Studio 21 IT](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/MetaCanvas_Studio21_Consulenza_IT.html) e [MetaCanvas Studio 21 EN](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/MetaCanvas_Studio21_Consulenza_EN.html). Rimangono codice e documenti sotto owner K-UX-AI; qui soltanto relazione percettiva e causalità della scelta. Le future pagine MAIOS.it sono ancora competenza del sito/Codex, non un effetto realizzato.

**Qualifica:** sintassi e browser test circoscritti; ricezione esterna, touch, screen reader, Chrome Windows `file://`, versione effettivamente online della pagina Consulenza e pagine MAIOS.it non attestati da questa pubblicazione.

## Artefatto e prova

- [Editor pubblico scaricabile: MetaCanvas Studio 20](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/AI_Collaboration_Studio.html)
- [Istruzioni di utilizzo](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/README.it.md)
- [Contratto JSON e scambio](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/DOCUMENT_CONTRACT.md)
- [Limiti e verifiche](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/examples/collaborative-communication-medium/SOURCE_AND_SCOPE.md)
- Studio 20: 272.490 byte, SHA-256 `c8c1be74c7d9b91d99b0c7888c40cee387579ca26f3079d0fa44ea81f1817a19`. Pubblicazione K-UX-AI commit `0be329ae723110c62aa67d89756397683505319b`; file riletto da GitHub senza differenze

## Relazione percettiva realmente richiesta

L'operatore ha evidenziato l'ingombro dei pannelli, il limite dei ridimensionamenti e la dispersione dei controlli sotto al canvas, fino a richiedere **più capacità con minore complessità visiva**. La richiesta non era solo di comprimere la toolbar, ma di agevolare il movimento di idee e contributi umani/AI senza farne percepire ogni funzione come un comando concorrente.

In Studio 19 Standard e Flat riuniscono navigazione, zoom, modifica e salvataggio in una fascia meno ingombrante, pur conservando differenti modalità di spazio. Strumenti usa un layout interno responsive; editor e pannelli sono ridimensionabili/spostabili. In Studio 20 la nuova complessità operativa (consegna selettiva all'AI, confronto delle revisioni, recupero) è **nascosta finché non ha un motivo d'uso**.

## Saper fare di Design che questo esercizio rende operativo

- **Gerarchia percettiva:** il canvas, non la collezione dei comandi, è il referente dominante. La sidebar mantiene la sequenza e gli strumenti appaiono per editare, non per occupare permanentemente lo spazio.
- **Responsive significativo:** non ridurre soltanto la scala. Comporre sulla larghezza *e* sull'altezza disponibili, sulla densità del singolo gruppo e sulla relazione fra pannello e contenuto; su mobile mantenere lettura e accesso, con scorrimento interno dove necessario.
- **Progressive disclosure per effetto:** mostrare l'opzione nello stesso momento in cui può modificare il lavoro: selezione ambito per condividere con l'AI, differenze prima di integrare, recupero quando viene richiesto. Non ogni nuova funzione richiede un nuovo pulsante visibile nella vista principale.
- **Continuità del focus:** spostare o espandere l'editor non deve fare perdere il referente selezionato; apertura/chiusura, drag, resize, undo e layout non devono confondere salvataggio del documento con geometria dei controlli.
- **Significato conservato nella trasformazione:** frecce, note, identificatori e relazioni sono parte dell'oggetto. Un confronto visivo/strutturale serve a leggere una differenza, non a stabilire se una proposta AI è vera. La fusione selettiva salvaguarda note private che non erano state inviate al modello.
- **Verifica incarnata:** uno screenshot misura soltanto la situazione mostrata. Questo caso include controlli locali Node/Chromium su viewport, scambio e persistenza del file; resta non verificata la reale apertura `file://` su Chrome Windows, lo storage locale dell'operatore, touch fisico, screen reader e comprensione dei destinatari.

Questa è una **composizione dell'attuale Interaction Quality e Perceptual Composition**, non una nuova grammatica universale e non la promozione del tool a componente della libreria D-ND UX Seed. I temi, i breakpoint e la forma corrente rimangono decisioni di un artefatto; il saper fare trasferibile è il rapporto tra spazio, referente, intervento ed esito.

## 17 dicembre 2026 — medium spaziale: profondità, gesto e immagini di progetto

Il caso di un'abitazione ha fatto emergere una relazione riusabile oltre il diagramma: una pianta, una scena volumetrica interattiva e un'immagine ambientale possono esprimere **lo stesso progetto**, ma non sono la stessa sorgente. Il modello geometrico con identità degli oggetti, aperture, misure e incertezze conserva il referente; le viste 2D/3D ne sono proiezioni. Le immagini di atmosfera possono ampliare la comprensione della persona, senza diventare prova metrica o riscrivere il modello.

**Composizione percettiva (Perceptual Composition):** prima di aggiungere modalità, separare un'occlusione fisicamente coerente da un errore del renderer e da una scelta di leggibilità. Un ordinamento per profondità media di facce sovrapposte può produrre una parete che sembra attraversare un mobile. Non compensare l'errore cambiando soltanto la camera, la trasparenza o la disposizione reale. Richiamare la capacità di costruzione di un depth test locale o equivalente e osservare il risultato. Una volta corretta la profondità, una vista a pareti abbassate rende leggibile l'arredo senza modificare muri, finestre o misure del progetto; una vista a pareti più alte può restituire contesto. L'eventuale focus su una stanza o altra vista nasce dal gesto, non da una quota di modalità obbligatorie.

**Qualità del gesto (Interaction Quality):** la superficie visibile deve coincidere con il referente selezionabile. Un volume nascosto non deve intercettare il clic destinato a quello davanti. Il gesto 3D e quello 2D modificano la stessa identità spaziale, conservando configurazioni, stato e possibilità di annullare. La scelta di camera o pareti è stato della vista, non una trasformazione del progetto. Lasciare un elenco di oggetti e controlli alternativi raggiungibili anche quando la scena non è il mezzo più comodo.

**Relazione con l'immagine generativa:** l'utente può modificare arredi e descrivere stile, atmosfera, luce, vita quotidiana o intento cinematografico. Il medium porta all'AI la disposizione corrente, i riferimenti e la richiesta. Per una rappresentazione fedele, fornire viste geometriche e identità degli elementi insieme al brief; verificare aperture e arredi nel risultato. Nel caso esercitato il generatore ha modificato alcuni mobili e una finestra: le immagini sono studi di atmosfera legati alla variante, non rendering geometricamente verificati. Conservare il legame con la revisione che le ha prodotte. Non imporre alla persona un prompt tecnico o un catalogo chiuso di forme espressive.

**Esercizio e limite:** due HTML autonomi (seme neutro e progetto personalizzato) hanno esercitato tre configurazioni, galleria limitata, scambio con AI e salvataggio. La revisione del renderer conserva byte-identici i dati iniziali del progetto, usa profondità per pixel e selezione coerente, e ha superato in Chromium il caso di due facce incrociate in entrambi gli ordini di disegno, trascinamento, cambio vista, download, riapertura del contenuto e PNG. L'apertura file:// è bloccata dal ricevente di prova. Fedeltà architettonica, uso umano, trasferimento a un account indipendente e integrazione nel MetaCanvas pubblico non sono ancora provati. Nessun dato personale, planimetria o immagine del caso è trasferito qui.

Il metodo di continuità del documento appartiene a [Collaborative Communication Medium](https://github.com/GrazianoGuiducci/k-ux-ai/blob/main/competences/ux-ai/collaborative-communication-medium/SKILL.md); il meccanismo tecnico alla competenza di costruzione del medium. Il Design conserva la relazione percepibile e le condizioni che la rendono utile al prossimo spazio, prodotto o ambiente. Non occorre una nuova competenza di arredamento né trasformare questo esempio in un template universale.

## 17 dicembre 2026 — R6: composizione scenografica separata dal documento operativo

L'esperienza ha modificato la scelta del portatore, non il progetto: durante un tentativo di generare tre fotografie ambientali individuali, il generatore ha restituito anche mockup dell'interfaccia anziché la stanza richiesta. L'operatore ha fermato la generazione e selezionato un ciclo più semplice: **prima il documento spaziale modificabile, poi le rappresentazioni ambientali come contributi separati nella conversazione**. Non assumere che una UI visivamente ricca raffigurata in un'immagine costituisca un medium funzionante, né che l'archiviazione delle immagini nel documento sia necessaria alla collaborazione.

Per il prossimo caso, formare la composizione scenografica dalla geometria della configurazione salvata (contorno, aperture, arredi, dimensioni, orientamento, punto di osservazione e oggetti effettivamente visibili), con le idee della persona, materiali e luce compatibile. Se manca la scelta dell'ambiente e cambia materialmente l'immagine, chiederla dopo aver reso disponibile il documento. Fornire al generatore una vista geometrica pulita quando raggiungibile, non uno screenshot dell'interfaccia; tenere distinta la richiesta di fotografia ambientale dalla costruzione dell'HTML. Un'immagine generata può restare studio d'atmosfera; non trasferire alla geometria le sue inferenze. Una nuova disposizione può produrre una nuova immagine senza richiedere un nuovo programma. L'archivio incorporato rimane facoltativo quando serve, non una condizione del lavoro.

Esercizio locale R6: il modello, le tre configurazioni, la planimetria e le preferenze sono stati conservati nella copia leggera; la galleria precedente resta nella R5 integra. Il file personalizzato passa da 367.102 a 117.040 byte. Sono verificati la sintassi JavaScript, l'avvio Chromium via contenuto HTML, la selezione di una variante, la modifica dei campi di intenti visivi, il download e la riapertura in una nuova pagina. Non sono ancora verificati un nuovo ciclo di generazione immagini dalla R6, un account indipendente o l'apertura locale dell'utente. Nessun dato del progetto personale è pubblicato qui. La lezione di design riguarda la relazione tra gesto, referente, scena e mezzi distinti; il contratto tecnico del documento resta all'owner K-UX-AI.

## 17 dicembre 2026 — R7: camera prospettica e fedeltà della scena

Il successivo test di una camera da letto ha prodotto un'immagine piacevole ma con armadio sulla parete sbagliata e un comodino in più. Il sapere della R6 non era ancora esercitato fino al riferimento prospettico: la descrizione e la pianta da sole non garantiscono la composizione. Il nuovo metodo rende la geometria visibile dal punto di vista interno prima della resa ambientale. Scegliere una posizione libera, altezza dell'occhio, direzione e campo visivo; ricomporre se un volume in primo piano impedisce di leggere gli arredi importanti. Una vista geometricamente corretta può essere percettivamente insufficiente. La camera può cambiare senza spostare oggetti; se un oggetto viene spostato, ricalcolare la proiezione e la sua identità. Conservare una vista pulita separata dalla UI, da usare come riferimento effettivo della generazione, e la lista di oggetti e aperture che deve rimanere riconoscibile. Non confondere il JPEG di riferimento con la fotografia generativa. Il confronto con il modello deve poter rilevare anche elementi mancanti, aggiunti, specchiati o ricollocati.

Esercizio locale R7: camera prospettica interna da coordinate del documento, quattro punti di osservazione e rotazione dello sguardo; clipping sul piano vicino e profondità prospettica per pixel. Le quote mancanti di aperture restano stimate. Il riferimento JPEG e il suo contesto (stanza, soluzione, fingerprint, occhio e target) entrano nel documento esportato soltanto quando pertinente, senza duplicare l'immagine in ciascuna variante. Chromium ha esercitato il cambio del riferimento spostando il letto, il salvataggio e la riapertura di entrambe le incarnazioni (neutra e personalizzata). Confronto dei JSON: geometria e oggetti delle tre varianti invariati fra R6 e R7; il caso personalizzato con riferimento pesa circa 154 KB. Il primo punto di osservazione era troppo vicino all'armadio: la correzione della camera rende il letto, l'armadio e parte della finestra leggibili insieme. Non è prova di fedeltà della futura immagine generativa, di rilievo metrico o di uso su un account esterno. Il caso e i suoi dati privati non sono pubblicati qui.

## Distingui gli effetti e i prossimi owner

- K-UX-AI conserva codice, licenza MPL-2.0 della directory, document contract, download e future revisioni.
- D-ND Design conserva il contributo di gerarchia, composizione responsiva e controllo del carico percettivo, collegando questa prova come riferimento.
- Editoriali e il proprietario MAIOS.it stabiliranno testi, struttura risorsa, convenzioni e deploy quando Codex sarà effettivamente attivato. La destinazione desiderata è **Risorse → Tool**, non Meta-skill.
- Il sito non è stato pubblicato con questo riferimento; un documento in GitHub non avvia Codex né installa un componente.

Il prossimo progetto può usare lo stesso saper fare con una superficie differente: il numero delle barre, la scelta di layout Flat o un singolo editor HTML non sono la definizione del Design Kernel.
