# Progetto "Il Consigliere" (bozza, 3 dicembre 2026)

Richiesta dell'utente: un personaggio che lo accompagna per tutta la partita. Il personaggio:
- cambia in base allo scenario di partenza;
- spiega cosa fare e perché;
- crea missioni principali e secondarie con ricompense;
- aiuta a far crescere il personaggio (abilità, talenti, punti);
- dà un filo alla storia.

Stato: solo progetto. Si realizza DOPO che il gioco con le mod è stabile, come parte del modulo "ROT Personale".

## Principio di base
- **L'ossatura è fissa, scritta da noi in C#.** Missioni, obiettivi, ricompense, consigli sulle abilità. Funziona sempre, offline, gratis, senza errori dell'IA. Bannerlord ha un sistema di missioni (QuestBase) con diario, obiettivi e ricompense vere: si usa quello.
- **L'IA è uno strato facoltativo sopra.** Serve a far parlare il consigliere liberamente e a scrivere i testi delle missioni secondarie. Si fa con AI Influence, configurando il personaggio nel suo Content Editor, oppure con una nostra chiamata a un modello. Se l'IA è spenta, il consigliere usa i dialoghi fissi.
- **Personaggi originali.** Il consigliere non è un personaggio canonico della saga, per non entrare in conflitto con ROT e gli eventi scriptati.

## 1. Il consigliere secondo la partenza (ROT Start)
Il gioco legge cultura e scenario del giocatore all'inizio e sceglie il consigliere. Esempi:

| Partenza | Consigliere (esempio) | Stile |
|---|---|---|
| Nord | Vecchio uomo d'armi giurato alla tua famiglia | Onore, prudenza, "l'inverno sta arrivando" |
| Dorne | Ex informatrice di una casa dorniana | Pazienza, intrigo, vendetta fredda |
| Popolo Libero | Vecchia cacciatrice di oltre la Barriera | Sopravvivenza, diffidenza verso i "inginocchiati" |
| Terre dell'Ovest / Corona | Maestro rinnegato, senza catena | Oro, alleanze, calcolo |
| Valyria / Essos | Esule ed ex mercenario | Pragmatismo, eserciti a pagamento, draghi |
| Cavaliere errante / generico | Scudiero anziano di un cavaliere morto | Codice cavalleresco, tornei |

Il consigliere è un compagno nel gruppo. Alla sua morte gli subentra un allievo, così il filo non si spezza.

## 2. Trama principale (capitoli, da adattare per partenza)
1. **Sopravvivere:** primi soldi, primi uomini, equipaggiamento decente.
2. **Farsi un nome:** fama, primo torneo, diventare cavaliere (con il rango di A Life of Ice and Fire).
3. **Al servizio di un lord:** giurare fedeltà, combattere nelle sue guerre, guadagnarne la fiducia.
4. **Una terra tua:** il primo feudo.
5. **Fondare una casata:** matrimonio, erede, stemma e motto, un adulto di sangue nel clan per la successione.
6. **Grande casata:** una città, alleanze, posto nel concilio, vassalli.
7. **Fuoco e sangue** (facoltativo, con ROT Dragon Hatching): spedizione per le uova, tana in una città, il primo drago.

Ogni capitolo ha:
- obiettivi chiari nel diario;
- una spiegazione del consigliere sul perché;
- ricompense: oro, fama, relazioni, oggetti, truppe, esperienza.

I capitoli reagiscono agli eventi di ROT, per esempio la guerra dei cinque re o la morte di un re. Se la mod si aggiunge a partita già iniziata, il gioco riconosce i traguardi già raggiunti e salta i capitoli fatti.

## 3. Missioni secondarie
Generate a regole in base alla situazione:
- banditi vicino ai tuoi villaggi;
- debiti con la Banca di Ferro;
- faide aperte da risolvere;
- tornei in arrivo;
- matrimoni da combinare;
- scorte per l'inverno;
- lord ostili.

Ricompense proporzionate. Con l'IA attiva, i testi diventano più vari e personali.

## 4. Crescita del personaggio
- Il consigliere propone un **percorso** in base allo stile scelto: cavaliere, comandante, signore/amministratore, mercante, spia, domatore di draghi.
- Ogni tanto analizza abilità, talenti e punti focus e consiglia dove investire, spiegando perché.
- Avvisa quando un talento importante è vicino.

## 5. Fasi di lavoro
1. **A:** consigliere che si unisce all'inizio, consigli sulle abilità, capitolo 1 della trama.
2. **B:** capitoli 2-7 e varianti per partenza.
3. **C:** missioni secondarie a regole.
4. **D:** voce e dialoghi liberi con l'IA (facoltativo).

## Requisiti e limiti
- **Strumenti e test:**
  - servono le DLL di Bannerlord 1.4.8 per compilare;
  - i test li fa l'utente sul suo PC, con i log di Crash Doctor;
  - comodo il Remote Control.
- **Da verificare prima di iniziare:**
  - come ROT Start salva lo scenario di partenza, da leggere nei suoi file;
  - eventuali conflitti con missioni di ROT e A Life of Ice and Fire.
- **Progetto grande:** più settimane di lavoro a cicli, con scrittura, prova e correzione.
- **Una volta in un salvataggio, la mod resta:** toglierla può rompere quel salvataggio.
