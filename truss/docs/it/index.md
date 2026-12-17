# Truss NX

**Truss NX** è l'app GeoStru per il calcolo delle **capriate e delle travature reticolari piane in acciaio e in legno**. È il porting web del desktop Truss2D: il modello è formato da aste incernierate ai nodi, che lavorano solo a sforzo normale.

Il disegno al centro mostra la travatura mentre la componi. Dopo il calcolo presenta sforzi, deformata ed esiti delle verifiche; il pannello **Verifiche** a destra ne dà la sintesi.

[**Apri Truss NX**](https://nx.geostru.ai/truss/){ .md-button .md-button--primary }

![Truss NX: i dieci passi, il disegno degli sforzi e il pannello delle verifiche](img/11-panoramica.jpg)

## A chi serve

Serve al progettista strutturale che deve modellare e verificare una travatura piana, dalle capriate di copertura alle travi Warren e alle mensole reticolari. Puoi partire dal progetto di **Nuovo**, da uno degli esempi del menu **File**, da una geometria generata, dal disegno libero oppure da un file `.tsl`.

## Cosa fa

- genera otto tipologie: **Standard (Howe), Fink, All'inglese, A ventaglio, Warren, Neville, A mensola, Alla tedesca**;
- consente il disegno libero di nodi e aste, con ruoli di corrente superiore, corrente inferiore, montante e diagonale;
- gestisce cerniere e carrelli, condizioni di carico nodali e peso proprio delle aste;
- genera combinazioni **SLU e SLE** secondo NTC 2018, con coefficienti modificabili;
- esegue l'analisi lineare a bielle e calcola spostamenti, sforzi normali, reazioni e inviluppi;
- verifica le aste a trazione, compressione e instabilità secondo **NTC 2018 con EC3 ed EC5**;
- calcola dal server le proprietà baricentriche delle sezioni;
- importa i file `.tsl` con un rapporto delle conversioni e dei dati non importati;
- produce una relazione Word ripercorribile e tavole DXF delle quattro viste;
- salva in `.trussnx` e su GeoDropbox.

Le ipotesi e le formule sono in [Cenni teorici](teoria.md).

## Cosa non fa

I limiti fanno parte del modello, non sono avvisi secondari.

- **Niente flessione, taglio o momento nelle aste.** I carichi devono essere applicati ai nodi. Il peso proprio è ripartito ai nodi e non produce flessione locale.
- **Niente effetti globali del secondo ordine.** L'analisi è lineare e del primo ordine; l'instabilità è verificata asta per asta.
- **Niente verifica dei collegamenti.** Nodi, bulloni, saldature, unioni del legno, eccentricità e piastre si verificano a parte.
- **Niente area efficace di classe 4.** Un'asta d'acciaio di classe 4 in compressione è **non verificabile**.
- **Niente verifica automatica delle frecce.** Gli spostamenti SLE sono calcolati e riportati, ma non confrontati con un limite.
- **Niente instabilità torsionale, flesso-torsionale o per svergolamento** e nessuna interazione N-M.
- **Niente rotazione della sezione per asta.** L'asse verticale della sezione sta nel piano della travatura.
- **Niente sezioni cave per il legno**, né verifiche a flessione, taglio, compressione ortogonale alle fibre, fuoco o deformabilità differita.
- **Niente cavi o tiranti d'acciaio**, vincoli elastici, cedimenti imposti o combinazioni sismiche, EQU e GEO.
- **Niente modelli molto grandi.** Il solutore denso è pensato per travature di dimensioni usuali nelle applicazioni desktop.

La scelta dello schema, dei ritegni, delle azioni e dei collegamenti resta responsabilità del progettista.

## I dieci passi

| Passo | Cosa contiene |
|---|---|
| 1. Progetto | dati generali, normativa, classe di servizio, posizione, studio e rapporto d'importazione |
| 2. Geometria | generatore delle otto tipologie, nodi, aste e ruoli |
| 3. Materiali e sezioni | catalogo, archivi, assegnazioni, lunghezze libere e opzioni delle verifiche |
| 4. Vincoli | direzioni Ux e Uy bloccate, cerniere e carrelli |
| 5. Carichi | peso proprio, condizioni, categorie, durate e forze nodali |
| 6. Combinazioni | coefficienti γ e ψ, generazione NTC 2018 e matrice modificabile |
| 7. Calcolo | controllo dei dati, analisi e verifiche |
| 8. Risultati | condizioni, combinazioni, inviluppo, sforzi, spostamenti e reazioni |
| 9. Verifiche | sfruttamenti, esiti, combinazioni governanti e valori intermedi |
| 10. Relazione ed export | anteprima, relazione Word e tavole DXF |

Ogni passo è descritto nel [Flusso di lavoro](workflow.md).

## Gratuito e a crediti

Modellazione, generatore, **calcolo**, verifiche, disegni a video e **anteprima della relazione** non consumano crediti. La relazione Word costa **10 crediti**, ogni tavola DXF **10 crediti per vista** e ogni messaggio all'assistente **3 crediti**. Un'operazione fallita non si paga. Vedi [Crediti](crediti.md).

## Sessione e salvataggio

Il progetto resta nella sessione per **30 minuti di inattività**. Salvalo con **File → Salva** o **Salva con nome…** in un file `.trussnx`, oppure su **GeoDropbox**.

!!! warning "Attenzione"
    Le modifiche si salvano da sole nella sessione: «Modifiche salvate», in basso a sinistra, non significa salvato in un file sul tuo computer. Il file lo scrive il pulsante **Salva** nella barra in alto.

## Mappa del manuale

| Capitolo | Contenuto |
|---|---|
| [Guida rapida](quickstart.md) | dal progetto di Nuovo alla relazione; una Warren generata |
| [Flusso di lavoro](workflow.md) | i dieci passi, il disegno centrale e il pannello Verifiche |
| [Cenni teorici](teoria.md) | bielle, combinazioni, sezioni, acciaio, legno e instabilità |
| [Importazione dei file .tsl](importazione.md) | apertura, rapporto voce per voce e controlli successivi |
| [Formati](formati.md) | `.trussnx`, `.tsl`, Word, DXF e GeoDropbox |
| [Crediti](crediti.md) | azioni gratuite, tariffe, ripetizioni ed errori |
| [Assistente AI](assistente.md) | lettura, modifica, calcolo e limiti dell'assistente |
| [Validazione e limiti](validazione.md) | prove, riferimenti, scarti e campo d'impiego |
| [Domande frequenti](faq.md) | labilità, classe 4, ritegni, combinazioni e altri dubbi |

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/index.md).*
