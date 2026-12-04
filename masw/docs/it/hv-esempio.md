---
description: "Esempio di calcolo dell'analisi congiunta MASW + H/V (HVSR) in MASW NX, passo per passo con le schermate: curva, impostazioni, risultati, verifica e relazione."
---

# Esempio di calcolo H/V

Questa pagina rifà passo per passo l'**analisi congiunta MASW + H/V** sul progetto di esempio dell'app, con le
schermate e i numeri che leggi a video. Apri l'esempio (**File → Apri l'esempio**) e segui: la curva H/V e la corsa sono
già nel progetto, quindi puoi leggere tutto senza spendere crediti.

!!! note "Una curva sintetica, dichiarata"
    La curva H/V dell'esempio **non è una misura di campagna**: è l'H/V da campo diffuso calcolato su un profilo noto
    (la soluzione dell'inversione MASW dell'esempio), con un'ondulazione del ±5 % e una banda d'incertezza del 15 %.
    Serve a mostrare il procedimento e, siccome il profilo di partenza è noto, a vedere quanto bene l'analisi lo
    ritrova. Con una misura vera i numeri cambiano; il modo di leggerli no.

## 1. I dati: dispersione e curva H/V

La **dispersione** è quella dell'esempio: 24 tracce a passo 1 m, sorgente a 6 m, 30 punti di picking su tre modi con
una barra d'incertezza di ±50 m/s. Lo **stendimento** è lungo 23 m: con l'esclusione predefinita delle lunghezze d'onda
oltre due volte lo stendimento restano **28 punti** su 30.

Il **modello** è la tabella degli strati della scheda Inversione: sei strati, i primi due da 1 m bloccati, poi
spessori di 5 m (4–6), 6 m (5–7) e 7 m (6–8) e il semispazio. Le V~s~ si cercano entro i limiti della tabella, per
esempio 266–1067 m/s per il semispazio. L'analisi congiunta usa **gli stessi limiti**: non ne ha di propri.

La **curva H/V** è nel progetto con le sue caratteristiche lette dal file:

![Scheda MASW + H/V dell'esempio: la curva H/V nel progetto con file, formato, 160 campioni, banda 0,50–30 Hz, 40 punti usati, f₀ 4,35 Hz, e le scelte d'uso nel calcolo](img/35-congiunta-scheda.png)

| Dato | Valore |
|---|---|
| File | `DefaultExample-hv.csv`, formato CSV di HVSR NX, riconosciuto da solo |
| Campioni | 160, da 0,50 a 30,00 Hz |
| Banda | ± σ in ogni campione (15 %, più larga sotto 1 Hz e sopra 20 Hz) |
| Uso nel calcolo | H/V del rumore ambientale, tutta la banda, **40 punti** in scala logaritmica |
| f~0~ | **4,35 Hz**, il picco più prominente |

Se importi tu la curva (**Sostituisci…**), l'anteprima mostra la curva con la banda, i 40 punti di calcolo e la f~0~
prima che entri nel progetto:

![Import della curva H/V: a sinistra la lettura del file con colonne e separatore, a destra l'anteprima bilogaritmica con banda, punti di calcolo e f₀; sotto i dati della curva già nel progetto](img/29-congiunta-import.png)

## 2. Prima di spendere crediti: il confronto

Il pannello **Curva H/V e modello** mette sullo stesso grafico la misura e due grandezze teoriche del modello a video:
l'**ellitticità di Rayleigh** del modo fondamentale e l'**H/V da campo diffuso**.

![Curva H/V osservata e modello: misura con la sua banda, ellitticità di Rayleigh del modello iniziale e invertito, H/V da campo diffuso del modello](img/30-congiunta-confronto.png)

Due cose si leggono subito:

- **Ellitticità e H/V non sono la stessa curva.** L'ellitticità del modello ha il picco a 5,28 Hz e tende a una
  singolarità; l'H/V da campo diffuso, che contiene anche onde di volume e di Love, ha un picco più basso e largo e
  segue la misura. Per una misura di rumore ambientale il confronto giusto è con il campo diffuso: per questo la
  scelta **La curva è** conta.
- **Il profilo e la misura raccontano la stessa risonanza.** Nell'esempio la soluzione scelta è già quella congiunta;
  su un progetto tuo, uno scarto grande qui (un picco a frequenza molto diversa) dice di controllare la profondità
  del modello o la natura del picco **prima** di lanciare la corsa.

## 3. Le impostazioni

L'esempio usa i valori predefiniti:

![Pannello Impostazioni: pesi 0,5 e 0,5 con i misfit resi confrontabili, banda della curva come incertezza, smorzamento 2 %, incertezza MASW 5 %, esclusione oltre due volte lo stendimento, ricerca con 100 modelli iniziali, 100 iterazioni da 30, seme 1, 300 valutazioni di rifinitura](img/36-hv-impostazioni.png)

| Gruppo | Valori dell'esempio | Che cosa fanno |
|---|---|---|
| Pesi | 0,5 / 0,5, misfit resi confrontabili | le due misure contano uguale, ciascuna divisa per il minimo della propria ricerca |
| Curva H/V | banda della curva, smorzamento 2 % | l'incertezza di ogni punto H/V è la banda del file; lo smorzamento abbassa e allarga i picchi teorici |
| Dispersione | incertezza 5 % dove manca la barra, λ ≤ 2 × stendimento | qui la barra c'è; l'esclusione toglie 2 punti |
| Ricerca | 100 iniziali, 100 iterazioni × 30, 10 celle, seme 1, rifinitura 300 | **3 400 modelli per ricerca**, tre ricerche |

## 4. La corsa

**Avvia l'analisi congiunta** esegue le tre ricerche e la verifica. La card **Corsa dell'analisi** dice in che fase
si è, con l'iterazione, il misfit migliore e il tempo trascorso:

![Corsa dell'analisi: sola dispersione conclusa, ricerca sulla sola curva H/V in corso, barra con percentuale, iterazione, misfit e tempo trascorso](img/33-congiunta-corsa.png)

Con le impostazioni predefinite servono in genere pochi minuti. **Interrompi** ferma la corsa senza addebito; un
errore non si paga. Con lo **stesso seme** e gli stessi dati la corsa si ripete identica: rifacendola sull'esempio
ritrovi gli stessi numeri di questa pagina.

## 5. I risultati

![Risultati: a sinistra la curva H/V osservata con la sua banda e le curve dei migliori modelli delle tre ricerche, a destra i tre profili di Vs](img/31-congiunta-risultati.png)

La **f~0~** del modello congiunto è **4,40 Hz** contro i 4,35 Hz misurati (scarto 1,1 %); il migliore della sola
dispersione la mette a 4,18 Hz. Sul grafico le tre curve calcolate stanno dentro la banda quasi ovunque; la sola
dispersione (tratteggio blu) ha un picco un po' più alto e spostato.

I profili, confrontati con quello da cui la curva è stata generata:

| Profilo | V~s~ 1–5 [m/s] | V~s~ semispazio [m/s] | Spessori 3–5 [m] | Semispazio a [m] | V~s,eq~ [m/s] |
|---|---|---|---|---|---|
| Riferimento (genera la curva) | 60 · 97 · 187 · 328 · 325 | **717** | 4,20 · 5,85 · 6,36 | 18,4 | 290,99 |
| Sola dispersione | 58 · 104 · 190 · 347 · 315 | 778 | 4,77 · 5,14 · 6,82 | 18,7 | 291,94 |
| Sola curva H/V | 63 · 98 · 190 · 339 · 346 | 762 | 4,18 · 5,58 · 7,78 | 19,5 | 297,69 |
| **Congiunta** | 60 · 99 · 184 · 314 · 341 | **713** | 4,00 · 5,41 · 7,51 | 18,9 | **290,30** |

La parte superficiale la ritrovano tutte. La differenza sta **in fondo**: la sola dispersione dà al semispazio
778 m/s (+8,5 % sul riferimento), perché le sue lunghezze d'onda lo toccano appena; la congiunta lo ritrova a 713 m/s
(−0,6 %). È esattamente quello che la curva H/V aggiunge. Su questo sito la V~s,eq~ cambia poco (il substrato con
V~s~ ≥ 800 m/s non c'è entro 30 m, quindi H = 30 m e il semispazio pesa per gli ultimi 11 m), ma con un contrasto
più marcato o un substrato più vicino lo scarto sul semispazio entra direttamente in H e nella categoria.

## 6. La verifica, scheda per scheda

La verifica non dà un voto: ogni indicatore risponde a una domanda e ha la sua soglia.

### Sintesi

![Verifica dell'analisi, scheda Sintesi: gli undici indicatori con valore ed esito, dieci nella norma e uno da valutare](img/34-congiunta-sintesi.png)

| Indicatore | Esempio | Soglia | Che cosa dice |
|---|---|---|---|
| Curva osservata dentro la banda prevista dalla sola MASW | 57,5 % | ≥ 50 % | la dispersione da sola già «vede» buona parte della curva |
| Scarto fra f~0~ calcolata e osservata | 1,1 % | ≤ 10 % | il modello congiunto ha la risonanza giusta |
| Misfit MASW della congiunta / minimo della sola MASW | 1,02 | ≤ 1,5 | per stare sulla curva H/V la congiunta non ha sacrificato la dispersione |
| Misfit H/V della congiunta / minimo della sola H/V | 0,98 | ≤ 1,5 | né il contrario: le due misure non tirano in direzioni opposte |
| Rango del problema linearizzato | 9 / 9 | pieno | ogni parametro ha un'informazione propria |
| Numero di condizionamento | 76 | ≤ 1 000 | nessuna combinazione di parametri è quasi indeterminata |
| Coppie con \|r\| ≥ 0,9 | 1 | 0 | **da valutare**: V~s~ 4 e spessore 3 si compensano (vedi sotto) |
| Massimo spostamento di f~0~ con le ipotesi perturbate | 10,7 % | ≤ 15 % | f~0~ regge alle ipotesi fisse |
| Modelli con misfit non calcolabile | 0 / 10 164 | 0 | il calcolo diretto non ha avuto problemi |
| Variazione dell'H/V con integrazione raffinata | 1,7 % | ≤ 3 % | l'integrale del campo diffuso è convergente |
| Variazione di V~s,eq~ cambiando i pesi | 0,0 % | ≤ 5 % | la scelta dei pesi non decide il risultato |

### Previsione dalla MASW

![Previsione della curva H/V dalla sola dispersione: banda 5°–95° e mediana di 50 modelli accettati della ricerca MASW, con la curva osservata e, sotto, la tabella punto per punto](img/37-hv-previsione.png)

I 50 migliori modelli della **sola dispersione**, che la curva H/V non l'hanno vista, la prevedono con uno scarto
sotto il 5 % fino a 3 Hz; lì molti punti risultano «fuori banda» solo perché la banda dei modelli è strettissima
(residui di qualche centesimo sul logaritmo). Attorno al picco, invece, la mediana resta **più bassa** della misura e
i punti escono davvero. Non vuol dire che i dati siano incompatibili: la dispersione non vincola abbastanza il
contrasto profondo che decide l'ampiezza del picco. È l'informazione che la congiunta prende dalla curva H/V.

### Tre ricerche

![Tre ricerche: tabella con funzione obiettivo, misfit MASW e H/V, modelli generati, validi, accettati e non calcolabili, e il grafico della convergenza](img/38-hv-ricerche.png)

| Ricerca | Funzione obiettivo | Misfit MASW | Misfit H/V | Accettati |
|---|---|---|---|---|
| Sola dispersione | 0,1415 | **0,1415** | 0,3995 | 1 022 |
| Sola curva H/V | 0,1856 | 0,2347 | **0,1856** | 305 |
| Congiunta | 1,0029 | 0,1450 | 0,1820 | 2 101 |

La riga da leggere è l'ultima: la congiunta ha **entrambi** i misfit vicini ai minimi delle ricerche separate (0,1450
contro 0,1415, 0,1820 contro 0,1856), e la sua funzione obiettivo vale circa 1, cioè 0,5 + 0,5 con i misfit
normalizzati. Un valore molto sopra 1 vorrebbe dire che le due misure chiedono profili diversi. Il grafico mostra
che le tre ricerche si stabilizzano prima della centesima iterazione; l'ultimo punto è la rifinitura locale.

### Parametri

![Parametri: per ogni Vs e spessore il valore congiunto, la sensibilità ai dati MASW e H/V, l'incertezza locale e media, σ, CV e percentili nei modelli della sola MASW](img/39-hv-parametri.png)

La colonna da guardare è la **sensibilità**: di quanto cambiano i dati, in unità della loro incertezza, se il
parametro cambia. Per la V~s~ del semispazio la dispersione ha **0,22**, la curva H/V **2,68**: è la curva H/V a fissarla.
Coerentemente, nei modelli della sola MASW quella V~s~ varia da 487 a 796 m/s (CV 0,15). Gli spessori 4 e 5 hanno
un'incertezza locale grande (176 % e 138 %): presi uno per uno sono poco vincolati, ma la loro somma sì (vedi le
correlazioni).

### Correlazioni e rango

![Correlazioni e rango: valori singolari, rango 9 su 9, condizionamento 76, coppie di parametri correlate e matrice delle correlazioni](img/32-congiunta-correlazioni.png)

I nove valori singolari vanno da 34,9 a 0,46: rango pieno e condizionamento 76. Le coppie più correlate sono **V~s~ 4
e spessore 3** (r = 0,93) e **spessore 4 e spessore 5** (r = −0,86): nel primo caso uno strato più veloce compensa
l'interfaccia sopra più profonda, nel secondo si sposta l'interfaccia fra i due strati lasciando invariata la
profondità del semispazio. Sono compensazioni tipiche: se sai qualcosa di quelle profondità (un sondaggio), bloccale
nella tabella degli strati.

### Robustezza

![Robustezza: sei ipotesi fisse perturbate con f₀ e scarti, la sensibilità ai pesi e la stabilità del calcolo diretto](img/40-hv-robustezza.png)

- **ν ± 0,05** e **densità superficiale ± 10 %** non spostano f~0~ (resta a 4,40 Hz): sono ipotesi che qui non
  contano.
- **Profondità delle interfacce ± 10 %** sposta f~0~ di −9,7 % e +10,7 %: com'è giusto, perché la risonanza dipende
  dalla profondità del contrasto (f~0~ ≈ V~s~/4H). È anche la ragione per cui la curva H/V vincola le profondità.
- **Pesi 0,25/0,75 e 0,75/0,25**: l'insieme dei modelli esplorati sceglie lo stesso profilo (V~s,eq~ 290,3 m/s,
  scarto massimo di una V~s~ 0,3 %).
- **Stabilità del calcolo diretto**: ricalcolando con tolleranza 10⁻⁶ e un intervallo d'integrazione più ampio, la
  curva cambia al massimo dell'1,7 %.

## 7. Dopo l'analisi: categoria e relazione

Le soluzioni congiunte sono ora quelle della scheda **Inversione** (soluzione 1 di 200, misfit 1,0029 della funzione
congiunta) e la **Categoria del suolo** le usa come sempre: **V~s,eq~ = 290,30 m/s**, **H = 30 m**, categoria **C**.

La **relazione** ha la sezione **Analisi congiunta MASW + H/V**: metodo, dati e impostazioni, l'esito delle tre
ricerche, le figure, gli indicatori della verifica, i parametri e le ipotesi perturbate.

![Anteprima della relazione: sezione Analisi congiunta MASW + H/V con il metodo e la tabella dei dati e delle impostazioni](img/41-hv-relazione.png)

!!! tip "Prova a cambiare una scelta"
    Rifai la corsa con un peso H/V di 0,8, con lo smorzamento al 5 % o togliendo la banda della curva, e confronta la
    scheda **Tre ricerche** e la **Sintesi**: è il modo più rapido di capire quanto il risultato dipende da quella
    scelta. Ogni corsa consuma crediti.

Il significato delle grandezze e delle soglie è in [Basi teoriche dell'analisi H/V](hv-teoria.md); l'uso della
scheda in [Analisi congiunta MASW + H/V](congiunta.md).

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai?subject=Help%20MASW%20NX) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/masw/docs/it/hv-esempio.md).*
