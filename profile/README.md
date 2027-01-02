# Cave Survey Toolkit

Il **Cave Survey Toolkit** ricava il rilievo di una grotta dalle scansioni fatte con il telefono. Unisce le scansioni in un modello solo, **corregge gli errori accumulati camminando** e disegna pianta, sezione longitudinale, sezioni trasversali e tavola con cartiglio. È un programma per Windows, affiancato da tre app per raccogliere i dati in grotta.

![Tavola A0 della Grotta Staricco](img/tavola.jpg)

*Grotta Staricco (LI 136 SV, Borgio Verezzi), tavola in scala 1:100 uscita dal programma: 256 scansioni unite, 222,6 m di sviluppo e 28,3 m di dislivello.*

## Perché

Un iPhone con il LiDAR registra in pochi minuti la forma di una sala, con milioni di punti. Da lì a un rilievo la strada è lunga. Il sensore arriva a circa 5 metri, quindi una grotta si porta a casa a pezzi. Il telefono calcola la propria posizione sommando migliaia di piccoli spostamenti, e **l'errore cresce con la strada fatta**. La bussola in grotta sbaglia anche di decine di gradi e il GPS non c'è.

I programmi per nuvole di punti sanno allineare due scansioni, ma non sanno cosa sono un ingresso, un ramo o una sezione longitudinale. I programmi di restituzione speleologica costruiscono il disegno sopra una poligonale. Il Toolkit parte dalle scansioni e ne ricava un rilievo da controllare e completare; se ci sono capisaldi già misurati, li legge da un file CSV e li usa per correggere la deriva.

Il rilievo classico resta un ottimo metodo: la poligonale è precisa e chi disegna capisce la grotta mentre la misura. Le pareti fra un caposaldo e l'altro però sono interpretate a mano, e il volume si può solo stimare. La scansione fa il contrario: registra la forma vera di pareti, volte e pavimenti, ma non sa cosa sta guardando.

Il LiDAR però ce l'hanno solo alcuni iPhone, e in grotta le mani servono spesso per altro. Per questo ci sono altre due app, che ricavano le pareti dalle immagini. **Tutte e tre danno una bozza di rilievo già in grotta**.

**Cave Trace** usa la **fotogrammetria**: un telefono Android scatta foto lungo la strada e la nuvola di punti si calcola al PC, riconoscendo gli stessi dettagli della roccia in foto prese da punti diversi. In grotta la posizione arriva da ARCore, che unisce le immagini ai sensori di movimento, e la pianta sullo schermo è una stima.

**Cave Capture** usa una camera a 360° montata sul casco, così le mani restano libere. Il telefono segue i dettagli della roccia nel video, li unisce al giroscopio della camera e ricava la strada fatta: è **odometria visivo-inerziale**. A casa il Toolkit ricostruisce le pareti dai due video, con una rete neurale che stima la forma 3D da coppie di immagini.

Il LiDAR misura la distanza della roccia, le altre due app la calcolano. Per loro contano la luce, una parete con dettagli da riconoscere e lo spostamento di chi riprende: girandosi sul posto la profondità non si ricava.

<table><tr><td width="33%" valign="top"><img src="img/foto_p_09.jpg" width="270" alt="Pozzo delle Cento Corde"><br><sub>Pozzo delle Cento Corde</sub></td><td width="33%" valign="top"><img src="img/foto_p_04.jpg" width="270" alt="Un cartellino al Pozzo delle Cento Corde"><br><sub>Un cartellino al Pozzo delle Cento Corde</sub></td><td width="33%" valign="top"><img src="img/foto_p_06.jpg" width="270" alt="Pozzo delle Cento Corde, parete concrezionata"><br><sub>Pozzo delle Cento Corde, parete concrezionata</sub></td></tr></table>

## I programmi

| Programma | Dove gira | Cosa fa | Stato |
|---|---|---|---|
| **Cave Survey Toolkit** | Windows 10 e 11 | unisce le scansioni e disegna il rilievo | in uso, versione di prova da scaricare |
| **CST Scan** | iPhone con LiDAR (dal 12 Pro, modelli Pro) | misura le pareti con il LiDAR, registra percorso, stazioni e foto | usata in grotta, in prova su [TestFlight](https://testflight.apple.com/join/Q2TAuyH3) |
| **Cave Trace** | Android 10 o successivo, compatibile con ARCore e la sua profondità | raccoglie foto per la fotogrammetria, percorso e stazioni | in sviluppo, test interno, APK di prova |
| **Cave Capture** | Android 10 o successivo a 64 bit, con una Insta360 X3 sul casco | comanda la camera a 360° e segue il percorso nel video | in sviluppo, test interno, APK di prova |

Le app non sono obbligatorie: il Toolkit lavora anche con le scansioni di Scaniverse o con la nuvola di un laser scanner.

## Scaricare

Sono versioni di prova. Il rilievo va sempre controllato da chi conosce la grotta.

| Programma | Versione | Da dove |
|---|---|---|
| **Cave Survey Toolkit** per Windows | 0.293.0 | [CaveSurveyToolkit-Setup-0.293.0.exe](https://github.com/cave-survey-toolkit/.github/releases/download/toolkit-0.293.0/CaveSurveyToolkit-Setup-0.293.0.exe) |
| **CST Scan** per iPhone | 0.21.0, in arrivo; fino ad allora 0.20.8 | [TestFlight](https://testflight.apple.com/join/Q2TAuyH3), aprendo il link sull'iPhone |
| **Cave Trace** per Android | 0.24.9 | [CaveTrace-0.24.9.apk](https://github.com/cave-survey-toolkit/.github/releases/download/cave-trace-0.24.9/CaveTrace-0.24.9.apk) |
| **Cave Capture** per Android | 0.46 | [CaveCapture-0.46.apk](https://github.com/cave-survey-toolkit/.github/releases/download/cave-capture-0.46/CaveCapture-0.46.apk) |

- **Toolkit**: il setup non ha ancora una firma digitale. Se Windows mostra "PC protetto da Windows": *Ulteriori informazioni*, poi *Esegui comunque*. L'installazione scarica Python e le librerie e dura 10-20 minuti. Dentro c'è una **grotta di esempio**, il Pozzo delle Cento Corde: nella finestra d'avvio, *Apri la grotta di esempio*, poi *Calcola il rilievo*.
- **CST Scan**: la 0.21.0 è stata mandata ad Apple il 26-12-2026 e compare su TestFlight dopo il suo controllo, di solito entro un paio di giorni.
- **Cave Trace** e **Cave Capture**: scaricare il file sul telefono e aprirlo; Android chiede di consentire l'installazione da questa origine. Valgono 30 giorni dall'installazione, poi si installa sopra la versione più recente: le sessioni restano.

Cosa contiene ogni versione: [note di rilascio](https://github.com/cave-survey-toolkit/.github/releases).

## Come funziona

*Le schermate di Staricco in questa parte vengono dal rilievo di metà dicembre, con 258 scansioni: numeri e sezioni possono essere diversi dalla tavola in cima alla pagina.*

### Unione delle scansioni

Due scansioni dello stesso tratto contengono la stessa parete, ognuna nelle proprie coordinate. Per trovare come si sovrappongono il programma usa **solo la forma della roccia**, senza GPS e senza bussola. Prova la seconda scansione in 72 rotazioni e in tutti gli spostamenti possibili, tiene le dieci posizioni migliori e le affina fino a pochi millimetri.

Una grotta è piena di pareti che si somigliano, quindi trovare una posizione non basta: bisogna sapere se è quella giusta. Il programma ripete la ricerca con una scansione ribaltata allo specchio, che è sbagliata per forza, e guarda quanto riesce a combaciare. Quel valore è il rumore di fondo della grotta, e una giunzione viene accettata solo se lo supera con margine. Controlla anche che nessuna parete finisca in mezzo al vuoto dove si è camminato. Quando un controllo manca, la giunzione resta da decidere a chi conosce la grotta.

Con una coppia di scansioni il conto è breve. Con 258 scansioni le coppie possibili sono più di trentamila, quindi per le sessioni di **CST Scan** il programma parte dalla posizione registrata dal telefono: unisce i tratti consecutivi, salta quelli troppo lontani per toccarsi e cerca le pareti in comune solo dove si è ripassati.

![Unione: le scansioni di Staricco e una giunzione da controllare](img/unione.jpg)

*In alto le 258 scansioni in fila, con un arco per ogni punto in cui si è ripassati. Sotto, una giunzione vista dall'alto e in taglio: grigio dove le pareti coincidono, rosso e blu dove no.*

### Giunzioni da decidere

Quando il programma non è abbastanza sicuro, la giunzione viene segnata con un **triangolo arancione** e si guarda a mano. Per ogni coppia si vedono fino a tre posizioni possibili, con la percentuale di pareti che combaciano, e un taglio che si sposta lungo la zona in comune. Nell'esempio, due scansioni vicino all'ingresso di Staricco. Nella prima posizione le pareti coincidono al 64 % e nel taglio la parete è una sola, grigia.

![Prima posizione: le pareti coincidono](img/giunzione_1.jpg)

Nella seconda la scansione è girata di 179°. La forma generale si somiglia, ma le pareti coincidono al 28 % e nel taglio ce ne sono due, una rossa e una blu: è sbagliata.

![Seconda posizione: le pareti sono doppie](img/giunzione_2.jpg)

A quel punto si conferma la posizione, se ne sceglie un'altra o si lasciano separate le due scansioni. Prima di cambiare, il programma scrive cosa succede: di quanto gira e si sposta la scansione, e quante altre si muovono con lei. Poi unione e rilievo si rifanno da soli. Anche due scansioni che il programma non ha unito si possono unire così.

![La domanda prima di cambiare posizione](img/giunzione_domanda.jpg)

### Correzione della deriva

Finché si va avanti l'errore del telefono non si vede. Si vede quando la stessa parete, o lo stesso caposaldo, viene registrata due volte: le due copie non coincidono, e la differenza è la deriva. È **l'errore di chiusura di una poligonale**, e si corregge con lo stesso principio: **una compensazione ai minimi quadrati** su tutta la grotta, con tutti gli anelli insieme. I singoli tratti possono anche piegarsi leggermente, perché il telefono deriva pure al loro interno.

Non tutte le misure pesano allo stesso modo. Il centro di un cartellino è un punto preciso sulla roccia e conta di più; la posizione del telefono, appoggiato più o meno nello stesso posto, conta di meno. Una misura che non torna con tutte le altre viene esclusa e segnalata nel rapporto. A Cento Corde, su 707 metri di cammino in 55 minuti, il tratto corretto di più si è spostato di 44 cm.

In una traversata, dove non si ripassa mai dallo stesso punto, la deriva si può misurare con i capisaldi. Bastano le coordinate di almeno due stazioni registrate con **CST Scan**, scritte in un file CSV: nome, est, nord, quota e, se si conosce, la precisione. **I capisaldi misurati con più cura pesano di più** nella correzione.

<table><tr><td width="33%" valign="top"><img src="img/foto_F000039.jpg" width="270" alt="Grotta Staricco, vicino all'ingresso"><br><sub>Grotta Staricco, vicino all'ingresso</sub></td><td width="33%" valign="top"><img src="img/foto_F000238.jpg" width="270" alt="Grotta Staricco, un cartellino fra i massi"><br><sub>Grotta Staricco, un cartellino fra i massi</sub></td><td width="33%" valign="top"><img src="img/foto_F000466.jpg" width="270" alt="Grotta Staricco, un cartellino appoggiato all'argilla"><br><sub>Grotta Staricco, un cartellino appoggiato all'argilla</sub></td></tr></table>

### Ingresso, asse e rami

Se nessuno indica l'ingresso, il programma lo cerca: parte dal vuoto della galleria e si allarga finché trova un punto da cui si vede il cielo. Da lì traccia l'asse fino al fondo. Le gallerie laterali prendono una lettera e una lunghezza; quelle che finiscono senza parete di fondo vengono segnate come possibili prosecuzioni non scansionate.

Nelle grotte rilevate con **CST Scan** l'asse segue la strada fatta davvero dal telefono, in tre dimensioni: nei pozzi scende in verticale e non si confonde quando l'ingresso sta proprio sopra una galleria più bassa, come a Staricco.

Se il punto trovato non è quello giusto, si prende lo strumento Ingresso e si fa clic in pianta dove si entra, oppure si trascina il cerchio. Il rilievo riparte da lì: quota zero, distanze, dislivello e verso della longitudinale si riferiscono al nuovo ingresso. Attorno a un pozzo il programma disegna l'orlo, con i trattini verso il basso. Se si entra camminando, si segna la linea di pioggia da una parete all'altra, e il tratto all'aperto resta fuori dallo sviluppo. Gli altri ingressi si aggiungono allo stesso modo.

![Lo strumento Ingresso nella pianta di Staricco](img/ingresso.jpg)

In tavola l'ingresso compare in pianta, nella longitudinale e visto da fuori.

<table><tr><td width="50%" valign="top"><img src="img/ingresso_long.jpg" width="400" alt="L'ingresso nella longitudinale, con la quota e il terreno sopra"><br><sub>L'ingresso nella longitudinale, con la quota e il terreno sopra</sub></td><td width="50%" valign="top"><img src="img/ingresso_fronte.jpg" width="400" alt="L'ingresso visto da fuori, con le misure"><br><sub>L'ingresso visto da fuori, con le misure</sub></td></tr></table>

### Nord

La bussola non serve a disegnare la forma della grotta, ma solo a orientare il foglio. È un angolo solo per tutto il rilievo: un errore di qualche grado gira la pianta, non la deforma. Con **CST Scan** il programma confronta la bussola con la direzione del telefono a ogni stazione, scarta le letture disturbate da ferro o roccia magnetica e tiene il valore centrale. Con le altre scansioni si inserisce una misura fatta in grotta fra due punti riconoscibili. La declinazione magnetica viene dal modello mondiale WMM.

### Pianta

La pianta mostra pareti, quota del pavimento a fasce di colore, salti, pendenze e camini. Dove due gallerie passano una sopra l'altra, quella di sotto è tratteggiata. Tutto quello che il programma ricava da solo si può spostare, correggere o nascondere, e si aggiungono i simboli che una scansione non può conoscere: acqua, aria, concrezioni, armi.

![Pianta nel programma](img/disegno.jpg)

Ogni parte del disegno ha il suo livello, che si accende, si spegne o si schiarisce: pareti, isoipse, salti, rami, sezioni, simboli, esterno. Fuori dall'ingresso compaiono la roccia vista dalla scansione, le curve del terreno e la vegetazione.

![I livelli della pianta](img/livelli.jpg)

### Sezione longitudinale e sezioni trasversali

La longitudinale è sviluppata lungo l'asse. I rami che finirebbero sopra il profilo principale vengono spostati, con le linee di richiamo e la quota vera scritta accanto. Sopra la grotta c'è il profilo del terreno. Le sezioni trasversali si tagliano dove si vuole, e il tratto di parete che la scansione non ha visto resta segnato come interpolato.

![Sezione longitudinale nel programma](img/longitudinale.jpg)

### Vista 3D

La nuvola unita si gira e si taglia, con sezioni e simboli al loro posto. Serve soprattutto nelle grotte su più livelli, dove la pianta da sola inganna.

![Vista 3D colorata per quota](img/3d.jpg)

### Dalla nuvola alla sezione

Un piano di taglio scorre lungo la grotta. Quello che sta davanti sparisce, dietro resta la galleria e in rosso si vedono i punti della parete in quel punto. Quando il profilo è quello che serve, si fissa come sezione.

![La sezione S8 di Staricco nella nuvola](img/sez3d_S8.jpg)

Dai punti rossi il programma ricava il contorno. Un gruppo di punti staccato si toglie con il lazo o con la gomma, una parete che manca si aggiunge a matita e in tavola resta tratteggiata.

<table><tr><td width="50%" valign="top"><img src="img/sez3d_S4.jpg" width="400" alt="La sezione S4 di Staricco nella nuvola"><br><sub>La sezione S4 di Staricco nella nuvola</sub></td><td width="50%" valign="top"><img src="img/sez2d_S4.jpg" width="400" alt="La stessa sezione disegnata: in grigio i punti, in nero il contorno, in rosso tratteggiato la parete non vista"><br><sub>La stessa sezione disegnata: in grigio i punti, in nero il contorno, in rosso tratteggiato la parete non vista</sub></td></tr></table>

Tutte le sezioni si confrontano alla stessa scala, dall'ingresso al fondo.

![Le otto sezioni di Staricco](img/sezioni_tutte.jpg)

### Misure e controlli

Sviluppo reale e planimetrico, dislivello, estensione e volume. I rami sotto i 4 metri non contano nello sviluppo, come nelle norme del catasto SSI. Il dislivello si prende dal punto più alto e più basso del pavimento di tutta la grotta, non solo lungo l'asse.

Accanto ai numeri c'è l'elenco degli avvisi: buchi nella scansione, sezioni con il contorno incompleto, bussole in disaccordo, rami che forse continuano, altri possibili ingressi. Non sono errori del programma, sono i punti da guardare prima di considerare finito il rilievo.

![Numeri e avvisi di Staricco](img/numeri.jpg)

### Dati dal catasto ligure

Se la grotta è nel [Catasto Speleologico Ligure](https://www.catastogrotte.net/liguria/it/), il programma si collega al sito e ne legge la scheda pubblica. Si cerca per nome, numero o comune. Dalla scheda si riempiono le voci del cartiglio ancora vuote: nome, numero, comune, località, area carsica, coordinate e quota dell'ingresso e, quando ci sono, formazione geologica, idrologia e meteorologia. Quelle già scritte a mano restano, a meno di scegliere di sostituirle.

Sviluppo, dislivello ed estensione del catasto servono solo da confronto con la scansione, nel foglio di note che accompagna la tavola: **non correggono mai il rilievo**.

### Cartiglio

Le voci del cartiglio si riempiono da sole quando il dato viene dalla scansione o dal catasto, e ognuna dice da dove arriva. Quelle che nessuno può sapere al posto del rilevatore, come i nomi, la data o il grado del rilievo, restano segnate da completare.

![Cartiglio e controlli](img/cartiglio.jpg)

### Tavola

Un foglio A0 con pianta, sezioni, ingresso visto da fuori, dati, legenda, posizione e loghi dei gruppi. Le scale le propone il programma in base alla forma della grotta. Insieme alla tavola esce un foglio di note con quello che non torna e quello che va verificato.

![La tavola nel programma](img/tavola_app.jpg)

![Particolare della pianta di Staricco](img/pianta.jpg)

![Particolare delle sezioni di Staricco](img/sezioni.jpg)

### Esportazione

Una finestra sola elenca tutti i file che si possono produrre, con la data dell'ultima volta. Quando il disegno cambia, i file rimasti indietro vengono segnati da rifare.

![Finestra di esportazione](img/esporta.jpg)

## Le grotte fatte finora

Il Toolkit ha prodotto la tavola di **16 grotte**. Sviluppo e dislivello si riferiscono alla parte scansionata, che in alcuni casi è solo un pezzo della grotta: agli Scogli Neri, per esempio, sono i primi 60 metri. Diverse scansioni sono state fatte da altri speleologi.

| Grotta | Catasto | Scansioni fatte con | Sviluppo scansionato | Dislivello |
|---|---|---|---|---|
| Andrassa da Campagna | LI 548 | Scaniverse | 57 m | 22 m |
| Arma di Pedegallo | non a catasto | Scaniverse | 30 m | 6 m |
| Buranco de Strie | LI 315 | Scaniverse | 31 m | 23 m |
| Grotta degli Scogli Neri | LI 435 | Scaniverse | 60 m | 4 m |
| Grotta del Renovo | LI 256 | Scaniverse | 122 m | 10 m |
| Grotta dell'Orso | Piemonte | **CST Scan**, senza cartellini | 245 m | 16 m |
| Grotta della Ferrovia | LI 95 | Scaniverse | 46 m | 7 m |
| Grotta della Pollera | LI 24 | laser scanner da treppiede | 487 m | 68 m |
| Grotta di Valdemino | LI 160 | **CST Scan** con cartellini, più una nuvola da foto nella prima sala | 511 m | 28 m |
| Grotta Staricco | LI 136 | **CST Scan** con cartellini, più Scaniverse | 223 m | 28 m |
| Inghiottitoio Pian della Noce | LI 936 | Scaniverse | 23 m | 11 m |
| Murgantin | LI 765 | Scaniverse | 198 m | 22 m |
| Parmorari | non a catasto | altra app per iPhone | 71 m | 5 m |
| Pozzo delle Cento Corde | LI 137 | **CST Scan** con cartellini | 35 m | 23 m |
| Tana dell'Ermellino | LI 767 | Scaniverse | 117 m | 8 m |
| Tana di Monte Grosso | LI 1057 | Scaniverse | 48 m | 12 m |

Buranco de Strie: i numeri sono quelli del pozzo. Un'altra scansione segue la strada all'aperto e non è unita, perché il programma non ha trovato una sovrapposizione abbastanza sicura.

**Solo Cento Corde, Staricco e Valdemino hanno i cartellini.** Nelle altre la forma della grotta c'è, ma mancano punti fissi su cui misurare l'errore, e sulla precisione non c'è una certezza. La Pollera è un caso a parte: viene da un laser scanner su treppiede, che non deriva camminando come un telefono.

## Confronto con i rilievi del catasto

Il rilievo del catasto non corregge mai quello del programma, quindi serve da controllo indipendente. Il confronto con un disegno o una poligonale è stato possibile in dieci grotte.

### I numeri della scheda

| Grotta | Sviluppo: Toolkit | Catasto | Dislivello: Toolkit | Catasto | Cosa dice |
|---|---|---|---|---|---|
| Pozzo delle Cento Corde | 35 m | 36 m | 23 m | 24 m | torna |
| Grotta Staricco | 223 m | 230 m | 28 m | 27 m | torna |
| Inghiottitoio Pian della Noce | 23 m | 21 m | 11 m | 12 m | torna |
| Tana di Monte Grosso | 48 m | 56,5 m | 12 m | 11,5 m | due rami corti non scansionati |
| Andrassa da Campagna | 57 m | 45 m | 22 m | 25 m | noi contiamo anche due rami, 19 m |
| Murgantin | 198 m | 260 m | 22 m | 16 m | circa 80 m non scansionati |
| Grotta del Renovo | 122 m | 140 m | 10 m | 25 m | i 25 m non tornano con la descrizione della scheda |
| Arma della Strapatente | 104 m | 203 m | 17 m | 18 m | i 203 m non tornano col disegno della stessa grotta |
| Tana dell'Ermellino | 117 m | 210 m | 8 m | 11 m | manca il tratto finale; il rilievo del 1987 dice 130 m e 9 m |

Valdemino, Pollera, Scogli Neri e Buranco de Strie sono scansionate solo in parte: confrontare il totale non avrebbe senso.

### La forma della pianta

Il disegno si appoggia sulla pianta del Toolkit cercando la posizione migliore, con la scala libera entro il 10 %.

![Sei piante del Toolkit con sopra il disegno del catasto](img/confronto_catasto_sei.png)

*In grigio la pianta del Toolkit, in arancio il contorno del disegno. Di Scogli Neri si confronta solo il tratto scansionato: il bordo dritto è il taglio.*

| Grotta | Disegno | Area in comune | Controllo allo specchio | Metà delle pareti entro | Giudizio |
|---|---|---|---|---|---|
| Scogli Neri, primi 60 m | 1970, Gruppo Speleologico CAI Bolzaneto | 74 % | 42 % | 20 cm | la forma torna |
| Arma della Strapatente | 2006, R. Farinazzo, E. Massa, E. Quaglia, D. Vinai | 76 % | 51 % | 22 cm | la forma torna |
| Tana di Monte Grosso | 1978, Gruppo Speleologico Savonese | 61 % | 43 % | 28 cm | la forma torna, mancano due rami |
| Tana dell'Ermellino | 1987, C. Grippa e G. Calandri, G.S. Imperiese | 58 % | 43 % | 60 cm | la forma torna, il disegno è piccolo |
| Murgantin | 1972, Gruppo Grotte Genova | 29 % | 20 % | 28 cm | stesso percorso, disegno molto più stretto |
| Pozzo delle Cento Corde | 2010, Gruppo Grotte Borgio Verezzi | 70 % | 66 % | 30 cm | non decide |
| Andrassa da Campagna | 1970, C. Ravaccia, G.S.L. Issel | 62 % | 56 % | 20 cm | non decide |
| Grotta Staricco | 1948, L. Erizzo ed E. E. Coddè | 61 % | 58 % | 80 cm | non decide |

**Come si leggono.** L'area in comune è quella coperta da tutte e due le piante, divisa per l'area totale. Il controllo ripete il conto col disegno ribaltato allo specchio, sbagliato per forza: più i due numeri sono lontani, più la forma è davvero la stessa. Se sono vicini la pianta è tozza e il confronto **non decide**. Le pareti si misurano dove le due piante si sovrappongono. In scala 1:500 il tratto della penna copre da solo circa 25 cm. A Ermellino, Andrassa e Staricco la scala migliore sta al limite del 10 %, quindi questi tre confronti valgono meno.

I contorni della Strapatente e di Cento Corde non si mostrano: le schede del catasto vietano la riproduzione di quei due disegni.

A Scogli Neri il nord della tavola è preso dal disegno, quindi non è verificato.

### Contro una poligonale

| Grotta | Poligonale | In pianta | In quota |
|---|---|---|---|
| Pozzo delle Cento Corde | 2010, Gruppo Grotte Borgio Verezzi | 27 cm in media | 23,3 m contro 20,9 |
| Grotta della Pollera, 118 m in comune | poligonale 3D a catasto | 117,2 m contro 118,1 | 46,4 m di discesa contro 47,6 |
| Grotta di Valdemino | capisaldi già misurati | non verificata: le gallerie sono larghe | 7 cm di solito, 24 al massimo |

### Dove il confronto non c'è

Di Renovo e Pian della Noce a catasto non c'è un disegno. Alla Ferrovia l'unico rilievo a catasto è la tavola fatta col Toolkit. Pedegallo e Parmorari non sono a catasto. L'Orso è in Piemonte e il suo rilievo non è ancora stato cercato. Di Buranco de Strie esiste un rilievo del 2013, non ancora confrontato.

### Lo scivolamento lungo la galleria

In una galleria dritta e regolare le pareti sono quasi uguali anche un metro più avanti. Una scansione appoggiata troppo avanti o troppo indietro combacia lo stesso: è **scivolata** lungo la galleria.

![Di lato le pareti si staccano, lungo la galleria quasi no](img/scivolamento.png)

La prova è stata fatta agli Scogli Neri, spostando apposta un pezzo di galleria lungo 4 metri. Con 20 cm di errore di lato le pareti si staccano di 9 cm. Con 20 cm lungo la galleria si staccano di 3.

**Cosa vuol dire.** La larghezza e la forma di un passaggio sono controllate bene dalle pareti, la sua lunghezza molto meno. Anche gli errori misurati sulle pareti sono ottimisti in quella direzione.

**Cosa la tiene ferma:**

- i **cartellini**, che sono punti fissi in tutte le direzioni;
- la strada misurata dal telefono;
- bivi, curve, sale e concrezioni, dove la roccia cambia.

**Cosa fa il programma.** Quando cerca il posto di una scansione da zero e trova più posti buoni lungo la galleria, non decide e lo chiede. Quando invece si ripassa dallo stesso punto senza cartellino, lo scivolamento non viene segnalato. È un limite aperto.

**In pratica:** un cartellino all'inizio e uno alla fine di ogni galleria lunga e uguale, ribattuti al ritorno.

## Quanto è preciso

Queste sono le misure sulle due grotte rilevate con **CST Scan** e i cartellini (a Staricco insieme a cinque scansioni del 2024 fatte con Scaniverse). La chiusura è la distanza fra due copie della stessa parete registrate in momenti diversi.

| Grotta | Scansioni | Chiusura tipica prima | Dopo la correzione |
|---|---|---|---|
| Grotta Staricco | 256 | 14,1 cm | 2,3 cm |
| Pozzo delle Cento Corde | 133 | 5,5 cm | 2,0 cm |

La chiusura dopo la correzione è un numero ottimista, perché si misura sugli stessi punti usati per correggere. A Cento Corde, in una prova a parte, il calcolo è stato quindi rifatto lasciando fuori una ribattuta per volta e misurando l'errore proprio lì: **2,4 cm di mediana**, e nove volte su dieci meno di 6,8 cm.

### Le ribattute, stazione per stazione

Una **ribattuta** è una stazione registrata di nuovo quando ci si ripassa davanti. Se il telefono non sbagliasse, le due battute cadrebbero nello stesso punto. La distanza fra le due è l'errore accumulato nella strada fatta in mezzo.

I conti nelle tabelle sono questi:

- **Confronto**: ogni battuta si confronta con la precedente della stessa stazione. Una stazione registrata 10 volte dà 9 confronti, e ogni confronto è una distanza in centimetri. Il punto misurato è il centro del cartellino; dove manca, un dettaglio della roccia ritrovato nelle foto o la posizione del telefono.
- **Usati**: i confronti entrati nella correzione. Gli altri non tornavano con le pareti e sono stati esclusi: le colonne dei centimetri contano solo quelli usati.
- **Prima**: la distanza con le scansioni già unite, ma con la deriva non ancora corretta.
- **Dopo**: la distanza che resta fra gli stessi due punti a correzione finita.
- **Mediana**: si mettono le distanze in fila dalla più piccola alla più grande e si prende quella in mezzo. Metà dei confronti sta sotto e metà sopra. Se sono in numero pari, si fa la media delle due centrali. Rispetto alla media, un solo valore molto grande non la sposta.
- **Caso peggiore**: la distanza più grande della fila. Dice quanto si può sbagliare in un punto sfortunato, mentre la mediana dice come va di solito.

Un esempio con CS7 a Cento Corde, registrata 10 volte. Le nove distanze prima della correzione, in fila, sono 4,9 · 5,1 · 6,5 · 7,4 · **7,4** · 7,4 · 8,3 · 10,9 · 11,1 cm. Quella in mezzo, la quinta, è la mediana: 7,4 cm. L'ultima è il caso peggiore: 11,1 cm. Dopo la correzione la fila diventa 0,6 · 0,8 · 0,9 · 1,0 · **1,1** · 1,3 · 3,2 · 4,0 · 4,4 cm, quindi mediana 1,1 e caso peggiore 4,4 cm. Il caso peggiore di prima e quello di dopo possono essere due confronti diversi: quello da 11,1 cm è sceso a 4,0, mentre i 4,4 cm vengono da uno che partiva da 5,1.

La riga "Tutte" rifà il conto su tutti i confronti insieme: non è la media delle righe sopra.

Pozzo delle Cento Corde, una sessione, 9 stazioni e 36 ribattute:

| Stazione | Confronti | Usati | Prima, mediana | Prima, caso peggiore | Dopo, mediana | Dopo, caso peggiore |
|---|---|---|---|---|---|---|
| CS1 | 2 | 2 | 2,7 cm | 4,2 cm | 0,3 cm | 0,4 cm |
| CS3 | 2 | 2 | 9,1 cm | 10,7 cm | 0,6 cm | 0,6 cm |
| CS4 | 1 | 1 | 3,2 cm | 3,2 cm | 1,4 cm | 1,4 cm |
| CS5 | 8 | 8 | 3,7 cm | 14,4 cm | 1,4 cm | 4,4 cm |
| CS6 | 4 | 4 | 3,0 cm | 6,0 cm | 0,5 cm | 0,5 cm |
| CS7 | 9 | 9 | 7,4 cm | 11,1 cm | 1,1 cm | 4,4 cm |
| CS8 | 3 | 3 | 4,2 cm | 8,3 cm | 0,9 cm | 0,9 cm |
| S2 | 2 | 2 | 6,4 cm | 6,6 cm | 0,6 cm | 0,9 cm |
| S4 | 2 | 2 | 4,3 cm | 4,5 cm | 1,2 cm | 1,4 cm |
| Tutte | 33 | 33 | 5,1 cm | 14,4 cm | 0,9 cm | 4,4 cm |

Di solito, quindi, un ripassaggio mostrava 5,1 cm di errore, e dopo la correzione ne restano 0,9. Tre ribattute, senza il centro del cartellino, erano già state scartate prima: confrontando le foto delle due battute, il punto non era lo stesso o non si ritrovava.

Grotta Staricco, due sessioni nello stesso giorno, 57 ribattute. Dei 57 confronti, 52 sono dentro una sessione e 5 fra una sessione e l'altra. Le ribattute fatte subito dopo un salto di posizione del telefono non entrano nel conto:

| Stazione | Confronti | Usati | Prima, mediana | Prima, caso peggiore | Dopo, mediana | Dopo, caso peggiore |
|---|---|---|---|---|---|---|
| CS1 | 5 | 4 | 7,3 cm | 14,7 cm | 0,9 cm | 3,4 cm |
| CS2 | 1 | 0 | – | – | – | – |
| CS3 | 4 | 4 | 11,4 cm | 29,5 cm | 1,3 cm | 2,0 cm |
| CS4 | 5 | 5 | 10,2 cm | 11,5 cm | 2,4 cm | 3,3 cm |
| CS5 | 4 | 4 | 2,8 cm | 4,8 cm | 0,7 cm | 0,9 cm |
| CS6 | 3 | 3 | 37,9 cm | 40,1 cm | 1,1 cm | 1,3 cm |
| CS7 | 8 | 8 | 10,0 cm | 23,3 cm | 1,1 cm | 1,6 cm |
| CS8 | 6 | 6 | 19,4 cm | 25,8 cm | 1,1 cm | 1,6 cm |
| CS9 | 5 | 5 | 12,8 cm | 41,0 cm | 1,2 cm | 2,7 cm |
| CS10 | 5 | 5 | 18,3 cm | 29,6 cm | 0,9 cm | 1,9 cm |
| CS11 | 2 | 2 | 66,9 cm | 101,7 cm | 1,2 cm | 1,4 cm |
| CS12 | 3 | 3 | 7,5 cm | 35,0 cm | 0,5 cm | 0,8 cm |
| CS13 | 3 | 3 | 25,6 cm | 49,5 cm | 1,0 cm | 1,1 cm |
| CS14 | 2 | 2 | 2,9 cm | 4,8 cm | 0,7 cm | 0,8 cm |
| S1 | 1 | 1 | 32,7 cm | 32,7 cm | 0,7 cm | 0,7 cm |
| Tutte | 57 | 55 | 11,4 cm | 101,7 cm | 1,0 cm | 3,4 cm |

Di solito un ripassaggio mostrava 11,4 cm di errore, e dopo ne resta 1,0; il caso peggiore passa da 101,7 a 3,4 cm. Due confronti su 57 non tornavano con le pareti: il programma li ha tolti dalla correzione e segnalati. È una grotta più lunga e su più livelli, e il telefono ha perso la posizione più di una volta.

### Senza cartellini: la Grotta dell'Orso

Alla Grotta dell'Orso i cartellini non c'erano. Le stazioni sono state fatte su quello che si vedeva sulla parete, cercando di rimettere il telefono nello stesso punto a ogni ripassaggio. Le ribattute sono state molto meno precise:

| Stazione | Strada fatta fra le due battute | Distanza fra le due battute |
|---|---|---|
| S2 | 22 m | 34 cm |
| S5 | 54 m | 1,9 m |
| S4 | 179 m | 2,3 m |
| S1 | 628 m | 5,2 m |

Queste distanze sono quelle registrate dal telefono, prima di ogni correzione. Dentro ci sono due errori insieme: la deriva e il telefono appoggiato in un punto un po' diverso. Senza un cartellino non si possono separare. Anche nelle foto delle due battute il programma non ha ritrovato dettagli in comune, quindi **nessuna di queste ribattute è entrata nella correzione**.

La grotta è stata corretta solo con le pareti viste due volte, e una scansione si è spostata fino a 4,5 metri. Meno di metà delle scansioni, il 45 %, sta su un anello: per le altre non c'è un controllo. La forma generale si legge, ma le misure vanno prese con cautela. È il motivo per cui conviene mettere i cartellini.

### Valdemino: tre app nella stessa grotta

Il 27-12-2026, alla Grotta di Valdemino (LI 160 SV, Borgio Verezzi), le tre app sono state usate nella stessa uscita. È un rilievo parziale: 511 m dei 1442 m a catasto, 27,5 m di dislivello, tre ingressi.

<table><tr><td width="33%" valign="top"><img src="img/foto_valdemino_porta.jpg" width="270" alt="Grotta di Valdemino, la porta d'ingresso"><br><sub>Grotta di Valdemino, la porta d'ingresso</sub></td><td width="33%" valign="top"><img src="img/foto_valdemino_concrezioni.jpg" width="270" alt="Grotta di Valdemino, concrezioni"><br><sub>Grotta di Valdemino, concrezioni</sub></td><td width="33%" valign="top"><img src="img/foto_valdemino_cs3.jpg" width="270" alt="Grotta di Valdemino, un cartellino fra le concrezioni"><br><sub>Grotta di Valdemino, un cartellino fra le concrezioni</sub></td></tr></table>

Con **CST Scan** sono state fatte quattro sessioni con due iPhone. Il Toolkit ha unito da solo 453 pezzi di scansione su 456.

![Tavola A0 della Grotta di Valdemino](img/tavola_valdemino.jpg)

*La tavola uscita dal programma: pianta in scala 1:200 colorata per quota, longitudinale, 19 sezioni e i tre ingressi.*

In questa grotta c'è una poligonale già misurata, e il rilievo è stato confrontato con quella: spostato e girato tutto intero, senza piegarlo e senza cambiarne la scala. **Le quote tornano**: su 15 punti e 23 m di discesa la differenza è di 7 cm di solito e di 24 cm al massimo. **La pianta non è verificata**: le gallerie sono larghe, e i punti della poligonale cadono dentro la galleria anche piegando apposta il rilievo di 4 gradi. Per la pianta serve un'altra misura.

![Valdemino: il rilievo iPhone e i capisaldi della poligonale](img/valdemino_poligonale.jpg)

*In azzurro il rilievo di **CST Scan**, in arancione la poligonale con i suoi 24 capisaldi. A destra il profilo e le differenze di quota, caposaldo per caposaldo.*

**Cave Capture** e **Cave Trace** sono state confrontate con il rilievo di **CST Scan**, posando ogni loro pezzo intero sopra quello dell'iPhone. È un confronto fra app, non con una misura indipendente.

| | Cave Capture, con Insta360 X3 | Cave Trace, telefono Android |
|---|---|---|
| Tratto ripreso | da CS1 a CS6, in tre video | da CS5 a CS10 |
| Pareti rispetto a CST Scan | 4-6 cm | circa 4 cm |
| Spostamento lungo la strada | 24-31 cm di solito, fino a 1,2 m al buio | 39 cm di solito, fino a 61 cm |
| Distanze fra i cartellini | più corte, fino al 3 % | più corte, fino al 2 % |
| Altro | circa 130 m² di volta alta che il LiDAR non raggiunge | vede il 29 % della roccia vista da CST Scan nello stesso tratto |

![Valdemino: iPhone e Insta360 X3 a confronto](img/valdemino_x3.jpg)

*In azzurro quello che ha visto l'iPhone con **CST Scan**, in arancione la Insta360 X3 con **Cave Capture**. La croce è un cartellino letto dall'iPhone, il pallino lo stesso cartellino letto dalla X3.*

![Valdemino: iPhone e Cave Trace a confronto](img/valdemino_trace.jpg)

*Lo stesso confronto con **Cave Trace**, da CS5 a CS10.*

Le due app seguono la forma della grotta, e sulle pareti stanno a pochi centimetri dal LiDAR. Lungo la strada però accumulano errore. In **Cave Capture** riconoscere i posti dove si ripassa lo porta da 57 a 24 cm. Sono i primi risultati in grotta, con la prima versione del calcolo.

La prova ha fatto uscire anche i difetti da correggere: in **Cave Trace** quasi tutte le foto erano mosse, in **Cave Capture** le distanze vengono corte e al buio va peggio che con la luce.

### Come leggere questi numeri

I valori "dopo" di Cento Corde e Staricco sono bassi anche perché la correzione avvicina proprio quei punti: dicono che il conto torna, **non quanto il rilievo è preciso**. Per la precisione vale la prova che lascia fuori una ribattuta per volta.

Sono errori interni al rilievo. **Manca ancora la verifica con una poligonale misurata apposta**, e la tavola lo scrive nel cartiglio.

## Limiti

- Un ramo percorso solo all'andata non ha anelli: lì la deriva non si misura e non si corregge.
- In una galleria regolare, sempre uguale, molte posizioni combaciano allo stesso modo e l'unione va decisa a mano.
- Oltre i 5 metri il LiDAR del telefono non vede. Nelle sale alte la volta può mancare, e il disegno lo segnala.
- Il nord va controllato con una misura di bussola vera fra due punti riconoscibili.
- Simboli, salti e ingressi proposti dal programma vanno verificati da chi è stato in grotta.
- Il collegamento al catasto per adesso c'è solo con quello ligure, e solo in lettura: il programma non scarica i rilievi già depositati e non invia al catasto né dati né rilievi. Per le grotte di altre regioni le voci si scrivono a mano.

## Le app per la grotta

Le tre app usano gli stessi cartellini: fogli numerati con un quadrato bianco e nero di 8 cm, che si stampano dal Toolkit, si plastificano e si appendono alla parete. Un cartellino è un punto fisso, preciso a 1-2 cm. Ripassandoci davanti si misura quanto ha derivato il telefono, e la volta dopo si riprende il lavoro da lì.

Tutte e tre mostrano una bozza di rilievo, ma nessuna disegna quello definitivo. In grotta servono a registrare tutto e ad avvisare finché si è ancora in tempo per rifare; unione, correzioni e disegno si fanno a casa.

### Cosa esce dalle app

| App | Cosa si porta a casa |
|---|---|
| **CST Scan** | nuvola di punti a colori divisa in tratti, percorso, stazioni e cartellini, foto con la posizione da cui sono state scattate, note, passaggi segnati, bussola, riepilogo della sessione, bozza di rilievo in PDF |
| **Cave Trace** | foto con la posizione, percorso, stazioni e cartellini, note, passaggi segnati, bussola, bozza di rilievo sullo schermo: pianta, longitudinale, sezione e 3D |
| **Cave Capture** | i due video della camera; sul telefono percorso, stazioni, note, nord e bozza di rilievo in PDF |

Questi sono i dati di **CST Scan** a Staricco, prima che il Toolkit li corregga.

<table><tr><td width="50%" valign="top"><img src="img/tratto.jpg" width="400" alt="Un tratto solo: 900.000 punti con il colore della roccia"><br><sub>Un tratto solo: 900.000 punti con il colore della roccia</sub></td><td width="50%" valign="top"><img src="img/tratti.jpg" width="400" alt="Tutti i 205 tratti di una sessione, visti di fianco, un colore per tratto"><br><sub>Tutti i 205 tratti di una sessione, visti di fianco, un colore per tratto</sub></td></tr></table>

Nel Toolkit la sessione si apre così: a sinistra stazioni, percorso e foto, al centro la grotta colorata per quota, a destra i dati e gli avvisi. Qui è il Pozzo delle Cento Corde, 133 tratti e 1960 foto.

![Una sessione di CST Scan importata nel Toolkit](img/importa.jpg)

**CST Scan** e **Cave Trace** mandano al PC un file unico. Con **Cave Capture** si collegano il telefono e la camera, e il Toolkit copia schizzo e video.

<table><tr><td width="25%" valign="top"><img src="img/valdemino_trace_sessione.jpg" width="200" alt="Cave Trace: una sessione di Valdemino da mandare al PC"><br><sub>Cave Trace: una sessione di Valdemino da mandare al PC</sub></td><td width="25%" valign="top"><img src="img/valdemino_cap_sessione.jpg" width="200" alt="Cave Capture: una sessione di Valdemino con viste, 3D e tavola"><br><sub>Cave Capture: una sessione di Valdemino con viste, 3D e tavola</sub></td></tr></table>

### CST Scan

Si scarica da qui, aprendo il link sull'iPhone: [CST Scan su TestFlight](https://testflight.apple.com/join/Q2TAuyH3). TestFlight è l'app gratuita di Apple per le versioni di prova: se manca, la pagina dice come installarla. I posti per la prova sono limitati.

Per iPhone con LiDAR. Registra i punti delle pareti con l'istante in cui sono stati visti, il percorso del telefono, le stazioni, le foto e i sensori. Divide la sessione in tratti di circa 6 metri, che il Toolkit poi ricollega. Avvisa se si cammina troppo in fretta, se la parete è troppo liscia o buia e se la posizione è andata persa. Durante il rilievo mostra pianta, longitudinale, 3D e sezione nel punto in cui ci si trova; alla fine dice cosa conviene rifare prima di uscire.

Se la posizione si perde, l'app sospende punti e stazioni e chiede di tornare a un cartellino già registrato: inquadrandolo, il lavoro riprende dallo stesso sistema di coordinate. Lo stesso vale per una pausa, per il telefono scarico o per un'altra uscita. Le foto scattate alle stazioni servono a leggere i cartellini e a ritrovare il punto dove il cartellino manca. Quelle lungo il percorso si accendono solo per il video 3D: a Cento Corde ce n'era una ogni 28 cm.

Dalla 0.21 la scansione si sceglie all'inizio. **Guidata**: controlli e consigli a ogni passo. **Libera**: solo gli avvisi gravi, e gli altri consigli dietro un triangolo. Davanti a un cartellino già registrato il tasto della stazione diventa da solo **Ribatti**; **Ferma** è sempre in vista, e da lì si riprende o si salva.

<table><tr><td width="25%" valign="top"><img src="img/ios_nuova_sessione.jpg" width="200" alt="Guidata o libera, scelta alla partenza"><br><sub>Guidata o libera, scelta alla partenza</sub></td><td width="25%" valign="top"><img src="img/ios_schermo.jpg" width="200" alt="Lo schermo mentre si scansiona"><br><sub>Lo schermo mentre si scansiona</sub></td><td width="25%" valign="top"><img src="img/ios_ribatti.jpg" width="200" alt="Un cartellino già registrato: Ribatti"><br><sub>Un cartellino già registrato: Ribatti</sub></td><td width="25%" valign="top"><img src="img/ios_pausa.jpg" width="200" alt="Scansione ferma: riprendere o salvare"><br><sub>Scansione ferma: riprendere o salvare</sub></td></tr></table>

<table><tr><td width="25%" valign="top"><img src="img/ios_controllo.jpg" width="200" alt="Il controllo all'ingresso"><br><sub>Il controllo all'ingresso</sub></td><td width="25%" valign="top"><img src="img/ios_grotta_finora.jpg" width="200" alt="La pianta mentre si cammina"><br><sub>La pianta mentre si cammina</sub></td><td width="25%" valign="top"><img src="img/ios_sezione.jpg" width="200" alt="Una sezione fatta sul posto"><br><sub>Una sezione fatta sul posto</sub></td><td width="25%" valign="top"><img src="img/ios_riepilogo.jpg" width="200" alt="Il riepilogo a fine giro"><br><sub>Il riepilogo a fine giro</sub></td></tr></table>

<table><tr><td width="25%" valign="top"><img src="img/ios_grotta_finora_longi.jpg" width="200" alt="La grotta vista di fianco"><br><sub>La grotta vista di fianco</sub></td><td width="25%" valign="top"><img src="img/ios_colori_veri.jpg" width="200" alt="La pianta con i colori della roccia"><br><sub>La pianta con i colori della roccia</sub></td><td width="25%" valign="top"><img src="img/ios_3d.jpg" width="200" alt="La grotta in 3D"><br><sub>La grotta in 3D</sub></td><td width="25%" valign="top"><img src="img/ios_da_fare.jpg" width="200" alt="Cosa resta per la prossima uscita"><br><sub>Cosa resta per la prossima uscita</sub></td></tr></table>

A sessione finita l'app prepara una bozza di rilievo: un foglio A3 in PDF con pianta colorata per quota, longitudinale, sezioni, dati, legenda e 3D, da mandare al gruppo appena fuori. Le coordinate dell'ingresso compaiono solo se si accende la voce. Sul foglio c'è scritto che **la deriva non è corretta**: il rilievo vero lo fa il Toolkit.

![Bozza di rilievo di CST Scan](img/ios_tavola.jpg)

*Il modello del foglio, con i dati veri del Pozzo delle Cento Corde.*

### Cave Trace

Per i telefoni Android senza LiDAR. Il telefono segue il percorso con la fotocamera e scatta foto lungo la strada; le pareti che si vedono sullo schermo sono una stima, e bastano per una bozza di rilievo con pianta, longitudinale, sezione e 3D. Si segnano sul posto prosecuzioni, pozzi, strettoie, acqua, corrente d'aria e armi. Il formato è lo stesso di **CST Scan**, quindi il Toolkit legge la sessione allo stesso modo. La nuvola fitta dalle foto oggi si calcola con un programma a parte, non ancora dentro il Toolkit: per 1200 foto ci sono voluti circa 45 minuti, su un portatile con una scheda NVIDIA.

<table><tr><td width="25%" valign="top"><img src="img/trace_schermo.jpg" width="200" alt="Un anello chiuso su un cartellino"><br><sub>Un anello chiuso su un cartellino</sub></td><td width="25%" valign="top"><img src="img/trace_passaggi.jpg" width="200" alt="Pozzi, acqua, strettoie da segnare"><br><sub>Pozzi, acqua, strettoie da segnare</sub></td><td width="25%" valign="top"><img src="img/valdemino_trace_pianta.jpg" width="200" alt="La pianta di una sessione a Valdemino"><br><sub>La pianta di una sessione a Valdemino</sub></td><td width="25%" valign="top"><img src="img/valdemino_trace_riepilogo.jpg" width="200" alt="Il riepilogo a fine giro, a Valdemino"><br><sub>Il riepilogo a fine giro, a Valdemino</sub></td></tr></table>

Prima di partire l'app controlla bussola, luce, spazio libero e GPS. Durante il percorso avvisa quando mancano foto della volta o quando una parete è stata vista da una posizione sola, perché quei punti a casa non si potrebbero più ricostruire.

<table><tr><td width="25%" valign="top"><img src="img/trace_controllo.jpg" width="200" alt="Il controllo all'ingresso"><br><sub>Il controllo all'ingresso</sub></td><td width="25%" valign="top"><img src="img/valdemino_trace_longitudinale.jpg" width="200" alt="Valdemino vista di fianco"><br><sub>Valdemino vista di fianco</sub></td><td width="25%" valign="top"><img src="img/valdemino_trace_3d.jpg" width="200" alt="Valdemino in 3D"><br><sub>Valdemino in 3D</sub></td><td width="25%" valign="top"><img src="img/trace_da_rifare.jpg" width="200" alt="Prima di uscire: cosa rifare"><br><sub>Prima di uscire: cosa rifare</sub></td></tr></table>

### Cave Capture

Per chi ha una Insta360 X3: la camera sta sul casco e le mani restano libere. L'app avvia la ripresa, avvisa subito se la camera si ferma, calcola il percorso mentre si cammina e tiene stazioni, note e nord. A casa il Toolkit ricava percorso e pareti dai due video: circa un'ora e mezza di calcolo ogni 5 minuti di ripresa, con una scheda NVIDIA.

<table><tr><td width="25%" valign="top"><img src="img/cap_controllo.jpg" width="200" alt="Il controllo all'ingresso"><br><sub>Il controllo all'ingresso</sub></td><td width="25%" valign="top"><img src="img/valdemino_cap_pianta.jpg" width="200" alt="La pianta di una sessione a Valdemino"><br><sub>La pianta di una sessione a Valdemino</sub></td><td width="25%" valign="top"><img src="img/valdemino_cap_sezione.jpg" width="200" alt="Una sezione a Valdemino"><br><sub>Una sezione a Valdemino</sub></td><td width="25%" valign="top"><img src="img/valdemino_cap_riepilogo.jpg" width="200" alt="Il riepilogo a fine giro, a Valdemino"><br><sub>Il riepilogo a fine giro, a Valdemino</sub></td></tr></table>

Una misura presa a mano fra due stazioni, con un DistoX o con bussola e clinometro, si può confrontare subito con quella dell'app. A fine giro l'app compone una bozza di rilievo in PDF, per avere un'idea della grotta prima del calcolo sul PC.

<table><tr><td width="25%" valign="top"><img src="img/cap_nuova_sessione.jpg" width="200" alt="Una sessione nuova o ripresa"><br><sub>Una sessione nuova o ripresa</sub></td><td width="25%" valign="top"><img src="img/cap_passaggi.jpg" width="200" alt="Pozzi, acqua, aria da segnare"><br><sub>Pozzi, acqua, aria da segnare</sub></td><td width="25%" valign="top"><img src="img/cap_confronto.jpg" width="200" alt="Una misura di controllo col DistoX"><br><sub>Una misura di controllo col DistoX</sub></td><td width="25%" valign="top"><img src="img/cap_cosa_faccio.jpg" width="200" alt="Cosa fare quando qualcosa va storto"><br><sub>Cosa fare quando qualcosa va storto</sub></td></tr></table>

![Bozza di rilievo di Valdemino composta da Cave Capture](img/valdemino_cap_tavola.jpg)

<sub>Le schermate di Cave Trace e Cave Capture con sessione, pianta, vista di fianco, 3D, sezione, riepilogo e bozza sono della Grotta di Valdemino. Le altre vengono dai manuali e mostrano dati di esempio. Cave Capture non è un prodotto Insta360 e non è approvata da Insta360.</sub>

## Dalla grotta alla tavola

- Preparare i cartellini: si stampano dal Toolkit su A4, al 100 %.
- Cominciare la scansione fuori dall'ingresso, dove il GPS funziona.
- Far ripartire ogni scansione qualche metro dentro quella prima, e scansionare anche il ritorno: sono gli anelli che servono a correggere la deriva.
- A casa, copiare le scansioni nel Toolkit e avviare l'unione.
- Guardare le giunzioni segnalate, poi lanciare il rilievo.
- Correggere pianta e sezioni, aggiungere simboli e note, completare il cartiglio.
- Esportare la tavola e i file che servono.

## Formati

| In entrata | In uscita |
|---|---|
| sessioni di **CST Scan** e **Cave Trace** | tavola in PDF, PNG e SVG |
| LAS e LAZ (Scaniverse e altri) | disegno in DXF |
| PLY, PCD, PTS, XYZ, TXT, CSV | poligonale ricavata dall'asse in CSV |
| PTX da laser scanner | contorno della grotta in KML |
| video della Insta360 X3 | nuvola unita in LAS e PLY, video del volo |
| coordinate dei capisaldi in CSV | |

Il formato E57 non è ancora letto: va convertito prima in LAS o PTS.

## Requisiti

- Windows 10 o 11 a 64 bit
- 8 GB di memoria, meglio 16 per le grotte grandi
- 5 GB liberi sul disco
- scheda grafica con OpenGL, per il 3D e il video
- per i video della X3: scheda NVIDIA RTX con almeno 8 GB e circa 30 GB liberi

L'installazione scarica Python e le librerie e dura 10-20 minuti. Non servono permessi da amministratore. I calcoli si fanno sul PC, **le scansioni non vengono mandate a nessuno**; internet serve per i dati del catasto ligure, il modello del terreno e le cartine. L'interfaccia è in italiano e in inglese.

## Domande frequenti

### Serve per forza un iPhone?

Per il LiDAR oggi sì, un modello Pro dal 12 in poi. Chi ha già scansioni fatte con Scaniverse o con un laser scanner può usare direttamente il Toolkit.

### Si possono usare scansioni vecchie?

Sì, purché siano nuvole di punti in metri e si sovrappongano di qualche metro. A Staricco le scansioni del 2024 e quelle del 2026 stanno nello stesso rilievo.

### Sostituisce Therion o cSurvey?

No. Quelli partono da una poligonale misurata, il Toolkit da una nuvola di punti. Il disegno si esporta in DXF e la poligonale ricavata dall'asse in CSV, per chi vuole continuare altrove.

### Cosa succede se una giunzione è sbagliata?

Si apre nell'unione, si guarda il taglio e si stacca, oppure si sceglie un'altra delle posizioni trovate. Il rilievo si rifà con la giunzione corretta.

## In programma

- prove in grotta di **Cave Trace** e di **Cave Capture**
- nuvola fitta dalle foto di **Cave Trace** calcolata dentro il Toolkit
- confronto con una poligonale misurata apposta, per avere una precisione verificata

## Provarlo

Il Toolkit è **gratuito per usi non commerciali**: speleologia, catasto, studio, ricerca e didattica. Per un incarico pagato serve un permesso scritto. Il codice non è pubblico, tutti i diritti riservati.

Il setup del Toolkit, **CST Scan** su TestFlight e gli APK di **Cave Trace** e **Cave Capture** sono nella tabella [Scaricare](#scaricare).

Per segnalare un errore o inviare le scansioni di una grotta che non si uniscono: [cavesurveytoolkit@gmail.com](mailto:cavesurveytoolkit@gmail.com)

## Fonti e software usati

Fra le librerie libere su cui si appoggiano i programmi: Open3D, NumPy, SciPy, laspy, OpenCV, PyVista, Matplotlib e Qt nel Toolkit, OpenVIO e Ceres Solver in **Cave Capture**. **Cave Trace** usa ARCore di Google e, per la nuvola dalle foto, COLMAP. Le pareti dai video della X3 si calcolano con MASt3R (NAVER LABS Europe, CC BY-NC-SA 4.0) e MASt3R-Fusion: quella parte è solo per usi non commerciali.

Nelle immagini di questa pagina: terreno TINITALY 1.1 (INGV, CC BY 4.0), elementi esterni © OpenStreetMap, vegetazione Meta/WRI (CC BY 4.0).

Le schede delle grotte liguri sono del Catasto Speleologico Ligure.
