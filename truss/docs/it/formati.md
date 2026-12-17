# Formati

## Progetto Truss NX (.trussnx)

È il formato di lavoro. È un file JSON con `formato: "truss-progetto"` e `versione: 1`; contiene **solo gli ingressi**: dati generali, studio, opzioni, nodi, aste, vincoli, peso proprio, condizioni, combinazioni, coefficienti, materiali, archivi e rapporto d'importazione se presente. Non contiene risultati né stato grafico.

- **File → Salva** riscrive il file aperto, quando il browser lo consente; altrimenti chiede dove salvare;
- **File → Salva con nome…** crea un nuovo `.trussnx`;
- **File → Apri…** apre un `.trussnx` o un `.tsl`.

Dopo l'apertura il calcolo si ripete gratuitamente. Una versione futura del formato, un JSON non valido o un progetto oltre i limiti ammessi vengono rifiutati. Si consiglia di modificare il progetto dai passi dell'app, non a mano.

## File .tsl

I file `.tsl` del desktop Truss2D si aprono con **File → Apri…** e sono convertiti con un rapporto. Truss NX non scrive `.tsl`: il lavoro va salvato in `.trussnx`. Vedi [Importazione](importazione.md).

## Relazione Word (.docx)

Dal passo **Relazione ed export**, con un calcolo completo e aggiornato. La relazione contiene:

- dati generali, normativa e modello con nodi, aste, materiali e sezioni;
- condizioni, coefficienti e combinazioni;
- inviluppo dello sforzo normale, reazioni SLU e spostamenti massimi SLE;
- criteri e tabelle delle verifiche, con il dettaglio della combinazione governante;
- figure di schema, inviluppo, deformata e sfruttamento;
- rapporto d'importazione, se presente, limiti dichiarati e blocco **Codice di calcolo**.

Il blocco riporta applicazione, versione dell'app, versione del motore e riferimenti di validazione. L'**Anteprima** gratuita mostra lo stesso contenuto senza quel blocco. La relazione Word costa **10 crediti**, addebitati solo a documento prodotto.

## Tavola DXF

Le viste disponibili sono:

| Vista | Contenuto |
|---|---|
| **Schema** | travatura con nodi, aste, vincoli e carichi |
| **Sforzi (inviluppo)** | N max e N min sulle combinazioni |
| **Deformata** | forma deformata del caso selezionato |
| **Verifiche** | sfruttamento massimo ed esiti delle aste |

Ogni file costa **10 crediti per vista**. Le viste di risultato richiedono un calcolo aggiornato. Il file porta la firma di **ENGSOFT SRL — GeoStru** in un commento DXF di gruppo 999: i lettori conformi lo ignorano e la geometria resta leggibile. Un DXF non prodotto o vuoto non si paga.

## GeoDropbox

Con il pulsante **GeoDropbox** salvi il progetto `.trussnx` in un progetto GeoDropbox e lo riapri da lì, anche da un altro computer. Il salvataggio e la riapertura non consumano crediti.

## Disegni a video

Schema, Sforzi, Deformata e Verifiche nella colonna centrale sono gratuiti e non richiedono un export. Anche l'anteprima della relazione è gratuita.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/formati.md).*
