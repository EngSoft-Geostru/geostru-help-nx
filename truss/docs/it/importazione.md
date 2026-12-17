# Importazione dei file .tsl

Truss NX apre i progetti `.tsl` del desktop Truss2D e li converte nel proprio modello. Il file originale non viene modificato. Il riconoscimento avviene dal **contenuto**, non dalla sola estensione, perché altri programmi usano lo stesso suffisso.

## Come importare

1. Salva il progetto corrente se vuoi conservarlo.
2. Scegli **File → Apri…** e seleziona il `.tsl`.
3. Leggi il messaggio con il numero di avvisi e di dati non importati.
4. Apri **Progetto** e scorri fino al **Rapporto di importazione**.
5. Controlla tutti i passi, completa le categorie e i ruoli, quindi calcola di nuovo.

Un file vuoto, troncato, troppo grande o non riconosciuto viene rifiutato e il progetto a video resta invariato. Il rapporto indica nome e data del file e resta associato al progetto anche dopo il salvataggio in `.trussnx`.

## Come leggere il rapporto

| Gruppo | Significato |
|---|---|
| **Informazioni** | conteggi, conversioni normali e scelte da completare |
| **Avvisi** | assunzioni o correzioni applicate durante la conversione |
| **Dati non importati** | elementi del file che non entrano nel progetto |

Non tutte le voci compaiono in ogni importazione: il rapporto mostra quelle pertinenti al file.

![Il rapporto di importazione di un file .tsl nel passo Progetto](img/17-importazione-rapporto.jpg)

## Il rapporto voce per voce

### Conteggi e risultati

- **Conteggi**: numero di nodi, aste, nodi vincolati, condizioni oltre al peso proprio e combinazioni lette.
- **Risultati ignorati**: spostamenti e verifiche salvati non entrano nel progetto. Si ricalcolano con il motore di Truss NX; non vengono trattati come risultati già validati.
- **Normativa aggiornata**: le verifiche sono rifatte secondo NTC 2018 con EC3 ed EC5, non con le regole NTC 2008 del file.

### Peso proprio e carichi

- **Peso proprio calcolato**: la condizione 1 diventa l'azione G1 ricavata dalle aste come A·L·γ, metà per nodo. I carichi nodali con cui il file rappresentava il peso proprio non sono riutilizzati.
- **Carichi riuniti**: più record sullo stesso nodo e nella stessa condizione diventano una sola riga; le componenti Fx e Fy sono sommate separatamente.
- **Carico scartato**: un carico con direzione diversa da x o y non entra; il rapporto indica nodo e condizione.

Le condizioni utente sono importate inizialmente come **Variabile generica**. Assegna a ciascuna la categoria corretta e, per il legno, controlla la durata.

### Vincoli e combinazioni

- **Vincolo scartato**: un vincolo con direzione diversa da x o y non entra; il rapporto indica nodo e direzione. I vincoli validi sullo stesso nodo sono riuniti in una riga Ux/Uy.
- **Combinazione vuota**: una combinazione senza coefficienti è conservata e segnalata. Va completata o eliminata.
- **Nessuna combinazione**: il file non contiene combinazioni; generale o aggiungile nel passo Combinazioni.

Le combinazioni importate sono inizialmente di tipo **SLU**. Controlla coefficienti e tipi prima di usare i risultati; spesso è opportuno assegnare le categorie e rigenerare le combinazioni NTC 2018.

### Materiali d'archivio

- **Moduli del legno convertiti**: i moduli elastici d'archivio sono divisi per 1000, da N/m² a kN/m².
- **Peso del legno corretto**: i pesi specifici che nel file sono dieci volte troppo grandi sono divisi per 10. Il rapporto indica quanti legni sono interessati.
- **Modulo G dell'acciaio corretto**: un G espresso in MPa nel campo in kN/m² è sostituito con E/2,6.
- **Materiale dall'archivio**: se E o γ del materiale nel modello differiscono dalla voce d'archivio, Truss NX usa i valori d'archivio. La voce riporta entrambe le coppie di numeri.

In Truss NX il materiale è un riferimento all'archivio: analisi e verifiche non usano due fonti diverse. Dopo l'importazione controlla che ogni materiale punti alla voce voluta e che gli override facoltativi di E e γ siano intenzionali.

### Sezioni

- **Poligono scartato**: un campo di sezione che non è dichiarato né pieno né foro non viene importato. Controlla la sezione indicata e ricostruisci il campo se necessario.

Le sezioni rettangolari e circolari conservano le misure; le altre forme arrivano come generiche a poligoni. Verifica contorni, fori, area e proprietà calcolate dal server.

### Ruoli e classe di servizio

- **Ruoli da assegnare**: corrente superiore, corrente inferiore, montante e diagonale non sono dedotti dal file. Il ruolo determina le lunghezze libere automatiche dell'acciaio; un ruolo mancante porta l₀ = L e un avviso.
- **Classe di servizio predefinita**: per il legno viene impostata la classe 1. Controllala nel passo Progetto e, se serve, assegna una classe diversa alle singole aste.

## Cosa controllare dopo l'importazione

1. **Geometria**: coordinate, estremi, nodi coincidenti o isolati, aste doppie e lunghezze.
2. **Ruoli**: assegnali prima di fare affidamento sulle lunghezze libere automatiche.
3. **Materiali dall'archivio**: categoria, voce, E, γ e resistenze; controlla le conversioni segnalate.
4. **Sezioni**: dimensioni, poligoni scartati, proprietà e classe in compressione.
5. **Classe di servizio**: default del progetto ed eventuali override per asta.
6. **Ritegni e lunghezze libere**: imposta l₀ fuori piano quando non esiste un ritegno a ogni nodo.
7. **Vincoli e carichi**: controlla soprattutto le voci scartate per direzione non valida.
8. **Categorie e durate**: sostituisci la variabile generica con l'azione reale e verifica i default di durata.
9. **Combinazioni**: correggi quelle vuote, assegna il tipo giusto oppure rigenerale dopo aver classificato le condizioni.
10. **Calcolo**: esegui un nuovo calcolo e confronta criticamente i risultati, senza assumere che coincidano con quelli salvati.

## Perché i risultati possono cambiare

Truss NX corregge problemi del modello precedente e usa NTC 2018 con EC3 ed EC5. In particolare cambiano proprietà baricentriche, regole di instabilità del legno, kmod, γM, lunghezze libere e classificazione delle sezioni. Un esito diverso e più severo non significa che l'importazione abbia alterato il file: leggi il rapporto e la pagina [Validazione e limiti](validazione.md).

## Gli esempi del menu

**File → Esempi** offre la capriata inglese in legno, la travatura Warren in acciaio e la mensola reticolare in acciaio. Sono presentati come progetti propri e aperti senza rapporto d'importazione. Salvali come `.trussnx` se vuoi usarli come base.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/importazione.md).*
