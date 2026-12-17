# Validazione e limiti

La validazione documenta campo d'impiego, basi teoriche, casi di prova e scarti noti del codice di calcolo. Serve al progettista per valutare l'affidabilità del programma, come chiede il punto 10.2 delle NTC 2018.

Non è una certificazione: nessun ente terzo è coinvolto. Non sostituisce il controllo del modello, dei dati e dei risultati da parte di chi firma il progetto.

Il riferimento generale è la pagina [Validazione del codice di calcolo](https://geostru.ai/en/validation/). La versione **1.1.0** del motore e la versione dell'applicazione sono stampate nel blocco «Codice di calcolo» di ogni relazione.

## Che cosa è stato provato

- **FEM contro forme chiuse**: triangolo isostatico, travatura Pratt, mensola, sistema iperstatico con aree diverse, peso proprio ai nodi e combinazioni con coefficienti decimali; sono provati anche labilità, reazioni, equilibrio e precisione.
- **Parità del porting**: confronto con l'oracolo del desktop e con gli spostamenti salvati in due file `.tsl`.
- **Sezioni**: HE 100 A con integrazione analitica dei raccordi e cinque profili contro i valori tabellati, inclusi asse minimo e raggio d'inerzia dell'angolare.
- **Verifiche con conti a mano**: HE 100 A S275 in compressione e instabilità, trazione con area netta, tubo quadro, legno C24 con kmod e kc, lamellare GL24h con kh.
- **Combinazioni**: coefficienti e regole NTC 2018 ricalcolati a mano, incluse alternative di categoria, manutenzione e conservazione delle combinazioni manuali.
- **Generatore**: rango e isostaticità delle otto tipologie, coordinate, parametri non validi e confronto con gli esempi disponibili.

## Scarti principali

| Prova | Esito documentato |
|---|---|
| Casi FEM a forma chiusa | scarto relativo massimo 6,6·10⁻¹⁵ |
| Modalità corretta contro l'oracolo in doppia precisione | scarto relativo massimo 2,8·10⁻¹⁴ |
| Spostamenti salvati dal desktop, modalità di parità | scarto relativo massimo 1,6·10⁻⁷ |
| Profili contro i tabellati | entro 0,5 % sull'area e 1 % sui momenti; massimo 0,32 % sui momenti principali riportati |
| HE 100 A S275, verifica a mano | scarto relativo massimo 4,3·10⁻⁶ |
| SHS 100×5 contro valori arrotondati del tabellato | −0,20 %, spiegato dalla geometria effettiva |
| 21 verifiche di legno salvate, modalità di parità | scarto massimo 7,6·10⁻⁸ |
| Combinazioni e generatore | regole e coefficienti attesi verificati |

Gli scarti delle sezioni derivano dalla geometria calcolata dalle misure, raccordi compresi, e non sono nascosti sostituendo le proprietà con valori calibrati sul catalogo.

## Limiti delle prove

La parità con il desktop reale è disponibile per gli spostamenti di due progetti con **solo peso proprio**. Carichi utente e combinazioni sono provati con forme chiuse e oracolo; la parità dimostra che il porting riproduce il riferimento, non che il riferimento sia di per sé corretto.

Per l'acciaio il riscontro indipendente principale è costituito dai conti a mano. I casi completi pubblicati coprono HE 100 A e SHS 100×5; non costituiscono una prova esaustiva di ogni sezione, curva o configurazione dell'Appendice BB.

## Campo d'impiego

Truss NX calcola travature reticolari **piane**, con aste a cerniera e due traslazioni per nodo. Esegue analisi elastica lineare del primo ordine, peso proprio, carichi nodali, combinazioni NTC 2018 e inviluppo di N. Verifica le aste sulle combinazioni SLU:

- acciaio S235, S275, S355 e S450: classe, trazione lorda e netta, compressione e instabilità flessionale nei due piani;
- legno massiccio e lamellare: trazione con kh, compressione, instabilità con kc, kmod e γM;
- profili I/H, angolari singoli e doppi, tubi, sezioni piene e generiche con proprietà calcolate dalle misure.

## Limiti che incidono sul progetto

- carichi solo ai nodi e nessuna flessione locale;
- nessun secondo ordine globale, non linearità o instabilità d'insieme;
- collegamenti, eccentricità dei nodi e angolari collegati su un'ala non verificati;
- classe 4 in compressione non verificabile, senza area efficace;
- spostamenti SLE calcolati ma non confrontati con limiti di freccia;
- sola instabilità flessionale, senza torsione, flesso-torsione, svergolamento o N-M;
- asse verticale della sezione nel piano e nessuna rotazione per asta;
- legno solo pieno, senza verifiche a flessione, taglio, fuoco o deformabilità differita;
- nessuna combinazione sismica, EQU o GEO e un solo γQ per le variabili;
- default fuori piano pari a L: spetta al progettista assegnare la distanza reale fra ritegni;
- solutore denso adatto a travature di dimensioni usuali, non a grandi modelli.

## Differenze rispetto ai file .tsl

Il motore utente usa la doppia precisione e corregge difetti del desktop; la modalità di parità è riservata alle prove. Per questo un progetto riaperto può dare risultati diversi e più severi, in particolare per instabilità del legno, proprietà baricentriche, kmod, γM, lunghezze libere e classificazione. I risultati salvati nel `.tsl` non vengono importati.

## Riproduzione

I casi sono nella suite della soluzione Truss e si eseguono con:

```bash
export PATH=/usr/local/share/dotnet:$PATH
cd Truss
dotnet test Truss.sln
```

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/validazione.md).*
