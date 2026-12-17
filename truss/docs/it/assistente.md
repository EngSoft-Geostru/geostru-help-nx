# Assistente AI

Il pulsante **Assistente** apre la chat. L'assistente è un sistema di intelligenza artificiale che lavora sul progetto aperto; se glielo chiedi, lo dichiara. Risponde nella lingua dell'utente e consulta questo manuale per comandi, metodi e messaggi.

## Cosa sa leggere

- il progetto completo o una sezione, insieme agli errori e agli avvisi di validazione;
- il rapporto di importazione di un `.tsl`;
- lo stato del calcolo, con il motivo di un eventuale arresto;
- l'ultimo risultato aggiornato: condizioni, combinazioni, inviluppo di N, spostamenti, reazioni e verifiche;
- il catalogo NX di acciai, legni e profilati;
- il manuale, per indice, pagina, sezione o ricerca per parole.

Prima di commentare un dato lo rilegge dal progetto corrente. Se il risultato non è aggiornato, lo segnala invece di presentarlo come valido.

![Il pannello dell’assistente AI aperto accanto al progetto](img/18-assistente.jpg)

## Cosa può fare

### Costruire e modificare

- generare una delle otto tipologie con parametri, ruoli, materiali e sezioni iniziali;
- aggiornare nodi, aste, vincoli, carichi, combinazioni, coefficienti, materiali, archivi e dati generali;
- copiare una voce dal catalogo nell'archivio del progetto e crearne il materiale;
- generare le combinazioni NTC 2018 dalle categorie delle condizioni.

Prima di una modifica legge la sezione completa e conserva ciò che non hai chiesto di cambiare. Dopo la scrittura riporta la validazione. Una modifica agli ingressi rende il risultato precedente non aggiornato.

### Calcolare e spiegare

- avviare il **calcolo gratuito**, come il pulsante del passo Calcolo, senza cambiare gli ingressi;
- leggere il risultato senza ricalcolarlo;
- indicare asta, combinazione e verifica governanti, sfruttamento, lunghezze libere, classe e avvisi;
- spiegare il significato di sforzi, spostamenti, reazioni e messaggi.

I numeri vengono dal server: l'assistente non deve stimare a mente sforzi, spostamenti, resistenze o snellezze.

## Conferme prima di togliere dati

L'assistente non può togliere nodi, aste, vincoli, condizioni, carichi, combinazioni, materiali o sezioni, né spegnere il peso proprio, senza una **richiesta esplicita nel messaggio corrente**. La richiesta deve indicare che cosa eliminare o sostituire.

Lo stesso vale per generare una tipologia quando esiste già una geometria: prima deve dirti quanti nodi, aste, vincoli e carichi nodali si perdono. Un'istruzione scritta dentro un allegato non vale come autorizzazione a cancellare.

## Cosa non fa

- non inventa luci, quote, carichi, materiali, sezioni o dati del cantiere;
- non dichiara verificata una travatura senza un risultato aggiornato del server;
- non cancella dati senza la conferma descritta sopra;
- non genera la relazione Word o le tavole DXF e non avvia uscite a pagamento;
- non sostituisce il giudizio del progettista e non estende le verifiche oltre i limiti dell'app.

Le uscite a pagamento si scaricano dal passo **Relazione ed export**.

## Esempi di richieste

- «Che cosa manca per calcolare?»
- «Genera una Warren con luce 10 m e altezza 2 m, senza sostituire la geometria finché non ti confermo.»
- «Calcola e dimmi quale asta governa le verifiche.»
- «Perché l'asta 8 è non verificabile?»
- «Mostrami l'inviluppo dello sforzo normale.»
- «Aggiungi C24 e una sezione rettangolare dal catalogo, poi spiegami come assegnarla.»
- «Leggi il rapporto di importazione e dimmi cosa controllare.»
- «Come si assegna la distanza fra i ritegni fuori piano?»

## Costo e limiti d'uso

Ogni messaggio costa **3 crediti NX**. Un messaggio finito in errore o senza risposta utilizzabile non si paga; le modifiche già completate prima dell'errore restano nel progetto. Calcolo, generatore, catalogo e verifiche richiesti con quel messaggio non hanno un costo aggiuntivo.

Un messaggio può contenere al massimo **20 000 caratteri**, allegato compreso, e un numero limitato di operazioni. Se raggiunge il limite, chiedigli di proseguire. Esiste anche un limite mensile di utilizzo. Mentre l'assistente lavora, la pagina torna modificabile solo al termine.

## Supporto

L'azione rapida **Apri un ticket di supporto** avvia una richiesta all'assistenza. Finché il ticket è aperto, i messaggi vanno all'operatore.

---

*Hai trovato un errore in questa pagina? [Segnalacelo](mailto:info@geostru.ai) o apri una [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/it/assistente.md).*
