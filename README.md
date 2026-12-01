# Il telefono sa cosa stai facendo?

**Riconoscere le attività dai sensori dello smartphone con il k-means**

Progetto per il corso di *Principi e modelli della percezione*, Università degli Studi di Milano.

Autori: Rota Alessandro, Horri Mohamed (matricole 50565A, 63702A).

## La domanda

Uno smartphone ha due sensori di movimento, l'accelerometro e il giroscopio. Ci siamo chiesti se un algoritmo di clustering, il k-means, riesce a capire che cosa sta facendo una persona guardando solo i numeri che escono da questi sensori, senza che nessuno gli dica la risposta.

La risposta è sì, almeno in parte. Il k-means trova da solo tre gruppi: le persone **in movimento**, quelle **ferme in verticale** (sedute o in piedi) e quelle **sdraiate**. Il 98,9% delle finestre di segnale finisce nel gruppo giusto. Le attività che si somigliano molto, come stare seduti e stare in piedi, invece restano insieme.

![Lo stato vero e i gruppi trovati dal k-means](figure/09_vero_e_kmeans.png)

*A sinistra i punti sono colorati con lo stato del corpo vero, che il k-means non vede. A destra sono colorati con i gruppi trovati dal k-means, e le X sono i centri dei gruppi. In orizzontale c'è l'inclinazione del busto in gradi, in verticale l'intensità del movimento in g, su scala logaritmica.*

## Perché c'entra la percezione

Sappiamo che il movimento da solo dice molto. Negli esperimenti di Johansson (1973) bastavano alcuni punti luminosi sulle articolazioni di una persona al buio per capire se camminava o correva.

Il k-means, poi, raggruppa le cose vicine e simili senza conoscere le etichette, un po' come fa la nostra percezione con le leggi della Gestalt di vicinanza e somiglianza. Il centro di ogni gruppo si può vedere come il prototipo di una categoria.

## Il dataset

Abbiamo usato il dataset pubblico *Human Activity Recognition Using Smartphones* (Anguita e colleghi, 2013), che si trova sull'archivio UCI con licenza CC BY 4.0 (DOI [10.24432/C54S4K](https://doi.org/10.24432/C54S4K)).

Trenta volontari tra i 19 e i 48 anni hanno fatto sei attività in laboratorio con uno smartphone legato in vita: camminare, salire le scale, scendere le scale, stare seduti, stare in piedi e stare sdraiati. Il telefono registrava accelerometro e giroscopio 50 volte al secondo, e i ricercatori hanno filmato le prove per sapere sempre quale attività era in corso. Il segnale è diviso in pezzi di 2,56 secondi che chiamiamo finestre: in tutto sono 10.299 e ognuna è un campione.

Gli autori del dataset avevano già calcolato 561 variabili per ogni finestra, ma sono troppe da spiegare e non hanno più un'unità di misura. Per questo siamo partiti dal segnale grezzo e abbiamo calcolato noi tre variabili:

| Variabile | Che cosa misura | Unità |
|---|---|---|
| inclinazione | quanto è inclinato il busto (0° dritto, 90° sdraiato) | gradi |
| intensità | quanto il corpo sobbalza | g |
| rotazione | quanto il corpo gira mentre si muove | gradi al secondo |

## Che cosa abbiamo fatto

Prima di usare il k-means abbiamo scritto una previsione, ragionando solo su quello che i sensori possono sentire: se il corpo si muove e se il busto è dritto o sdraiato. Incrociando queste due cose ci aspettavamo al massimo tre stati del corpo.

Poi abbiamo messo le tre variabili sulla stessa scala con lo z-score. Senza questo passaggio l'intensità, che ha numeri molto piccoli, non contava quasi niente nel calcolo delle distanze. Abbiamo anche visto che, senza normalizzare, i gruppi cambiavano solo perché misuravamo la rotazione in radianti invece che in gradi.

Per scegliere il numero di gruppi abbiamo usato il metodo del gomito e la silhouette. Tutti e due indicano 3 gruppi (silhouette 0,70). Solo alla fine abbiamo confrontato i gruppi con le attività vere.

## Che cosa abbiamo trovato

La previsione è confermata. I tre gruppi corrispondono a in movimento (camminare e fare le scale), fermo in verticale (seduto o in piedi) e sdraiato. Il 98,9% delle finestre è nel gruppo giusto, e il risultato vale anche per persone nuove: costruendo i gruppi con 21 volontari, il 99,0% delle finestre degli altri 9 finisce nel gruppo giusto. Anche il volontario peggiore arriva al 90,3%.

Gli errori sono pochi e quasi sempre si spiegano. Il caso più frequente sono persone sedute ma inclinate di circa 54°, probabilmente appoggiate allo schienale, che il k-means mette tra gli sdraiati.

Le informazioni che contano sono due: quanto ci muoviamo e come siamo inclinati. Se togliamo l'inclinazione, le finestre nel gruppo giusto scendono all'80%. Se togliamo l'intensità o la rotazione non cambia quasi niente, perché dicono la stessa cosa.

Più variabili non vuol dire un risultato migliore. Con tutte le 561 variabili degli autori il k-means vede soprattutto la differenza tra chi si muove e chi sta fermo, e con tre gruppi scende all'81%. Abbiamo misurato il motivo: in quelle variabili la postura pesa solo il 16% della varianza, mentre con le nostre tre pesa il 33%.

Se chiediamo al k-means più di tre gruppi, le divisioni arrivano in un ordine preciso: prima il movimento, poi la postura, poi la forza del passo.

![Come si dividono i gruppi al crescere di k](figure/12_divisioni_per_k.png)

*Ogni riga è un k-means con un numero diverso di gruppi. Ogni blocco è un gruppo, largo quanto il numero di finestre che contiene e colorato con lo stato del corpo più frequente al suo interno.*

Seduto e in piedi non si separano mai: con il telefono in vita il busto è dritto in tutti e due i casi, e il k-means raggruppa per le differenze più evidenti.

## Cosa c'è nel repository

```
├── Sensori_e_kmeans.ipynb     tutta l'analisi, dal download dei dati ai grafici
├── Presentazione.pptx         16 slide, con il discorso negli appunti
├── requirements.txt           le librerie Python che servono
├── dati/
│   ├── finestre_sensori.csv   le variabili calcolate per ogni finestra
│   └── esempi_segnale.csv     tre finestre di segnale grezzo, per il primo grafico
└── figure/                    i 13 grafici del notebook in PNG
```

Il file `finestre_sensori.csv` ha una riga per ogni finestra, con il volontario, l'attività, il gruppo train/test scelto dagli autori, l'inclinazione, l'intensità e la rotazione. Le figure sono salvate senza titolo, perché nelle slide il messaggio è già scritto nel titolo della slide.

## Come sono fatti i grafici

In tutti i grafici blu, arancione e verde indicano sempre e solo i tre stati del corpo (in movimento, fermo in verticale, sdraiato). Tutto il resto è in grigio. Ogni asse ha la sua unità di misura, i numeri sono scritti all'italiana e il titolo di ogni grafico dice qual è il messaggio. Quando ci sono due o più serie c'è una legenda, e il testo resta sempre nero: il colore è solo sui punti, sulle linee e sulle barre. Abbiamo controllato che i tre colori si distinguano anche per chi è daltonico.



## Fonti

D. Anguita, A. Ghio, L. Oneto, X. Parra, J. L. Reyes-Ortiz (2013). *A Public Domain Dataset for Human Activity Recognition Using Smartphones*. 21st European Symposium on Artificial Neural Networks (ESANN). Dataset: UCI Machine Learning Repository, licenza CC BY 4.0, DOI 10.24432/C54S4K.

G. Johansson (1973). *Visual perception of biological motion and a model for its analysis*. Perception & Psychophysics, 14, 201-211.
