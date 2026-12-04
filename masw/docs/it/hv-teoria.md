---
description: "Basi teoriche dell'analisi congiunta MASW + H/V: curva H/V (HVSR), H/V da campo diffuso, ellitticità di Rayleigh, funzione obiettivo, ricerca per vicinati e verifica."
---

# Basi teoriche dell'analisi H/V

Questa pagina riassume i modelli e i criteri dell'**analisi congiunta MASW + H/V**: che cosa misura una curva H/V, come
la calcola MASW NX da un modello a strati, come combina le due misure, come esplora i modelli e che cosa controlla la
verifica. L'uso della scheda è in [Analisi congiunta MASW + H/V](congiunta.md), un caso completo in
[Esempio di calcolo H/V](hv-esempio.md).

## La curva H/V a stazione singola

Una stazione a tre componenti registra il rumore ambientale per qualche decina di minuti. Il rapporto fra lo spettro
delle componenti orizzontali e quello della verticale, mediato su molte finestre, è la **curva H/V** (Nakamura, 1989).
Su un sito con una copertura più morbida sopra un substrato rigido la curva ha un **picco** alla frequenza di
risonanza della copertura; per uno strato omogeneo di spessore H e velocità V~s~ su un semispazio molto più rigido:

$$ f_0 \approx \frac{V_s}{4H} $$

Il picco porta quindi informazione su **spessore e contrasto** della copertura, anche a profondità che la dispersione
di uno stendimento corto non raggiunge. Da solo però non separa V~s~ e H: un profilo più lento e sottile e uno più
veloce e spesso danno la stessa f~0~. La dispersione, che vincola bene le V~s~ superficiali, scioglie proprio questa
ambiguità: è il motivo per cui le due misure si usano insieme.

## Due modelli diretti

MASW NX confronta la curva misurata con una grandezza teorica del modello a strati, scelta con **La curva è**.

### Ellitticità di Rayleigh

Il rapporto |u~x~/u~z~| fra lo spostamento orizzontale e verticale in superficie del **modo fondamentale** di Rayleigh,
dagli stessi determinanti di Dunkin che danno le curve di dispersione. Ha in genere un picco netto vicino a f~0~ e,
per forti contrasti, una singolarità (u~z~ si annulla). Si usa quando la curva misurata rappresenta davvero
l'ellitticità, per esempio dopo un'elaborazione che isola le onde di Rayleigh.

### H/V da campo diffuso

In un **campo d'onde diffuso** l'energia media per direzione è proporzionale alla parte immaginaria della funzione di
Green con sorgente e ricevitore coincidenti (Sánchez-Sesma et al., 2011). In superficie:

$$ \left(\frac{H}{V}\right)^2 = \frac{\operatorname{Im}\left[G_{11} + G_{22}\right]}{\operatorname{Im}\left[G_{33}\right]} $$

Le funzioni di Green del mezzo a strati si scrivono come integrali in numero d'onda delle cedevolezze di superficie
per onde P-SV e SH; MASW NX le valuta così:

- l'**impedenza di superficie** si costruisce dal semispazio verso l'alto con le onde di ogni strato normalizzate al
  proprio bordo: compaiono solo esponenziali decrescenti, nessun problema numerico con strati spessi o alte frequenze;
- lo **smorzamento** ξ (predefinito 2 %, uguale per P e S) entra come velocità complesse c(1 − iξ): sposta i poli
  delle onde di superficie dall'asse reale e permette di integrare lungo la lentezza reale;
- l'integrale è **adattivo** (Gauss-Kronrod 7-15), con i punti di diramazione di ogni strato come bordi dei pannelli,
  fino a una lentezza poco oltre il più lento dei due **modi fondamentali di Rayleigh e di Love** a quella frequenza.

Il risultato contiene **onde di volume, onde di Rayleigh e onde di Love**, modi superiori compresi: è la grandezza
da confrontare con una misura di rumore ambientale. Rispetto all'ellitticità ha picchi più bassi e larghi, e lo
smorzamento li abbassa ancora.

!!! note "Il limite d'integrazione"
    Vicino a f~0~ il modo più lento è quello di **Love**, non di Rayleigh: fermare l'integrale al polo di Rayleigh, o a
    una lentezza fissa legata alla V~s~ più bassa, sbaglia la curva fino al 50 %. Per questo il limite segue a ogni
    frequenza il più lento dei due modi.

Il calcolo è verificato contro forme chiuse e un secondo calcolo indipendente: H/V costante del semispazio (1,3315
contro 1,3289 per ν = 0,25, scarto dovuto allo smorzamento), picco di uno strato su substrato a V~s~/4H, limiti alle
alte e basse frequenze, convergenza al tendere a zero dello smorzamento. I casi sono nel documento di
[Validazione](validazione.md).

## La funzione obiettivo

### Dispersione

Per ogni punto di picking il residuo è normalizzato dalla sua incertezza σ~i~ (metà della barra v~max~ − v~min~, o
il 5 % dove la barra manca); un modo che il modello non ha a quella frequenza vale un residuo di 5:

$$ M = \sqrt{\frac{\sum_i w_i \, r_i^2}{\sum_i w_i}}, \qquad r_i = \frac{v_i^{oss} - v_i^{calc}}{\sigma_i} $$

con i pesi w~i~ = 1, oppure la spaziatura in frequenza se si sceglie di pesare i punti con la loro spaziatura. Se è
attiva l'esclusione, i punti con lunghezza d'onda oltre due volte lo stendimento non entrano.

### Curva H/V

I residui sono sui **logaritmi**, normalizzati dall'incertezza logaritmica σ~ln~ (dalla banda della curva o dal 10 %),
con la **perdita di Huber** (Huber, 1964, soglia 1,345): oltre la soglia un residuo pesa linearmente invece che al
quadrato, così un tratto anomalo della misura non trascina il modello.

$$ H = \sqrt{\frac{2}{N}\sum_j \rho(e_j)} $$

$$ e_j = \frac{\ln HV_j^{calc} - \ln HV_j^{oss}}{\sigma_{\ln,j}} $$

$$ \rho(e) = \begin{cases} e^2/2 & |e| \le 1{,}345 \\ 1{,}345\,(|e| - 1{,}345/2) & |e| > 1{,}345 \end{cases} $$

Per residui piccoli H coincide con lo scarto quadratico medio. I logaritmi rendono il confronto relativo: un errore del
10 % pesa uguale su un picco di 5 e su un fondo di 1.

### Le due insieme

$$ J = w_M \frac{M}{M^*} + w_H \frac{H}{H^*} $$

M\* e H\* sono i minimi delle due **ricerche indipendenti**: dividendo per loro i due termini diventano confrontabili e
nessuno prevale per la sola scala o per il numero di punti. Con i pesi predefiniti 0,5/0,5, J ≈ 1 vuol dire che il
modello congiunto sta al minimo di entrambe le misure. Senza normalizzazione J = w~M~ M + w~H~ H.

## La ricerca per vicinati

Lo spazio dei parametri (le V~s~ e gli spessori non bloccati, entro i limiti della tabella degli strati) si porta al
cubo unitario. La **ricerca per vicinati** (Sambridge, 1999):

1. genera una popolazione iniziale, uniforme o a **ipercubo latino** (McKay et al., 1979), che copre meglio ogni
   parametro;
2. a ogni iterazione sceglie i modelli migliori e ricampiona la loro **cella di Voronoi** (la regione più vicina a
   quel modello che a ogni altro) con un cammino di Gibbs, un parametro alla volta;
3. rispetta i vincoli d'ordine (V~s~ che non diminuisce, semispazio più rigido) restringendo l'intervallo di ogni
   passo: nessun modello fuori dalla regione ammessa.

La ricerca impara dove stanno i modelli buoni senza linearizzare il problema. Il migliore di ogni ricerca è poi
**rifinito** con il simplesso di Nelder e Mead (1965), e la ricerca congiunta parte anche dai 10 migliori delle due
indipendenti. Il **quarto d'onda** su f~0~ serve solo a scartare dalla popolazione iniziale i modelli lontanissimi
dalla risonanza; il misfit usa sempre il calcolo completo.

Le tre ricerche (sola dispersione, sola H/V, congiunta) usano gli stessi limiti e lo stesso seme: con lo stesso seme e
gli stessi dati la corsa si ripete identica, qualunque sia il numero di processori.

!!! warning "Un insieme di modelli non è una probabilità"
    I modelli esplorati non sono un campione della distribuzione a posteriori: la ricerca si addensa dove il misfit è
    basso. Media, σ e percentili dicono quanto variano modelli ugualmente compatibili con i dati, non quanto è
    probabile ciascuno.

## La verifica

### Previsione dalla MASW

Fino a 50 modelli **accettati** della sola ricerca sulla dispersione (misfit entro il 20 % del minimo) prevedono la
curva H/V: mediana e banda 5°–95° punto per punto. È una prova **cieca**: quei modelli la curva non l'hanno vista.

### Identificabilità

Il **Jacobiano normalizzato** — derivata di ogni dato, diviso per la sua incertezza, rispetto al logaritmo di ogni
parametro, per differenze centrali con passo 2 % — dice quanto i dati sentono ogni parametro (la **sensibilità**,
radice della media dei quadrati di una colonna). Dalla sua scomposizione ai valori singolari:

- il **rango** (valori singolari sopra 10⁻³ volte il massimo) conta le combinazioni di parametri che i dati vincolano;
- il **numero di condizionamento** (massimo / minimo) dice quanto è vicina all'indeterminazione la combinazione peggiore;
- la **covarianza linearizzata** (JᵀJ)⁺ dà l'incertezza locale di ogni parametro e le **correlazioni** fra coppie.

### Ipotesi fisse

Sul modello congiunto si cambiano, una alla volta e con il solo calcolo diretto, ν (± 0,05), la densità superficiale
(± 10 %) e la profondità delle interfacce (± 10 %), e si misura di quanto si spostano f~0~ e la curva.

### Soglie della sintesi

| Indicatore | Nella norma se |
|---|---|
| Curva osservata dentro la banda prevista dalla sola MASW | ≥ 50 % dei punti |
| Scarto fra f~0~ calcolata e osservata | ≤ 10 % |
| Misfit MASW e H/V della congiunta rispetto ai minimi | ≤ 1,5 volte |
| Rango del problema linearizzato | pari al numero di parametri |
| Numero di condizionamento | ≤ 1 000 |
| Coppie di parametri con \|r\| ≥ 0,9 | nessuna |
| Spostamento di f~0~ con le ipotesi perturbate | ≤ 15 % |
| Modelli con misfit non calcolabile | nessuno |
| Variazione dell'H/V con integrazione raffinata (tolleranza 10⁻⁶, intervallo più ampio) | ≤ 3 % |
| Variazione di V~s,eq~ con pesi 0,25/0,75 e 0,75/0,25 | ≤ 5 % |

Un indicatore «da valutare» non è un errore: dice dove guardare. Le soglie qualificano la coerenza dell'analisi e non
sostituiscono il giudizio sulla qualità delle misure, sul significato fisico del picco e sulla geologia del sito.

## Limiti

- Il modello è **1D a strati orizzontali**: topografia, variazioni laterali e strati inclinati non sono rappresentati,
  e un picco H/V dovuto a loro vincola un profilo che non c'è.
- L'H/V da campo diffuso presuppone un campo d'onde **diffuso**; con sorgenti di rumore vicine e dominanti (traffico,
  macchinari) la misura può discostarsene. L'ellitticità rappresenta le sole onde di Rayleigh.
- Il **picco** vincola il modello solo se è una risonanza stratigrafica: stabilità nel tempo e fra le finestre, qualità
  della misura e geologia vanno controllate prima.
- Dispersione e curva H/V devono venire **dallo stesso sito**.

## Bibliografia

- Huber P.J. (1964). Robust estimation of a location parameter. *Annals of Mathematical Statistics*, 35, 73–101.
- McKay M.D., Beckman R.J., Conover W.J. (1979). A comparison of three methods for selecting values of input variables
  in the analysis of output from a computer code. *Technometrics*, 21, 239–245.
- Nakamura Y. (1989). A method for dynamic characteristics estimation of subsurface using microtremor on the ground
  surface. *Quarterly Report of RTRI*, 30(1), 25–33.
- Nelder J.A., Mead R. (1965). A simplex method for function minimization. *The Computer Journal*, 7, 308–313.
- Sambridge M. (1999). Geophysical inversion with a neighbourhood algorithm — I. Searching a parameter space.
  *Geophysical Journal International*, 138, 479–494.
- Sánchez-Sesma F.J. et al. (2011). A theory for microtremor H/V spectral ratio: application for a layered medium.
  *Geophysical Journal International*, 186, 221–225.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai?subject=Help%20MASW%20NX) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/masw/docs/it/hv-teoria.md).*
