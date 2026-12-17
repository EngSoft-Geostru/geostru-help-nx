# Guida rapida

Il comando **File → Nuovo progetto** apre una capriata già calcolabile: luce **8 m**, altezza al colmo **1,6 m**, quattro campi, acciaio **S275**, correnti **HE 100 A** e aste di parete in doppio angolare **2L 50×5 s10**. I carichi di manto e neve sono applicati ai nodi del corrente superiore.

## 1. Apri il progetto di Nuovo

Apri [Truss NX](https://nx.geostru.ai/truss/) e scegli **File → Nuovo progetto**. Se stai già lavorando su un progetto non salvato in un file, il programma chiede prima se vuoi salvarlo.

Il progetto contiene otto nodi, tredici aste, una cerniera a sinistra e un carrello a destra. Il peso proprio è attivo. Le condizioni **Manto di copertura** e **Neve** e le combinazioni NTC 2018 sono già presenti.

![Il menu File con Nuovo progetto, Apri, Salva e gli esempi](img/12-menu-file.jpg)

## 2. Controlla il modello

Scorri i passi a sinistra:

1. **Progetto**: nome dell'opera, dati del cartiglio e classe di servizio predefinita del legno. La normativa è NTC 2018 con EC3 ed EC5.
2. **Geometria**: coordinate dei nodi, estremi e ruolo di ogni asta. Il disegno centrale permette di selezionarli.
3. **Materiali e sezioni**: S275, HE 100 A e 2L 50×5 s10. Controlla le assegnazioni e lascia inizialmente automatiche le lunghezze libere.
4. **Vincoli**: al nodo 1 sono bloccati Ux e Uy; al nodo 5 solo Uy.
5. **Carichi**: il manto è G2, la neve ha la propria categoria. Fy è negativa perché l'asse y punta verso l'alto.
6. **Combinazioni**: controlla i coefficienti γ e ψ e la matrice generata.

Un passo con dati mancanti o errati è segnato come **Da correggere**. I messaggi indicano il campo e il motivo.

## 3. Calcola

Apri **Calcolo** e premi **Calcola**. L'operazione è gratuita.

Il server valida il progetto, risolve tutte le condizioni e le combinazioni e ricava le verifiche SLU. Se la struttura è labile o un dato non è valido, il calcolo si ferma con un messaggio esplicito. Correggi il passo indicato e riprova.

![Il passo Calcolo dopo un calcolo riuscito](img/07-calcolo.jpg)

## 4. Leggi risultati e verifiche

Nel disegno centrale usa le **Viste del disegno**:

- **Sforzi**: valori dello sforzo normale N in kN, positivo a trazione e negativo a compressione;
- **Deformata**: forma deformata con spostamenti amplificati;
- **Verifiche**: sfruttamento massimo delle aste sulle combinazioni SLU;
- **Schema**: geometria, vincoli e carichi.

Con **Caso** scegli una condizione, una combinazione oppure **Inviluppo (N max / N min)** per gli sforzi. Il pannello **Verifiche** a destra dice se tutte le aste sono soddisfatte, se almeno una non lo è e quali aste sono non verificabili.

Lo sfruttamento è η = |N|/resistenza: l'asta è verificata se η ≤ 1. Il passo **Verifiche** mostra la combinazione e la verifica che governano ogni asta.

![Il passo Verifiche con l’esito e lo sfruttamento delle aste](img/09-verifiche.jpg)

## 5. Anteprima e relazione

Apri **Relazione ed export**. **Anteprima** è gratuita e mostra nella colonna centrale lo stesso contenuto del Word, senza il blocco «Codice di calcolo».

Con un calcolo aggiornato, **Relazione Word** scarica il documento completo e consuma **10 crediti**. Le tavole **Schema**, **Sforzi (inviluppo)**, **Deformata** e **Verifiche** sono disponibili in DXF a **10 crediti per vista**. Un documento non prodotto non si paga.

![Il passo Relazione ed export con l’anteprima della relazione](img/10-relazione.jpg)

## 6. Salva

Usa **File → Salva con nome…** per scaricare un `.trussnx`, oppure salva su **GeoDropbox**. Il file contiene gli ingressi, non i risultati: dopo l'apertura si ricalcola gratuitamente. Non lasciare l'unica copia nella sessione, che scade dopo 30 minuti di inattività.

## 7. Genera una Warren

Per costruire una Warren da zero:

1. apri **Geometria → Genera da tipologia**;
2. scegli **Warren**;
3. imposta, per esempio, **Luce 10 m**, **Altezza al colmo 2 m**, **Sbalzo 1 m** e **Altezza all'appoggio 1 m**;
4. scegli materiale e sezione iniziali dei correnti e delle aste di parete;
5. controlla **Anteprima** e i conteggi: con questi parametri la tipologia ha **20 nodi, 37 aste e 3 reazioni**;
6. premi **Sostituisci la geometria** e conferma.

La sostituzione rimpiazza nodi, aste e vincoli e toglie i carichi nodali esistenti. Condizioni, combinazioni, materiali, archivi e opzioni restano. Dopo aver generato la Warren assegna di nuovo i carichi ai nodi, controlla le combinazioni e calcola.

!!! tip "Chiedi all'assistente"
    Il pulsante **Assistente** apre la chat. Puoi chiedere di generare una Warren, calcolare e spiegare quale asta governa. La generazione e il calcolo sono gratuiti; il messaggio all'assistente costa 3 crediti.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/quickstart.md).*

![Anteprima della Warren generata: 20 nodi, 37 aste, 3 reazioni](img/13-generatore-warren.jpg)
