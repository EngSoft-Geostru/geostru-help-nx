# Domande frequenti

**Il calcolo consuma crediti?**
No. Calcolo, verifiche, generatore, disegni a video e anteprima della relazione sono gratuiti. Paghi la relazione Word, ogni vista DXF e i messaggi all'assistente. Vedi [Crediti](crediti.md).

**Perché la mia travatura è labile?**
Il conteggio 2n − (m + r) può segnalare troppo pochi vincoli o aste, ma anche un conteggio corretto non esclude un meccanismo. Controlla nodi isolati, maglie senza diagonali, vincoli mancanti e direzioni libere. Se il motore indica nodo e direzione, aggiungi un'asta o un vincolo che elimini proprio quel movimento, senza introdurre aste doppie.

**Perché l'asta è «non verificabile» e non semplicemente «non verificata»?**
«Non verificata» significa che la resistenza calcolata è superata: η > 1. «Non verificabile» significa che manca un dato o che il metodo non copre il caso: classe 4 in compressione, sezione non valida, materiale mancante, lunghezza libera non valida, combinazioni SLU assenti o sforzi non disponibili. Leggi il motivo nel passo Verifiche.

**Che cosa devo fare con una sezione di classe 4?**
Truss NX non calcola l'area efficace. In compressione l'asta resta non verificabile; non interpretare il risultato come una verifica negativa già completa. Scegli una sezione di classe 1–3 oppure esegui a parte la verifica di classe 4 con un metodo idoneo. In sola trazione la classe non blocca la verifica.

**Come assegno i ritegni fuori piano?**
Nel passo **Materiali e sezioni**, tabella **Assegnazione alle aste**, scrivi in **l₀ fuori piano** la distanza efficace fra i ritegni laterali, in metri. Il default l₀ = L presuppone un ritegno a ogni nodo. Se i ritegni sono solo su alcuni nodi, il valore deve rappresentare la distanza reale secondo lo schema adottato. **l₀ nel piano** resta automatica se la lasci vuota.

**Perché l'Appendice BB riduce la lunghezza libera della mia asta?**
Perché l'opzione **Riduzioni dell'Appendice BB · EC3** è attiva e il ruolo e la forma dell'asta rientrano in una regola automatica. Le condizioni presuppongono correnti che vincolano le estremità e collegamenti con almeno due bulloni o saldatura. Se non sono soddisfatte, disattiva le riduzioni o assegna esplicitamente l₀. Vedi [Instabilità](teoria.md#instabilita).

**Perché un override di l₀ cambia anche il trattamento dell'angolare?**
Per un angolare singolo di parete, la snellezza efficace BB.1.2 si applica solo con le lunghezze automatiche. Un override, anche in un solo piano, disattiva quella trasformazione per l'intera asta; l'altro piano conserva comunque la propria lunghezza automatica se non è stato imposto.

**Perché le combinazioni sono tante?**
Ogni variabile diventa principale a turno; il generatore considera azioni permanenti sfavorevoli e favorevoli, variabili di accompagnamento presenti o assenti e i quattro tipi SLU/SLE. Le condizioni della stessa categoria restano alternative e la manutenzione non si combina con neve e vento. Le combinazioni duplicate sono eliminate.

**Che cosa conserva «Genera le combinazioni»?**
Sostituisce le combinazioni generate e non modificate. Mantiene quelle manuali e quelle generate ma successivamente modificate, aggiungendole in coda, ed elimina i duplicati. Se cambi una cella di una combinazione generata, essa diventa **modificata**.

**Perché le verifiche sono assenti anche se il calcolo è riuscito?**
Le verifiche delle aste usano solo combinazioni **SLU**. Se hai calcolato solo condizioni o combinazioni SLE, l'analisi può essere valida ma non ci sono azioni SLU da verificare. Genera o aggiungi combinazioni SLU e ricalcola.

**Perché una combinazione con N minore governa il legno?**
Perché kmod dipende dalla durata più breve fra le azioni presenti con coefficiente non nullo. Una combinazione permanente può avere resistenza di progetto più bassa di una di breve durata; lo sfruttamento può quindi essere maggiore anche con |N| minore. Controlla kmod, classe di servizio e γM nel dettaglio.

**Come inserisco un carico di copertura in kN/m²?**
Devi prima ridurlo a forze nodali, tenendo conto di interasse e aree di competenza, poi inserire Fx e Fy nel passo Carichi. Il modello non applica carichi distribuiti alle aste e non calcola la flessione locale. Per gravità Fy è negativa.

**Il peso proprio genera flessione nelle aste?**
No. Il peso A·L·γ è diviso a metà fra i due nodi estremi. È coerente con il modello a bielle, ma non verifica la flessione locale di un corrente continuo o di un'asta caricata fra i nodi.

**Perché compare l'avviso di snellezza oltre 200 se l'asta è verificata?**
La snellezza oltre 200 in compressione è segnalata come avviso geometrico. Non cambia da sola η o l'esito resistente. Valuta l'avviso insieme a lunghezze libere, ritegni e criteri normativi.

**Perché il ruolo «Da assegnare» è importante?**
Perché il ruolo determina le lunghezze libere automatiche dell'acciaio. Senza ruolo il programma usa l₀ = L e segnala un avviso quando serve una scelta BB. Assegna corrente superiore, corrente inferiore, montante o diagonale prima di interpretare le verifiche.

**Truss NX verifica le frecce SLE?**
No. Calcola spostamenti per le combinazioni SLE e riporta il massimo per combinazione, ma non li confronta con un limite. Il controllo spetta al progettista.

**Truss NX verifica bulloni, saldature e unioni del legno?**
No. I collegamenti e le eccentricità dei nodi sono esclusi. Le regole automatiche di lunghezza libera assumono determinate condizioni di collegamento, ma non ne costituiscono la verifica.

**Perché dopo l'importazione di un .tsl i risultati cambiano?**
I risultati salvati non sono importati. Il progetto viene ricalcolato con NTC 2018, EC3 ed EC5 e con i difetti del motore precedente corretti. Leggi il rapporto, assegna ruoli e classi di servizio e controlla le categorie importate come variabile generica.

**Perché il risultato è «non aggiornato»?**
Hai cambiato un ingresso che entra nel calcolo. Premi di nuovo **Calcola**. La relazione e le viste DXF di risultato richiedono un calcolo aggiornato.

**Dove viene salvato il progetto?**
Le modifiche dei passi si salvano da sole nella sessione: «Modifiche salvate», in basso a sinistra, si riferisce a quella. Per conservare il lavoro usa il pulsante **Salva** nella barra in alto (o **File → Salva con nome…**) in `.trussnx`, oppure **GeoDropbox**. La sessione scade dopo 30 minuti di inattività.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/faq.md).*
