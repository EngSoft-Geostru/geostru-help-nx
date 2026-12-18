# Flusso di lavoro

Truss NX ha dieci passi, elencati a sinistra. Ogni passo salva i dati nella sessione e riporta lo stato **Compilato**, **Da compilare**, **Pronto**, **Calcolato** o **Da correggere**. Al centro si aggiorna il disegno; a destra il pannello **Verifiche** riassume gli esiti.

Le unità del modello sono **m, kN, kN/m² e kN/m³**. L'asse x punta a destra, y verso l'alto. N è positivo a trazione. I vertici delle sezioni generiche si inseriscono in cm, come indicato nel campo.

## 1. Progetto

![Il passo Progetto](img/01-progetto.jpg)

### Dati generali e studio

Inserisci **Nome dell'opera**, **Descrizione**, **Committente**, **Cantiere**, **Progettista** e **Data**. La sezione **Studio tecnico** contiene intestazione, indirizzo, contatti e partita IVA per la relazione.

### Normativa e classe di servizio

La normativa è **NTC 2018 — acciaio secondo EN 1993-1-1 (EC3), legno secondo EN 1995-1-1 (EC5)**. Scegli la **Classe di servizio del legno (default del progetto)**:

- classe 1: ambienti chiusi riscaldati;
- classe 2: ambienti coperti non riscaldati;
- classe 3: esposizione alle intemperie.

La classe, insieme alla durata delle azioni, determina kmod. Nel passo Materiali e sezioni puoi assegnare una classe diversa a una singola asta.

### Posizione del sito

Cerca un luogo con **Cerca**, fai clic sulla carta o trascina il segnaposto. **Latitudine** e **Longitudine** si aggiornano; **Altitudine [m]** si può scrivere a mano. La posizione documenta il progetto: non genera automaticamente carichi di neve o vento.

### Rapporto di importazione

Se il progetto viene da un `.tsl`, in fondo trovi il **Rapporto di importazione**. Vedi [Importazione](importazione.md).

## 2. Geometria

![Il passo Geometria con il generatore delle tipologie](img/02-geometria.jpg)

### Genera da tipologia

Scegli una delle otto **Tipologie**, compila i **Parametri geometrici** e seleziona i **Materiali e sezioni iniziali** per correnti e aste di parete. L'**Anteprima** si aggiorna sul server e mostra nodi, aste e reazioni.

**Sostituisci la geometria** applica il risultato. Se esiste già una geometria, la conferma elenca nodi, aste, vincoli e carichi nodali che si perdono. Condizioni, combinazioni, materiali, archivi e opzioni restano. Parametri impossibili, nodi coincidenti o una tipologia labile bloccano l'applicazione senza modificare il progetto.

![Anteprima del generatore con i conteggi di nodi, aste e reazioni](img/13-generatore-warren.jpg)

### Nodi e aste

Con **Aggiungi nodo** definisci **Id**, X e Y in metri. Con **Aggiungi asta** definisci **Id**, **Nodo 1**, **Nodo 2** e **Ruolo**. Il ruolo serve alle lunghezze libere automatiche.

Il server segnala identificativi duplicati, nodi coincidenti o isolati, aste doppie, estremi uguali, lunghezza nulla e riferimenti a nodi inesistenti. Eliminare un nodo non elimina le aste collegate: vanno corrette.

Il riepilogo mostra n, m, r e 2n − (m + r). Il conteggio è un indicatore, non una prova di stabilità. Nel disegno **Schema** vedi numeri di nodi e aste, ruoli, vincoli e luce; clic su un elemento per aprirne la riga e la scheda dell'ispettore (vedi [Modificare dal disegno](#modificare-dal-disegno)).

## 3. Materiali e sezioni

![Il passo Materiali e sezioni](img/03-materiali.jpg)

### Materiali del progetto

**Aggiungi dal catalogo** copia nell'archivio acciai NTC 2018, legni EN 338 ed EN 14080 oppure profilati. Un materiale del progetto punta a una voce d'archivio: E e γ ne derivano. Gli **Override facoltativi** cambiano solo E e γ; le resistenze restano quelle dell'archivio.

### Sezioni del progetto

Sono disponibili profili I/H, angolari, doppi angolari, tubi circolari, rettangolari e quadri, sezioni rettangolari e circolari piene e sezioni generiche a poligoni. Il server calcola contorno, baricentro, area, inerzie, raggi d'inerzia, classe e curve pertinenti.

Per una generica aggiungi **Campi pieni** e **Campi vuoti (fori)** non sovrapposti. I vertici si scrivono uno per riga come `x ; y`, in cm. L'asse verticale della sezione è nel piano della travatura.

![Il catalogo NX dei profili, filtrato per nome](img/16-catalogo-profili.jpg)

### Assegnazione alle aste

**Assegnazione per gruppi** applica materiale e sezione a tutte le aste o a un ruolo. La tabella consente poi il controllo asta per asta:

- **Classe di servizio**, se diversa dal default;
- **l₀ nel piano** e **l₀ fuori piano**, in metri;
- **Riduzione area per fori** per la trazione dell'acciaio.

Una l₀ vuota attiva la regola automatica. Per il legno il default è L nei due piani; fuori piano corrisponde a un ritegno a ogni nodo, salvo una lunghezza diversa assegnata da te.

### Opzioni delle verifiche

- **Legno da produzione controllata** seleziona la colonna B di γM;
- **Riduzioni dell'Appendice BB · EC3** attiva le lunghezze libere EC3;
- **Profili cavi saldati a perimetro completo** abilita l₀ = 0,75 L per le aste di parete pertinenti.

Le riduzioni BB richiedono che i correnti vincolino le estremità delle aste di parete e che i collegamenti abbiano almeno due bulloni o una saldatura. Il progettista deve accertarlo.

## 4. Vincoli

![Il passo Vincoli](img/04-vincoli.jpg)

**Aggiungi vincolo** e scegli il nodo e le **Direzioni bloccate**:

- **Cerniera (Ux + Uy)** blocca entrambe le traslazioni;
- **Carrello (solo Uy)** blocca la verticale;
- **Carrello orizzontale (solo Ux)** blocca l'orizzontale.

Il server segnala vincoli su nodi inesistenti, righe doppie e righe che non bloccano alcuna direzione. Il **Riepilogo dei vincoli** mostra r e il conteggio 2n − (m + r), ma solo il motore accerta la labilità durante il calcolo. Nel disegno **Schema** cerniere e carrelli compaiono sui nodi.

## 5. Carichi

![Il passo Carichi con le condizioni](img/05-carichi.jpg)

### Peso proprio delle aste

**Includi il peso proprio delle aste** attiva l'azione permanente strutturale G1 con Id 1. Il server calcola A·L·γ per ogni asta e ne assegna metà a ciascun nodo estremo. Non è una condizione modificabile come le altre.

### Condizioni di carico

**Aggiungi condizione** e assegna **Nome**, **Categoria dell'azione** ed eventualmente **Durata del carico**. Le categorie sono G1, G2, manutenzione delle coperture, neve fino o oltre 1000 m, vento e variabile generica. La durata predefinita deriva dalla categoria e serve a kmod del legno.

Con **Aggiungi carico** inserisci nodo, Fx e Fy in kN. Un carico di gravità ha **Fy negativo**. I carichi del motore sono nodali: le pressioni di copertura le converte il riquadro **Carichi di copertura** qui sotto, e dal disegno puoi caricare più nodi insieme (vedi [Modificare dal disegno](#modificare-dal-disegno)).

Il server controlla Id riservati o duplicati, nomi doppi, nodi inesistenti e carichi nulli. Nello **Schema** le forze sono raggruppate per nodo e condizione.

### Carichi di copertura

![I carichi di copertura generati da kN/m²](img/20-copertura.jpg)

Invece di scrivere i carichi nodo per nodo puoi darli per unità di superficie e lasciare la ripartizione al programma.

- **Interasse delle capriate** in m e **aste caricate**: per difetto quelle con ruolo *Corrente superiore*, oppure un elenco di Id.
- **G2 manto** in kN/m² misurati sulla superficie inclinata (manto, listelli, isolante…).
- **Neve** secondo le NTC 2018 §3.4: zona, quota del sito, C_E e C_t; μ₁ si calcola dalla pendenza di ogni falda e q_s si applica sulla proiezione orizzontale. In alternativa scrivi direttamente q_s (obbligatorio sopra i 1500 m). Su una copertura a due falde il programma crea i tre casi alternativi i, ii e iii, con metà neve su una falda.
- **Vento** come pressione normale alla falda sopravento e sottovento, in kN/m² (positiva verso la copertura, negativa in depressione), nelle due direzioni.

**Genera carichi** crea le condizioni marcate *generata*: ogni arcareccio porta metà del carico a ciascuno dei due nodi dell'asta. Il riepilogo mostra q_sk, μ₁ e q_s per falda e le risultanti di ogni condizione. Le combinazioni generate si aggiornano da sole: neve e vento entrano subito nel calcolo, e le condizioni dello stesso tipo (i tre casi di neve, le due direzioni del vento) non si sommano fra loro. Una nuova generazione riscrive le condizioni generate, comprese le modifiche fatte a mano; le condizioni create da te restano, quindi togli quelle che i carichi di copertura sostituiscono, o li conteresti due volte. I parametri si salvano nel progetto e la relazione li riporta.

## 6. Combinazioni

![Il passo Combinazioni con i coefficienti](img/06-combinazioni.jpg)

Nella sezione **Coefficienti delle combinazioni** controlla γ per azioni sfavorevoli e favorevoli e ψ0, ψ1, ψ2 per categoria. **Ripristina i valori NTC 2018** recupera i default. I valori sono salvati nel progetto e riportati in relazione.

**Genera le combinazioni** produce SLU, SLE rara, frequente e quasi permanente. Ogni variabile è principale a turno; le condizioni della stessa categoria sono alternative; manutenzione non si combina con neve e vento. Le combinazioni generate e non modificate sono sostituite; quelle manuali o modificate restano in coda e i duplicati si eliminano.

Nella **Matrice delle combinazioni** una cella vuota vale 0. Puoi cambiare nome, tipo e coefficienti oppure usare **Aggiungi combinazione manuale**. Una combinazione che cita una condizione eliminata o inesistente blocca il calcolo. Senza combinazioni SLU non ci sono verifiche delle aste.

![La matrice delle combinazioni generate secondo le NTC 2018](img/14-combinazioni-matrice.jpg)

## 7. Calcolo

![Il passo Calcolo dopo un calcolo riuscito](img/07-calcolo.jpg)

La scheda in alto riassume il modello (nodi, aste, nodi vincolati con i gradi di vincolo, condizioni, combinazioni SLU e SLE) e il grado
di staticità per conteggio, aste + gradi di vincolo − 2 × nodi: è un'indicazione, la stabilità vera la controlla il motore.

**Controllo dei dati** elenca gli errori che bloccano il calcolo, ciascuno con il collegamento al passo dove si corregge; finché ce ne
sono, **Calcola** è disattivato. Premi **Calcola** (gratuito): il server valida, controlla la labilità, risolve il modello a bielle per ogni
condizione e combinazione, calcola reazioni, equilibrio e inviluppo e ricava le verifiche delle aste sulle combinazioni SLU.

Se la travatura è labile il messaggio dice **quale nodo** si sposta liberamente e **in quale direzione**, con i collegamenti a Geometria e
Vincoli: si corregge aggiungendo un'asta o un vincolo. Il messaggio resta uguale anche ricaricando la pagina.

Dopo un calcolo riuscito **Risultato dell'ultimo calcolo** mostra la versione del motore, le equazioni, i casi calcolati, il residuo
d'equilibrio massimo e gli avvisi del motore. Lo stato distingue **Nessun calcolo eseguito**, **Calcolo aggiornato** e **Risultati non
aggiornati**: dopo una modifica agli ingressi si ricalcola.

## 8. Risultati

![Il passo Risultati con il disegno degli sforzi](img/08-risultati.jpg)

Scegli il caso con il menu **Caso di carico** (gruppi: inviluppo, SLU, SLE rara, frequente, quasi permanente, condizioni) o con le frecce.
Cambiare caso porta il disegno centrale sugli sforzi di quel caso; se stai guardando la deformata, il disegno resta sulla deformata.

- **Sforzi normali nelle aste**: N in kN, positivo a trazione (blu) e negativo a compressione (rosso), come nel disegno.
- **Spostamenti dei nodi** in mm.
- **Reazioni** in kN con la somma delle reazioni, la somma dei carichi applicati e l'esito del controllo d'equilibrio.
- **Inviluppo**: per ogni asta N max e N min con la combinazione che li dà.

Senza un risultato aggiornato il passo lo dice e offre **Calcola**; un risultato non più aggiornato si vede in grigio.

## 9. Verifiche

![Il passo Verifiche con il disegno dello sfruttamento](img/09-verifiche.jpg)

**Esito delle verifiche** conta le aste verificate, non verificate e non verificabili (con il motivo: classe 4, sezione non ammessa per
il legno, materiale mancante). **Nel disegno** porta il disegno centrale sulla vista dello sfruttamento.

Per ogni asta: ruolo, materiale e sezione, esito, sfruttamento η con la barra (verde fino a 0,70, giallo fino a 1,00, rosso oltre),
verifica e combinazione governanti, lunghezze libere nel piano e fuori piano con l'origine della regola (per esempio «BB.1.1(2)»,
«utente», «L»), classe e curve d'instabilità per l'acciaio, avvisi. Si ordina per asta o per sfruttamento; **Apri tutte** mostra per ogni
combinazione domanda, resistenza, η e i valori intermedi (λ, λ̄, χ o k_c, curva, N_cr, f_d, k_mod, γ_M, k_h).

Un avviso di snellezza oltre 200 non cambia da solo l'esito resistente. Il pannello **Verifiche** a destra riassume trazione, compressione e
instabilità con lo sfruttamento massimo e l'asta che lo dà, e segnala le **Aste non verificabili**.

![Il dettaglio della verifica di un’asta con i valori intermedi e un avviso](img/15-verifica-dettaglio.jpg)

## 10. Relazione ed export

![Il passo Relazione ed export](img/10-relazione.jpg)

**Anteprima** è gratuita e riporta il contenuto del Word senza il blocco «Codice di calcolo». Con un calcolo aggiornato, **Relazione Word** produce il documento completo a 10 crediti.

La **Tavola DXF** offre **Schema**, **Sforzi (inviluppo)**, **Deformata** e **Verifiche**. Ogni vista costa 10 crediti e porta la firma GeoStru nel commento. Le viste di risultato richiedono un calcolo aggiornato. Se il file non viene prodotto non c'è addebito.

## Il disegno centrale e la scelta del caso

| Vista | Contenuto | Caso |
|---|---|---|
| **Schema** | nodi, aste, materiali, vincoli, carichi e luce | segue il modello corrente |
| **Sforzi** | N delle aste oppure inviluppo N max / N min | condizione, combinazione o inviluppo |
| **Deformata** | geometria deformata e spostamento massimo | condizione o combinazione |
| **Verifiche** | sfruttamento massimo: verde ≤ 0,7; giallo ≤ 1; rosso > 1; grigio non verificabile | inviluppo delle combinazioni SLU |

Dopo una modifica agli ingressi, le viste di risultato restano associate all'ultimo calcolo e lo stato diventa **Non aggiornata**: ricalcola prima di usarle.

## Modificare dal disegno

![L'ispettore aperto sul nodo di colmo](img/19-ispettore.jpg)

Il disegno centrale non è solo una vista. In ogni passo un **clic su un nodo o su un'asta** apre a destra una scheda con i suoi dati: le modifiche si salvano subito, come nelle tabelle.

- **Nodo**: coordinate X e Y, vincolo (libero, cerniera, carrello che blocca y, carrello che blocca x) e una riga per ogni condizione di carico con **Fx** e **Fy** in kN. Fy è positiva verso l'alto, quindi un carico verticale va con il segno meno. Se non ci sono condizioni, la scheda ne crea una.
- **Asta**: nodi di estremità, lunghezza, inclinazione, materiale, sezione e ruolo.
- **Risultati**: a calcolo aggiornato la scheda dell'asta mostra N massimo e minimo con la combinazione che li dà, l'esito della verifica, lo sfruttamento e la verifica che governa; **Dettaglio della verifica** apre il calcolo completo nel passo Verifiche. Per un nodo vincolato mostra le reazioni minime e massime, per ogni nodo lo spostamento massimo nelle combinazioni SLE.

**Più elementi insieme.** Maiuscolo+clic (o Ctrl+clic) aggiunge un nodo o un'asta alla scelta. Con più nodi, i carichi scritti valgono per tutti: è il modo rapido di caricare l'intero corrente superiore. Un campo con valori diversi resta vuoto con la scritta «diversi» e, se non lo tocchi, non cambia.

**Spostare un nodo.** Nella vista Schema trascina un nodo: le aste lo seguono e le coordinate si agganciano a un passo tondo legato alla luce (per esempio 5 cm su una capriata di 8 m). Tieni premuto Alt per spostarlo senza aggancio.

**Annulla e Ripeti.** Le frecce in testa alla scheda, o Ctrl+Z e Ctrl+Y fuori dai campi, annullano e ripetono le modifiche fatte dal disegno. Se nel frattempo la stessa parte del progetto è cambiata da una tabella o dall'assistente, l'annullamento si rifiuta per non cancellare quel lavoro.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/workflow.md).*
