# Cenni teorici

Questa pagina riassume il modello di calcolo e le verifiche di Truss NX. I riferimenti sono le **NTC 2018**, l'**EN 1993-1-1 (EC3)** per l'acciaio e l'**EN 1995-1-1 (EC5)** per il legno. Le prove del motore e i limiti sono in [Validazione e limiti](validazione.md).

## Unità, assi e segni

Il motore usa m, m², m⁴, kN, kN/m² e kN/m³. L'asse x è orizzontale verso destra, y verticale verso l'alto. Lo sforzo normale N è **positivo a trazione** e negativo a compressione. Lo sfruttamento è η = |N_Ed|/R_d: l'asta è verificata se η ≤ 1.

## Il modello a bielle

Ogni asta è rettilinea, incernierata agli estremi e collegata senza eccentricità. Ha due soli spostamenti nodali per estremo e rigidezza assiale EA/L. Non trasmette momento o taglio.

Per un'asta fra i nodi i e j:

$$
L=\sqrt{\Delta x^2+\Delta y^2},\qquad c=\frac{\Delta x}{L},\qquad s=\frac{\Delta y}{L}
$$

La matrice di rigidezza nel riferimento globale è

$$
\mathbf{k}=\frac{EA}{L}
\begin{bmatrix}
c^2&cs&-c^2&-cs\\
cs&s^2&-cs&-s^2\\
-c^2&-cs&c^2&cs\\
-cs&-s^2&cs&s^2
\end{bmatrix}
$$

### Metodo degli spostamenti

L'assemblaggio delle aste dà **K u = p**. Separando i gradi di libertà liberi da quelli vincolati si risolve il sistema ridotto; una stessa fattorizzazione serve tutte le condizioni. Per ogni condizione lo sforzo normale si ricava dagli spostamenti:

$$
N=\frac{EA}{L}\left[(u_{jx}-u_{ix})c+(u_{jy}-u_{iy})s\right]
$$

Le reazioni sono le forze dei vincoli sui nodi. Il motore controlla anche l'equilibrio globale di forze e momento. Le combinazioni si ottengono per sovrapposizione lineare degli spostamenti; N, carichi e reazioni usano gli stessi coefficienti.

### Peso proprio ai nodi

Il peso di un'asta è A·L·γ. Il modello lo sostituisce con due forze verticali uguali:

$$
F_{y,i}=F_{y,j}=-\frac{A L\gamma}{2}
$$

È un'azione G1 con Id 1. Non produce flessione locale dell'asta.

### Labilità

Una travatura piana è isostatica e stabile se la matrice di equilibrio ha rango 2n e m + r = 2n, con n nodi, m aste e r reazioni vincolate distinte. Il solo conteggio non basta: un meccanismo può avere conteggio corretto. Il motore controlla quindi anche la risolvibilità numerica e, quando riconosce un movimento libero, segnala il nodo e la direzione.

La verifica di labilità non è un'analisi non lineare di stabilità globale. Strutture molto mal condizionate possono essere respinte.

## Combinazioni NTC 2018

I coefficienti predefiniti appartengono alla colonna **STR/A1** della Tab. 2.6.I e alla Tab. 2.5.I delle NTC 2018. Sono modificabili nel passo Combinazioni e riportati in relazione.

### Coefficienti parziali γ

| Azione | Sfavorevole | Favorevole |
|---|---:|---:|
| G1 permanenti strutturali | 1,30 | 1,00 |
| G2 permanenti non strutturali | 1,50 | 0,80 |
| Q variabili | 1,50 | 0,00 |

Le azioni permanenti entrano tutte sfavorevoli o tutte favorevoli. Il secondo caso serve, per esempio, quando il vento solleva la copertura.

### Coefficienti ψ e durata per il legno

| Categoria | ψ0 | ψ1 | ψ2 | Durata predefinita |
|---|---:|---:|---:|---|
| Permanente strutturale G1 | — | — | — | permanente |
| Permanente non strutturale G2 | — | — | — | permanente |
| Manutenzione delle coperture, cat. H | 0,0 | 0,0 | 0,0 | media |
| Neve fino a 1000 m | 0,5 | 0,2 | 0,0 | breve |
| Neve oltre 1000 m | 0,7 | 0,5 | 0,2 | media |
| Vento | 0,6 | 0,2 | 0,0 | breve |
| Variabile generica | 0,7 | 0,5 | 0,3 | media |

La variabile generica usa i valori della categoria A e va adattata al caso reale. La durata predefinita della manutenzione è una scelta cautelativa; per la neve fino a 1000 m la breve durata è il minimo e il progettista la aumenta quando il sito lo richiede.

### SLU e SLE

La combinazione fondamentale SLU è

$$
\gamma_{G1}G_1+\gamma_{G2}G_2+\gamma_Q Q_{k1}+\sum_i\gamma_Q\psi_{0,i}Q_{ki}
$$

Ogni condizione variabile fa a turno da azione principale; il generatore aggiunge anche la combinazione con sole permanenti e le varianti favorevoli.

Le combinazioni SLE sono:

$$
\begin{aligned}
\text{rara: }&G_1+G_2+Q_{k1}+\sum_i\psi_{0,i}Q_{ki}\\
\text{frequente: }&G_1+G_2+\psi_{1,1}Q_{k1}+\sum_i\psi_{2,i}Q_{ki}\\
\text{quasi permanente: }&G_1+G_2+\sum_i\psi_{2,i}Q_{ki}
\end{aligned}
$$

Condizioni della stessa categoria sono alternative. La manutenzione non si combina con neve e vento. Le combinazioni duplicate si scrivono una volta sola.

Le verifiche delle aste usano **solo le SLU**. Le SLE forniscono spostamenti e sforzi, ma Truss NX non verifica le frecce rispetto a un limite.

## Proprietà delle sezioni

Le proprietà sono calcolate dalle misure, rispetto al **baricentro**. Per un contorno poligonale, con

$$
d_i=x_i y_{i+1}-x_{i+1}y_i
$$

si ottengono, per esempio,

$$
A=\frac{1}{2}\sum_i d_i,\qquad
J_x=\frac{1}{12}\sum_i\left(y_i^2+y_i y_{i+1}+y_{i+1}^2\right)d_i
$$

e analogamente Jy e Jxy. Una prima integrazione trova il baricentro; la seconda avviene attorno al baricentro. Gli assi principali seguono da

$$
J_{1,2}=\frac{J_x+J_y}{2}\pm\frac{1}{2}\sqrt{(J_x-J_y)^2+4J_{xy}^2}
$$

Rettangoli, cerchi e tubi circolari hanno formule analitiche. I raccordi dei profili I, degli angolari e dei tubi rettangolari sono inclusi nella geometria. I campi pieni e vuoti di una sezione generica sono additivi e non devono sovrapporsi.

### Assi rispetto alla travatura

L'asse verticale della sezione sta nel piano della travatura: i profili I sono «in piedi». Perciò

$$
J_x=\int_A y^2\,dA
$$

governa l'inflessione nel piano, mentre

$$
J_y=\int_A x^2\,dA
$$

governa quella fuori piano. Non è possibile ruotare la sezione di una singola asta.

## Acciaio EC3: classe e resistenza

Il catalogo comprende S235, S275, S355 e S450 per spessori fino a 40 mm. Fyk e Ftk devono essere già pertinenti allo spessore: il nome non attiva un declassamento automatico.

### Classificazione

Con Fyk in MPa:

$$
\varepsilon=\sqrt{\frac{235}{f_{yk}}}
$$

| Parte compressa | Classe 1 | Classe 2 | Classe 3 |
|---|---:|---:|---:|
| Parti interne, c/t | ≤ 33ε | ≤ 38ε | ≤ 42ε |
| Ali sporgenti, c/t | ≤ 9ε | ≤ 10ε | ≤ 14ε |
| Tubi circolari, D/t | ≤ 50ε² | ≤ 70ε² | ≤ 90ε² |

Oltre i limiti di classe 3 la sezione è classe 4. Per gli angolari si controllano h/t e (b + h)/(2t). Le sezioni piene sono classe 1; una generica è assunta classe 1 con avviso in compressione.

Una sezione di **classe 4 in compressione è non verificabile**: l'area efficace non è trattata. In sola trazione la classe non blocca la verifica.

### Trazione e compressione

I coefficienti predefiniti sono γM0 = 1,05, γM1 = 1,05 e γM2 = 1,25. In trazione:

$$
N_{pl,Rd}=\frac{A f_{yk}}{\gamma_{M0}},\qquad
N_{u,Rd}=\frac{0{,}9 A_{net} f_{tk}}{\gamma_{M2}}
$$

$$
N_{t,Rd}=\min(N_{pl,Rd};N_{u,Rd}),\qquad A_{net}=A(1-r)
$$

dove r è la riduzione di area per fori assegnata all'asta. Per classi 1–3 in compressione:

$$
N_{c,Rd}=\frac{A f_{yk}}{\gamma_{M0}}
$$

## Legno EC5: resistenza di progetto

Sono ammessi legno massiccio e lamellare con sezioni rettangolari, circolari o generiche **piene**. Le sezioni cave sono respinte.

### kmod e γM

La resistenza di progetto è

$$
f_d=\frac{k_{mod}f_k}{\gamma_M}
$$

| Durata | Classi di servizio 1 e 2 | Classe di servizio 3 |
|---|---:|---:|
| Permanente | 0,60 | 0,50 |
| Lunga | 0,70 | 0,55 |
| Media | 0,80 | 0,65 |
| Breve | 0,90 | 0,70 |
| Istantanea | 1,10 | 0,90 |

Il kmod di una combinazione è quello dell'azione **di durata più breve** fra quelle presenti con coefficiente non nullo. Una combinazione con sforzo minore può quindi governare rispetto a una con sforzo maggiore ma durata più breve.

| Produzione | Massiccio γM | Lamellare γM |
|---|---:|---:|
| Colonna A: senza controllo continuativo | 1,50 | 1,45 |
| Colonna B: con controllo continuativo | 1,45 | 1,35 |

### Trazione e compressione parallele alle fibre

In trazione:

$$
N_{t,Rd}=k_h f_{t,0,d}A
$$

Per il massiccio, se la dimensione massima h è minore di 150 mm:

$$
k_h=\min\left[\left(\frac{150}{h}\right)^{0{,}2};1{,}3\right]
$$

Per il lamellare, se h è minore di 600 mm:

$$
k_h=\min\left[\left(\frac{600}{h}\right)^{0{,}1};1{,}1\right]
$$

Altrimenti kh = 1; per una sezione generica kh = 1. In compressione senza instabilità:

$$
N_{c,Rd}=f_{c,0,d}A
$$

## Instabilità

Le verifiche di instabilità considerano la **lunghezza libera** nei due piani. Per l'acciaio il default può seguire l'Appendice BB dell'EC3; per il legno il default è l₀ = L nei due piani, cioè un ritegno a ogni nodo. Una lunghezza assegnata dall'utente sostituisce solo il piano indicato.

### Acciaio: instabilità flessionale

Per ciascun piano:

$$
N_{cr}=\frac{\pi^2 EJ}{l_0^2},\qquad
\bar{\lambda}=\sqrt{\frac{A f_{yk}}{N_{cr}}}
$$

$$
\Phi=\frac{1}{2}\left[1+\alpha(\bar{\lambda}-0{,}2)+\bar{\lambda}^2\right]
$$

$$
\chi=\min\left\{1;\frac{1}{\Phi+\sqrt{\Phi^2-\bar{\lambda}^2}}\right\},\qquad
N_{b,Rd}=\frac{\chi A f_{yk}}{\gamma_{M1}}
$$

Si assume χ = 1 se λ̄ ≤ 0,2 oppure N_Ed/N_cr ≤ 0,04. La snellezza geometrica oltre 200 genera un avviso in compressione, senza cambiare da sola l'esito resistente.

| Curva | a0 | a | b | c | d |
|---|---:|---:|---:|---:|---:|
| Fattore di imperfezione α | 0,13 | 0,21 | 0,34 | 0,49 | 0,76 |

La curva dipende da forma, asse, spessore, tipo di produzione e grado d'acciaio; può essere imposta per ciascun piano. L'angolare singolo è verificato anche sull'asse principale minimo.

### Lunghezze libere e Appendice BB

Con le riduzioni BB attive e senza override:

| Materiale, ruolo e forma | l₀ nel piano | l₀ fuori piano | Riferimento |
|---|---:|---:|---|
| Acciaio, corrente I/H | 0,9 L | L | BB.1.1(2) |
| Acciaio, corrente in tubo | 0,9 L | 0,9 L | BB.1.3(1) |
| Acciaio, altro corrente | L | L | BB.1.1(1) |
| Acciaio, parete non angolare né tubo | 0,9 L | L | BB.1.1(4) |
| Acciaio, parete in angolare o doppio angolare | L | L | BB.1.2 |
| Acciaio, parete in tubo non saldato a perimetro completo | L | L | BB.1.3(2) |
| Acciaio, parete in tubo saldato a perimetro completo | 0,75 L | 0,75 L | BB.1.3(3) |
| Acciaio, ruolo non assegnato o BB disattivata | L | L | default |
| Legno | L | L | ritegno a ogni nodo |

Le riduzioni presuppongono che i correnti vincolino le estremità delle aste di parete e che i collegamenti abbiano almeno due bulloni o una saldatura. Fuori piano il valore L presuppone un ritegno laterale a ogni nodo. Se i ritegni reali sono più distanti, assegna la loro distanza in **l₀ fuori piano**.

Solo per angolari singoli di parete, con BB attiva e nessun override, la snellezza efficace è

$$
\bar{\lambda}_{eff}=0{,}35+0{,}7\bar{\lambda}
$$

sull'asse minimo e

$$
\bar{\lambda}_{eff}=0{,}50+0{,}7\bar{\lambda}
$$

nei due piani. Un override, anche di un solo piano, disattiva questa trasformazione per l'intera asta. Le regole automatiche non verificano i collegamenti né le eccentricità reali.

### Legno: instabilità di colonna

Per ciascun piano, con raggio d'inerzia i:

$$
\lambda=\frac{l_0}{i},\qquad
\lambda_{rel}=\frac{\lambda}{\pi}\sqrt{\frac{f_{c,0,k}}{E_{0,05}}}
$$

$$
k=\frac{1}{2}\left[1+\beta_c(\lambda_{rel}-0{,}3)+\lambda_{rel}^2\right]
$$

$$
k_c=\min\left\{1;\frac{1}{k+\sqrt{k^2-\lambda_{rel}^2}}\right\},\qquad
N_{b,Rd}=k_c f_{c,0,d}A
$$

Si usa kc = 1 se λrel ≤ 0,3. βc vale **0,2 per il massiccio** e **0,1 per il lamellare**. Il default l₀ = L nei due piani va cambiato quando i ritegni fuori piano non sono presenti a ogni nodo.

## Limiti del modello resistente

Non sono compresi: flessione e taglio delle aste, effetti del secondo ordine globale, instabilità torsionale o flesso-torsionale, interazione N-M, collegamenti ed eccentricità, area efficace di classe 4, verifica delle frecce, combinazioni sismiche, vincoli elastici e cedimenti imposti. Il legno non include deformabilità differita, compressione ortogonale alle fibre, instabilità laterale o verifica al fuoco.

## Bibliografia

- D.M. 17/01/2018, *Norme tecniche per le costruzioni* (NTC 2018), §2.5.3, §4.2, §4.4, §11.3 e §11.7.
- Circolare 21/01/2019 n. 7 C.S.LL.PP., *Istruzioni per l'applicazione delle NTC 2018*.
- EN 1993-1-1:2005 + AC:2009, *Eurocode 3 — Design of steel structures — General rules and rules for buildings*.
- EN 1995-1-1:2004 + A2:2014, *Eurocode 5 — Design of timber structures — General rules and rules for buildings*.
- EN 1991-1-1:2002 + AC:2009, *Eurocode 1 — Actions on structures*, §3.3.2.
- EN 338:2016, *Structural timber — Strength classes*.
- EN 14080:2013, *Timber structures — Glued laminated timber and glued solid timber — Requirements*.
- Przemieniecki J.S., *Theory of Matrix Structural Analysis*, McGraw-Hill, 1968.
- Bathe K.J., *Finite Element Procedures*, Prentice Hall, 1996.
- Ballio G., Mazzolani F.M., *Strutture in acciaio*, Hoepli, Milano.
- Piazza M., Tomasi R., Modena R., *Strutture in legno*, Hoepli, Milano, 2005.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/teoria.md).*
