---
description: "Analisi congiunta MASW + H/V (HVSR) in MASW NX: import della curva H/V, confronto con il modello, impostazioni, corsa con tre ricerche e verifica dell'analisi."
---

# Analisi congiunta MASW + H/V

La scheda **MASW + H/V** usa insieme la curva di dispersione e una curva **H/V a stazione singola** misurata sullo stesso
sito per vincolare **un solo profilo di V~s~**. La dispersione risolve bene la parte superficiale; la curva H/V porta
l'informazione sulla risonanza, cioè su spessore e contrasto della copertura, spesso più in profondità di quanto
raggiunga lo stendimento.

Caricare la curva, confrontarla con il modello e scegliere le impostazioni è gratuito; **Avvia l'analisi congiunta**
consuma crediti e si paga solo se consegna le soluzioni.

!!! tip "Provala subito con l'esempio"
    **File → Apri l'esempio** carica un progetto che ha già la curva H/V e l'analisi congiunta
    eseguita: apri la scheda **MASW + H/V** e sfoglia curva, risultati e verifica senza spendere
    crediti. Per rifare la corsa basta **Avvia l'analisi congiunta**. Il giro completo, con i numeri e una schermata
    per ogni passo, è in [Esempio di calcolo H/V](hv-esempio.md); modelli e soglie in
    [Basi teoriche dell'analisi H/V](hv-teoria.md).

![Scheda MASW + H/V dell'esempio: la curva H/V nel progetto, i dati letti dal file e le scelte d'uso nel calcolo](img/35-congiunta-scheda.png)

!!! note "Cosa serve prima"
    Il **picking** della curva di dispersione (scheda Spettri) e il **modello iniziale** con le V~s~ stimate (scheda
    Inversione). I limiti di V~s~ e di spessore e la freccia «V~s~ non diminuisce con la profondità» sono quelli della
    tabella degli strati: l'analisi congiunta li usa così come sono. Se la curva H/V indica una risonanza profonda,
    assicurati che il modello arrivi a quella profondità (aggiungi uno strato o allarga i massimi degli spessori).

## La curva H/V

**Importa curva…** apre, dentro la card, la lettura del file con un'anteprima. Nel progetto la curva entra solo con
**Applica la curva**.

Formati letti:

- il **CSV di HVSR NX** (colonne `f_Hz;hv;hv_piu;hv_meno;…`): riconosciuto da solo, con la banda H/V ± σ;
- i file **`.hv`** (frequenza, media, minimo, massimo; la f~0~ e il numero di finestre scritti nell'intestazione vengono
  letti);
- qualunque **testo a colonne** (`.txt`, `.csv`): indichi le colonne di frequenza, H/V media ed eventualmente dei limiti
  inferiore e superiore (numerate da 1; 0 = colonna assente), il separatore, i decimali con la virgola.

Le righe di intestazione si saltano da sole. Fino a 16 MB e 50 000 campioni; frequenze e valori devono essere positivi,
e dove ci sono i limiti deve valere inferiore ≤ media ≤ superiore.

![Import della curva H/V: a sinistra la lettura del file, a destra l'anteprima bilogaritmica con la banda della misura, i punti di calcolo e la f₀](img/29-congiunta-import.png)

### Uso nel calcolo

| Campo | Significato |
|---|---|
| **La curva è** | **H/V del rumore ambientale** si confronta con l'H/V da campo diffuso del modello; **ellitticità di Rayleigh** con l'ellitticità teorica del modo fondamentale. Non sono la stessa grandezza: scegli quella che hai misurato. |
| **Frequenza minima / massima** | La banda usata nel calcolo; 0 = primo o ultimo campione. I campioni fuori banda restano nel progetto e nel grafico. Restringila a dove la misura è affidabile. |
| **Punti di calcolo** | Da 6 a 500 su scala logaritmica (predefinito 40); 0 = tutti i campioni della banda. Più punti, corsa più lenta. |
| **Picco f~0~** | Dal file (se c'è), il più prominente nella banda, o il massimo nella banda. **f~0~ scelta** la impone a mano. |

!!! warning "Il massimo non è per forza la risonanza"
    Il picco individuato è un criterio numerico. Se sia davvero la frequenza di risonanza del sito lo dicono la stabilità
    del picco, la qualità della misura e la geologia: un picco antropico o topografico vincola un modello che non c'è.

## Confronto prima dell'analisi

Con una curva nel progetto, il pannello **Curva H/V e modello** (lo stesso grafico della scheda Inversione) mostra
insieme la curva osservata con la sua banda, l'ellitticità di Rayleigh del modello iniziale e della soluzione scelta e,
per un H/V ambientale, l'**H/V da campo diffuso** del modello. È il modo più rapido per vedere se profilo e misura
raccontano la stessa risonanza prima di spendere crediti.

![Confronto: curva osservata con banda, ellitticità del modello iniziale e invertito, H/V da campo diffuso](img/30-congiunta-confronto.png)

## Impostazioni

Il pannello **Impostazioni** è chiuso all'apertura; i valori predefiniti vanno bene per una prima corsa.

| Gruppo | Campi |
|---|---|
| **Pesi** | Peso MASW e peso H/V (predefiniti 0,5 e 0,5). **Rendi confrontabili i due misfit**: ogni termine si divide per il minimo della sua ricerca indipendente, così nessuno dei due prevale per la sola scala o per il numero di punti. **Sensibilità ai pesi**: a fine corsa dice quale modello vincerebbe con pesi 0,25/0,75 e 0,75/0,25. |
| **Curva H/V** | Usa la banda della curva come incertezza; incertezza dove la banda manca (10 %); **smorzamento del terreno** (2 %), che abbassa e allarga i picchi del campo diffuso. |
| **Dispersione** | Incertezza dei punti senza barra (5 %); **esclusione dei punti con λ oltre due volte lo stendimento** (lo stendimento viene dalle tracce selezionate); peso dei punti con la loro spaziatura in frequenza. |
| **Vincoli** | Semispazio più rigido di ogni strato; vaglio dei modelli iniziali con il quarto d'onda su f~0~ (sceglie solo da dove partire, il misfit usa sempre il calcolo completo). |
| **Ricerca** | Modelli iniziali, iterazioni, modelli per iterazione, celle ricampionate, **seme**, popolazione iniziale stratificata, cammino che prosegue nella cella, valutazioni della rifinitura locale. |
| **Verifica** | Modelli per la previsione, tolleranza dei modelli accettati, passo delle derivate, tolleranza della SVD. |

Con lo stesso **seme**, gli stessi dati e le stesse impostazioni la corsa si ripete identica; vuoto = casuale.

## La corsa

**Avvia l'analisi congiunta** esegue, in un'unica corsa:

1. una ricerca sulla **sola dispersione**;
2. una ricerca sulla **sola curva H/V**;
3. la ricerca **congiunta**, che parte anche dai migliori modelli delle prime due.

Ogni ricerca è una **ricerca per vicinati** (Sambridge, 1999) sugli stessi limiti della tabella degli strati, seguita
da una rifinitura locale del modello migliore. La card **Corsa dell'analisi** mostra le quattro fasi (le tre ricerche e
la verifica) con il numero di modelli di ciascuna: la fase in corso è evidenziata, quelle concluse hanno il segno di
spunta. Sotto, la barra dà l'avanzamento complessivo, l'iterazione, il misfit migliore e il tempo trascorso.
**Interrompi** ferma la corsa senza addebito. Con le impostazioni predefinite la corsa dura in genere pochi minuti.

![Corsa dell'analisi in avanzamento: sola dispersione conclusa, ricerca sulla sola curva H/V in corso, barra con iterazione, misfit e tempo trascorso](img/33-congiunta-corsa.png)

Alla fine le **soluzioni congiunte prendono il posto di quelle dell'inversione**: le sfogli nella scheda Inversione, e
categoria e relazione usano la soluzione scelta come sempre. Se poi lanci un'inversione normale, le sue soluzioni
sostituiscono quelle congiunte e l'esito dell'analisi congiunta esce dal progetto.

![Risultati: curva H/V osservata con le curve dei migliori delle tre ricerche, e i tre profili Vs](img/31-congiunta-risultati.png)

## La verifica

Sotto i risultati, **Verifica dell'analisi** raccoglie gli indicatori in sei schede. Non c'è un voto complessivo: ogni
indicatore dice una cosa sola, con la sua soglia («nella norma» / «da valutare»).

| Scheda | Cosa contiene |
|---|---|
| **Sintesi** | Gli indicatori per ambito: compatibilità dei dati, identificabilità, ipotesi fisse, regolarità numerica, pesi. |
| **Previsione dalla MASW** | La curva H/V prevista dai modelli accettati della **sola** ricerca sulla dispersione, che la curva non l'ha vista: mediana e banda 5°–95°, punto per punto con il residuo e se l'osservata ci cade dentro. |
| **Tre ricerche** | Funzione obiettivo, misfit MASW e H/V, modelli generati, validi, accettati, non calcolabili di ogni ricerca; grafico della convergenza. |
| **Parametri** | Per ogni V~s~ e spessore: valore congiunto, sensibilità ai dati MASW e H/V, incertezza locale, e media, σ, CV e percentili nei modelli della sola MASW. |
| **Correlazioni e rango** | Valori singolari, rango e condizionamento del problema linearizzato; coppie di parametri correlate e matrice delle correlazioni. |
| **Robustezza** | Sei ipotesi fisse perturbate (ν ± 0,05, densità superficiale ± 10 %, profondità delle interfacce ± 10 %) con lo spostamento di f~0~; pesi diversi; stabilità del calcolo diretto. |

![Verifica dell'analisi, scheda Sintesi: gli indicatori per ambito con valore ed esito](img/34-congiunta-sintesi.png)

![Correlazioni e rango: valori singolari, coppie correlate e matrice delle correlazioni](img/32-congiunta-correlazioni.png)

!!! tip "Come leggerla"
    - **Previsione dalla MASW fuori banda** non vuol dire dati incompatibili: spesso la dispersione non vincola la parte
      profonda del profilo, ed è proprio quello che la curva H/V aggiunge.
    - **Misfit della congiunta molto più alti dei minimi delle ricerche separate**: le due misure tirano in direzioni
      diverse. Controlla banda e tipo della curva, il picking alle basse frequenze e la profondità del modello.
    - **Coppie con |r| ≥ 0,9** e **rango minore dei parametri**: alcuni parametri si compensano (tipicamente spessore e
      V~s~ dello stesso strato) e i dati non li distinguono. Riduci gli strati o blocca ciò che sai.
    - L'insieme dei modelli esplorati **non è una distribuzione di probabilità**: dice quanto variano modelli ugualmente
      compatibili con i dati, non quanto è probabile ciascuno.

## Relazione

Con un'analisi congiunta eseguita, la relazione ha la sezione **Analisi congiunta MASW + H/V**: metodo, dati e
impostazioni (file, banda, punti, pesi, modelli, seme), esito delle tre ricerche, le figure (curva H/V, previsione dalla
MASW, convergenza, profili), gli indicatori della verifica, i parametri e le ipotesi perturbate. Le stesse figure si
esportano in DXF e PDF dalla scheda Relazione. Se i dati sono cambiati dopo l'analisi, la sezione lo dichiara.
