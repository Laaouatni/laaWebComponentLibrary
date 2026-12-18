> I am continuing to develop this library here: https://github.com/Laaouatni/laaWebComponentLibrary/tree/dev

# laaWebComponentLibrary

Esperimento personale per costruire componenti web riutilizzabili e alcune
funzionalità ispirate ai framework reattivi, usando JavaScript e Web Components
senza npm, bundler o un processo di build.

L'idea era poter definire un componente in un elemento `<template>`, usare un
custom element con lo stesso nome e mantenere uno stato associato al componente.
Nel corso del progetto sono stati esplorati:

- `customElements` e classi che estendono `HTMLElement`;
- `Shadow DOM`;
- script associati ai template;
- stato intercettato tramite `Proxy`;
- aggiornamento del testo con `data-var`;
- attributi con espressioni tra parentesi graffe;
- stato globale osservabile;
- un componente `<laa-for>` per ripetere markup su un array;
- aggiornamento del loop quando cambia l'array.

Questa repository documenta un esperimento di apprendimento, non un framework
generico o una libreria pronta per produzione. La storia Git è parte essenziale
del progetto: mostra prototipi funzionanti, limiti incontrati, debugging,
riscritture e il progressivo aumento della complessità.

## Contesto: perché costruire una libreria?

La libreria nacque dalla curiosità di capire come si potessero ottenere
componenti riutilizzabili e interfacce reattive senza dipendere da un framework.
Un altro vincolo pratico era l'ambiente scolastico, dove npm non era disponibile
per il progetto di parcheggio.

L'obiettivo non era ricreare Svelte o sostituire i framework esistenti. Era
capire i meccanismi sottostanti costruendo una versione piccola, leggibile e
utilizzabile direttamente nel browser.

Il progetto si collega agli esperimenti di ricreazione di Svelte presenti in
[arduino-2024-2025-prove](https://github.com/Laaouatni/arduino-2024-2025-prove),
ma questa repository ha la propria implementazione e la propria cronologia.

## Stato attuale

La repository contiene un singolo file JavaScript, un HTML dimostrativo e un
file Tailwind vuoto. Non ha:

- package manager o dipendenze npm;
- passaggio di compilazione;
- test automatici;
- documentazione API separata;
- versioni o release;
- una suite di esempi isolati.

La pagina `index.html` dimostra custom element annidati, stato locale,
collegamento a uno stato globale, espressioni negli attributi e un `<laa-for>`
collegato a un array osservabile.

**Il codice è incompleto come libreria general-purpose.** La cronologia mostra
che alcuni comportamenti sono stati ottenuti e poi estesi, ma non costituisce
una garanzia che ogni combinazione di nesting, reattività e rendering funzioni
nel codice attuale.

## Repository

```text
.
├── laaWebComponentLibrary.js
├── index.html
├── tailwind.config.js
└── README.md
```

- `laaWebComponentLibrary.js`: runtime dei custom element, stato, rendering e
  componente per i loop.
- `index.html`: pagina demo interattiva.
- `tailwind.config.js`: file presente ma vuoto; la demo carica Tailwind dal CDN.

## Come è organizzato il codice attuale

### Template e custom element

Quando il DOM è pronto, il runtime aggiunge due template interni:

- `laa-for`;
- `laa-for-child`.

Poi cerca tutti gli elementi `<template>`. Per ogni template crea una classe
che estende `HTMLElement` e registra un custom element usando l'ID del
template. Per esempio:

```html
<template id="laa-counter">
  ...
</template>

<laa-counter></laa-counter>
```

Il nome del custom element deve rispettare le regole dei custom element HTML,
quindi includere un trattino.

Ogni istanza del componente:

1. crea uno `Shadow Root` aperto;
2. riceve un oggetto `state` avvolto da `Proxy`;
3. copia il markup del template nello Shadow DOM;
4. copia alcuni attributi definiti sul template;
5. copia gli script del template nel componente.

I template devono essere disponibili quando il runtime li cerca e devono avere
ID univoci. Il codice non costituisce un sistema completo di registrazione
incrementale per template creati dinamicamente più tardi.

### Script dei componenti

Gli script dentro un template vengono rimossi dal markup copiato e riaggiunti
come script figli del custom element. La demo usa:

```javascript
let thisComponent = document.currentScript.parentElement;
```

per individuare l'istanza del componente in cui viene eseguito lo script.

Gli script sono JavaScript ordinario: non vengono compilati, isolati o
trasformati in un modulo con scope sicuro.

### Stato locale e aggiornamenti

Ogni custom element ha una proprietà `state`. Il setter del `Proxy`:

1. scrive il nuovo valore con `Reflect.set`;
2. se la scrittura è riuscita, richiama la logica di aggiornamento del testo;
3. aggiorna gli attributi del componente.

La demo imposta lo stato direttamente:

```javascript
thisComponent.state.a = 0;
thisComponent.state.a++;
```

Un elemento nel template può mostrare un valore con:

```html
<span data-var="thisComponent.state.a"></span>
```

Il runtime cerca gli elementi `data-var` sia nel light DOM del componente sia
nel suo Shadow DOM, valuta l'espressione e aggiorna il `textContent`.

La funzione può anche leggere espressioni che restituiscono funzioni. La demo
usa questa idea per il valore derivato `c`, calcolato a partire da altri valori.

### Attributi dinamici

Il codice cerca espressioni racchiuse tra parentesi graffe negli attributi:

```html
<template id="laa-parent"
  class="{thisComponent.state.a > 3 ? 'bg-green-500' : 'bg-slate-500'}">
```

Quando cambia lo stato, il runtime valuta l'espressione e sostituisce
l'attributo. Conserva una copia dei valori precedenti per poter riapplicare le
espressioni anche dopo un aggiornamento.

Il supporto è basato su sostituzione di stringhe ed `eval`, non su un parser
JavaScript.

### Stato globale `laaState`

La classe globale `laaState` avvolge un oggetto in un `Proxy` e permette di
registrare callback per la modifica di una proprietà:

```javascript
const globalState = new laaState({
  d: 99,
  testArray: [1, 2, 5],
});

globalState.listenToVariableChange("d", (newValue) => {
  console.log(newValue);
});

globalState.state.d++;
```

I listener sono invocati quando una proprietà viene assegnata a un valore
diverso da quello precedente. La demo usa il meccanismo per propagare il valore
globale `d` dentro i componenti.

Non è un sistema di stato profondo: il `Proxy` osserva le assegnazioni
all'oggetto avvolto, ma non intercetta automaticamente ogni mutazione interna
di oggetti o array. La demo sostituisce l'array con una nuova copia invece di
chiamare `push()`:

```javascript
globalState.state.testArray = [
  ...globalState.state.testArray,
  Math.floor(Math.random() * 100),
];
```

### Componente `<laa-for>`

La demo usa un template di loop dichiarato implicitamente dal runtime:

```html
<laa-for
  thisArray="globalState.state.testArray"
  thisValue="thisValue"
  thisIndex="thisIndex"
>
  ...
</laa-for>
```

Il componente:

1. legge l'espressione `thisArray`;
2. la valuta per ottenere un array;
3. conserva una copia iniziale dei nodi figli;
4. crea un `<laa-for-child>` per ogni elemento;
5. clona il contenuto iniziale dentro ciascun figlio;
6. imposta nello stato del figlio il valore corrente, l'indice e l'array;
7. se l'espressione punta a `laaState`, ascolta la proprietà e ripete il
   rendering quando cambia.

Il runtime inietta i template interni del loop, quindi non è necessario
dichiararli nell'HTML applicativo. `laa-for-child` usa uno slot nominato per
proiettare i figli. Questa soluzione è stata raggiunta dopo problemi con
l'append diretto dei nodi.

L'espressione dell'array viene valutata con `eval` e il codice che individua la
proprietà osservabile si aspetta una forma di percorso specifica. Non è un
parser generico per qualsiasi espressione.

### Tailwind e layout

La demo importa Tailwind dal CDN. Durante il lavoro, i componenti annidati
sembravano non assumere lo spazio previsto e alcune classi apparivano
inutilizzabili. La cronologia documenta l'individuazione di un problema di
layout: venne aggiunta la classe `grid` ai figli HTML del componente come
default, lasciando possibile sovrascriverla con altre classi come `flex`.

Questa è una scelta sperimentale specifica della demo, non un requisito
intrinseco dei Web Components.

## Esempio della pagina demo

La pagina contiene:

- `laa-for`, alimentato dall'array globale `testArray`;
- `laa-parent`, che mostra e modifica stato locale e globale;
- `laa-a`, che incrementa un contatore locale al click;
- `data-var` per il rendering dei valori;
- un attributo `class` con espressione condizionale.

Ogni click sul documento sostituisce `globalState.state.testArray` con un nuovo
array contenente un numero casuale. Il loop dovrebbe quindi ricreare i figli
in base al nuovo array.

## Avvio locale

Non è richiesto `npm install`. Il progetto usa JavaScript browser e carica
Tailwind da CDN.

1. Clonare la repository.
2. Aprire `index.html` in un browser oppure servirla con un server statico.

Esempio:

```bash
python3 -m http.server 8000
```

Aprire quindi `http://localhost:8000/`.

La demo richiede una connessione Internet per scaricare Tailwind dal CDN.

## Storia dello sviluppo: i commit per fasi

La cronologia di `main` contiene **156 commit**, concentrati in nove giornate
tra il 24 dicembre 2024 e il 9 gennaio 2025. Non sono 156 tappe indipendenti:
molti sono salvataggi frequenti dello stesso esperimento. Le fasi qui sotto
raggruppano i commit per problema e direzione tecnica, includendo i fallimenti
che hanno cambiato il progetto.

### 24 dicembre 2024 — scheletro iniziale (4 commit)

La repository parte con il file della libreria e i primi esempi di template e
custom element. L'idea iniziale è essenziale: leggere i template HTML e
registrare un elemento riutilizzabile con `customElements`.

È il prototipo che stabilisce il rapporto tra `<template>` e tag personalizzato,
prima che lo stato reattivo e i loop rendano più complesso il runtime.

### 29 dicembre — ripresa del lavoro e sintassi reattiva (17 commit)

La libreria viene aggiornata a partire da una versione sviluppata in parallelo
negli esperimenti Svelte. La demo viene portata nella repository e il lavoro si
sposta dal semplice rendering alla lettura delle variabili dichiarate negli
script.

I tentativi affrontano problemi concreti:

- estrarre i nomi delle variabili dal testo JavaScript;
- sostituire le variabili nei template;
- gestire dichiarazioni multiple `let` e `const` sulla stessa riga;
- non trasformare ogni variabile in stato reattivo;
- far arrivare i valori anche ai componenti figli;
- evitare che il rendering renda il codice troppo lento.

Le prime versioni usano regex e trasformazioni testuali. I commit registrano
funzioni che funzionano solo parzialmente, bug rimasti in alcune funzioni e
correzioni tramite `reduce` o regex più specifiche.

Il 29 dicembre compare anche il tema della ripetizione di grandi quantità di
contenuto, con un primo tentativo di usare `setTimeout(..., 0)` per lasciare
respirare il ciclo di rendering.

### 30 dicembre — attributi e classi reattive (8 commit)

Il focus passa alle classi HTML dinamiche. Il primo aggiornamento usa valori
hard-coded; poi l'espressione viene resa meno vincolata al nome di una
variabile specifica.

Il lavoro cerca di supportare:

- condizioni dentro `class`;
- variabili usate senza un prefisso speciale obbligatorio;
- espressioni composte e condizioni più complesse;
- aggiornamento delle classi quando cambiano le variabili.

Alla fine della giornata un commit registra che le classi si aggiornano anche
con condizioni complesse. La cronologia introduce poi l'idea di una sintassi
reattiva esplicita, simile a `$:`.

### 31 dicembre — valori derivati e idea di un loop (4 commit)

Viene aggiunta una prima logica per ricalcolare un valore quando cambiano altre
variabili e vengono fatti piccoli refactoring e correzioni JSDoc.

Il tema dei loop emerge esplicitamente nei commit: la proposta è una sintassi
simile a `$for(item : array)`, oppure un componente introdotto dal runtime.
Questo passaggio amplia l'ambizione della libreria: non solo componenti e
stato, ma anche rendering di liste.

### 1 gennaio 2025 — il `for` porta il problema del nesting in primo piano (26 commit)

Il primo `<laa-for>` viene costruito come componente con proprietà per array e
valore corrente. La prima implementazione usa sostituzioni testuali e perde il
markup originale, quindi viene riconosciuta come inadatta alla reattività.

Il loop viene gradualmente esteso:

- prima script, testo e componenti annidati;
- poi nodi HTML normali e componenti dentro elementi HTML;
- poi una funzione ricorsiva per attraversare strutture annidate.

In questa fase i successi sono intermittenti. La cronologia annota:

- aggiornamenti che avvengono solo dopo un click;
- valori iniziali `undefined`;
- valori del primo elemento non aggiornati;
- componenti annidati che funzionano mentre i componenti allo stesso livello
  no;
- testo o nodi `#text` non elaborati;
- script del padre che includono anche script dei figli;
- molti `Uncaught TypeError`.

Un controllo mostrò inoltre una perdita di prestazioni di circa mezzo
millisecondo nel rendering. Il problema principale non era più creare un
componente singolo, ma mantenere coerenti parent, figli, script e valori mentre
la struttura veniva attraversata ricorsivamente.

Alla fine della giornata compare la decisione esplicita di **riscrivere la
libreria da zero**: il codice precedente era diventato troppo difficile da
debuggare. La riscrittura non è un abbandono dell'idea: è un tentativo di
conservare ciò che si era imparato e riorganizzare l'implementazione in modo più
semplice.

### 2 gennaio — rewrite e ricostruzione dell'albero DOM (23 commit)

La riscrittura riparte da una demo HTML molto semplice e ricostruisce la
struttura dei nodi in modo più generico.

I problemi affrontati includono:

- rendering iniziale nell'ordine sbagliato;
- differenza tra DOM normale e Shadow DOM;
- ricorsione che funziona per due elementi ma non ancora per alberi arbitrari;
- struttura generata che ometteva i parent dei nodi annidati;
- template e script duplicati;
- condivisione involontaria dello stesso Proxy tra componenti;
- array che risultavano vuoti dopo un click;
- accesso a parent e child errato quando si spostavano script e markup.

La giornata porta a funzioni per descrivere e ricostruire gli elementi HTML e a
un nuovo modello basato su Shadow DOM. La cronologia registra anche una misura
iniziale di circa **0,1 ms** per una semplice operazione di parsing dello
Shadow Root: un riferimento locale per le successive ottimizzazioni, non un
benchmark della libreria completa.

### 3 gennaio — `data-var`, stato Proxy e nuova gestione degli attributi (51 commit)

Questa è la giornata con più commit e più cambi di direzione. La riscrittura
introduce:

- script di template eseguiti per ogni istanza;
- stato locale intercettato con `Proxy`;
- ricostruzione ricorsiva dei nodi;
- attributi copiati dal template al custom element;
- valori testuali aggiornati nel DOM;
- prime classi con espressioni reattive;
- stato globale `laaState` con listener per proprietà.

Durante l'implementazione emerge un problema importante: aggiornare tutto il
markup con `innerHTML` è troppo invasivo e rende difficile limitare il
rendering agli elementi che devono cambiare. Il modello con parentesi graffe
nei nodi di testo viene quindi sostituito da elementi espliciti:

```html
<span data-var="thisComponent.state.value"></span>
```

Questo riduce la ricerca da trasformazioni regex su tutto il template a una
selezione DOM degli elementi interessati.

Anche gli attributi dinamici vengono rifatti. Una prima versione aggiorna la
classe solo la prima volta perché perde l'espressione originale; un altro
passaggio conserva gli attributi iniziali e li ricalcola quando cambia lo
stato.

Per lo stato globale vengono provati prima `EventTarget`/`CustomEvent`, poi una
classe `laaState` con un elenco di listener per proprietà. Si correggono anche
problemi in cui l'aggiornamento leggeva il valore vecchio perché `Reflect.set`
veniva eseguito nell'ordine sbagliato.

Per il loop vengono aggiunti slot nominati e la clonazione dei figli. Le prime
prove di append causano:

- loop infiniti;
- copia ricorsiva della copia, con crescita esponenziale del contenuto;
- difficoltà a mantenere i nodi originali da clonare;
- elementi che ricevono lo stato di un componente diverso.

Un problema di stile apparentemente causato dal loop viene isolato: la
cronologia lo attribuisce al layout dei componenti annidati e alla mancanza di
un comportamento di display visibile. La soluzione sperimentale aggiunge
`grid` ai figli HTML, sovrascrivibile dall'utente.

Verso la fine della giornata si decide di usare un componente figlio dedicato
(`laa-for-child`) e slot, invece di inserire direttamente i nodi clonati nello
Shadow DOM del loop. Questo rende visibili i figli e permette di accedere ai
valori in un esempio annidato, ma restano errori di tipo e di parent/child.

### 4 gennaio — loop funzionante, poi reattività dell'array e nuovi loop infiniti (21 commit)

I primi commit risolvono l'accesso a `parentElement` e permettono ai figli
`laa-for-child` di mostrare contenuto e stato. Un commit registra
esplicitamente: **“finally implemented for loop”**.

È un risultato reale, ma non conclude la storia. Il passo successivo è far
ricreare il loop quando cambia l'array sorgente. Questo porta a un secondo
insieme di problemi:

- la valutazione dell'array avviene una sola volta e il rendering mostra valori
  precedenti;
- cancellare e ricreare i figli può innescare un rendering ricorsivo;
- gli script dei componenti vengono visualizzati come testo;
- un flag `isUpdating` non elimina il loop infinito;
- i riferimenti a `childNodes` cambiano dopo la rimozione dei nodi;
- il codice non sa più quali fossero i nodi originali da clonare.

La funzione `renderArray` viene quindi riscritta da capo. Una copia iniziale
dei nodi (`[...this.childNodes]`) viene conservata prima di svuotare il
componente, evitando che la lista viva `childNodes` perda il contenuto originale.
La nuova versione è registrata come capace di aggiornare l'array senza loop
infinito e con rendering più efficiente.

Seguono l'iniezione automatica dei template del loop e una piccola
semplificazione dei nomi `thisValue` e `thisIndex`. La cronologia documenta
quindi sia la riuscita del loop iniziale sia il successivo debugging della sua
reattività.

### 9 gennaio — demo pubblicata e rifinitura del caricamento (2 commit)

La demo viene rinominata `index.html` e viene corretto il problema per cui
Vercel non mostrava l'interfaccia. Un altro commit affronta le metriche
LCP/FCP, il caricamento render-blocking e il JavaScript scaricato dal CDN
Tailwind.

Questi commit riguardano il caricamento della demo, non una stabilizzazione
completa dell'API della libreria.

## Il ricordo dell'autore e quello che dice Git

L'autore ricorda di aver raggiunto un punto in cui il progetto funzionava molto
bene, di aver provato ad aggiungere un `foreach`/`for` e di aver iniziato a
incontrare bug; ricorda anche di aver riscritto più volte l'implementazione da
zero, usando le competenze acquisite, finché il tempo disponibile è diminuito e
il lavoro è stato messo da parte. Pensa di volerci ritornare.

La cronologia conferma il quadro generale, ma aiuta a precisare una possibile
ambiguità nel ricordo:

- la reattività di componenti, attributi e valori compare prima della fase
  intensa dei loop;
- l'idea del loop compare il 31 dicembre;
- il 1 gennaio il loop complica soprattutto nesting, script, DOM ricorsivo e
  stato iniziale;
- il 2 gennaio viene riscritto l'intero runtime perché era difficile da
  debuggare;
- il 3 e il 4 gennaio ci sono altre modifiche strutturali e un rewrite mirato
  della funzione di rendering degli array;
- una versione del loop viene dichiarata funzionante il 4 gennaio, ma
  l'aggiornamento reattivo degli array genera nuovi bug e loop infiniti prima
  di essere migliorato;
- il 9 gennaio il lavoro osservabile riguarda soprattutto la demo e le sue
  prestazioni di caricamento.

Quindi il `for` è un importante **punto di svolta e moltiplicatore di
complessità**, ma non è corretto dire che rimase sempre rotto: Git conserva
anche checkpoint in cui il loop base e, in seguito, il rendering reattivo
sembrano funzionare. Il progetto fu lasciato come esperimento incompleto, non
perché la cronologia dimostri un unico bug finale o un singolo momento preciso
di abbandono.

## Limiti del codice attuale

La cronologia è preziosa ma non sostituisce test automatici. Nel sorgente
attuale si possono osservare questi limiti:

- `eval()` viene usato per valutare `data-var`, attributi e nomi di array; non
  usare espressioni fornite da input non fidato.
- Espressioni e sintassi sono basate su stringhe e sostituzioni, non su un
  parser JavaScript.
- La ricerca di variabili e l'aggiornamento dei valori non formano un sistema
  generale di dependency tracking.
- Il Proxy dello stato locale aggiorna il componente su assegnazioni, ma non
  osserva in profondità proprietà di oggetti annidati.
- Il `laaState` globale osserva l'assegnazione della proprietà, non mutazioni
  interne come `array.push()`.
- La logica di `<laa-for>` si aspetta un array e un'espressione in una forma
  riconoscibile dal codice corrente.
- L'aggiornamento del loop svuota e ricrea i figli; non conserva identità DOM,
  focus, selezione o stato locale dei componenti rimossi.
- `setTimeout(..., 0)` viene usato per impostare lo stato dei figli dopo la
  creazione.
- Non esiste un meccanismo generale di cleanup dei listener globali quando un
  componente viene scollegato.
- Gli script vengono copiati ed eseguiti dinamicamente e non hanno una
  sandbox.
- Ogni template viene associato a un custom element durante
  `DOMContentLoaded`; non è prevista la registrazione ripetuta dello stesso
  nome.
- Il comportamento di `grid` automatico può cambiare il layout di componenti
  che non desiderano quel display.
- La compatibilità con componenti arbitrariamente annidati non è dimostrata da
  test automatizzati.
- Non esistono test, build o pacchetto pubblicabile.
- La demo dipende da Tailwind CDN e quindi da una connessione di rete.
- La demo contiene `document.addEventListener("click", ...)` sul documento
  intero: un click in qualsiasi punto aggiunge un valore all'array.

Questi limiti descrivono il codice così com'è; non sminuiscono ciò che
l'esperimento ha permesso di imparare sui problemi reali di rendering,
reattività, proiezione degli slot e aggiornamento di alberi DOM.

## Direzioni possibili se si riprende il progetto

La cronologia suggerisce alcune priorità per un eventuale seguito:

1. fissare un piccolo contratto API e casi d'uso prima di aggiungere sintassi;
2. tenere esempi minimi separati per componenti, stato, attributi e loop;
3. aggiungere test per componenti annidati e array reattivi;
4. sostituire `eval` con funzioni o binding espliciti;
5. definire se un loop deve preservare nodi e stato oppure ricrearli;
6. progettare cleanup per listener e callback;
7. aggiungere le funzionalità una alla volta senza riscrivere il runtime intero
   dopo ogni problema;
8. distinguere un prototipo didattico da una libreria da distribuire.

Sono possibili direzioni future, non impegni o funzionalità già implementate.

## Cronologia in numeri

| Data | Commit | Fase |
| --- | ---: | --- |
| 24 dicembre 2024 | 4 | Template e custom element iniziali |
| 29 dicembre 2024 | 17 | Variabili, parsing e primi valori dinamici |
| 30 dicembre 2024 | 8 | Attributi e classi reattive |
| 31 dicembre 2024 | 4 | Valori derivati e ideazione del `for` |
| 1 gennaio 2025 | 26 | Loop iniziale, ricorsione, nesting e problemi di debug |
| 2 gennaio 2025 | 23 | Rewrite completo e ricostruzione DOM/Shadow DOM |
| 3 gennaio 2025 | 51 | `data-var`, Proxy, attributi, stato globale e slot |
| 4 gennaio 2025 | 21 | Loop e rendering reattivo degli array; debugging dei loop infiniti |
| 9 gennaio 2025 | 2 | Demo Vercel e caricamento frontend |
| **Totale main** | **156** | **Prototipo sperimentale** |

Il branch remoto `dev` contiene 147 commit ed è antenato di `main`; `main`
include anche i merge e gli ultimi aggiornamenti della demo.

## Licenza e riutilizzo

In questa repository non è presente un file `LICENSE`. Non assumere quindi che
il codice sia rilasciato sotto una licenza open source specifica.

