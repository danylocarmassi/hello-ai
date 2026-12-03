# Progetto: Realm of Thrones moddato al massimo (Bannerlord, PC Windows)

Rispondi sempre in italiano.

## Obiettivo
Installare Mount & Blade II: Bannerlord con la mod Realm of Thrones (ROT) nella versione più aggiornata, più realistica e fedele possibile alla saga, con grafica migliorata e, alla fine, tutto tradotto in italiano.

## Priorità dell'utente (in ordine)
1. Fedeltà alla saga: ambientazioni, personaggi e casate uguali ai libri, eliminando ogni traccia di Calradia.
2. Trama e successione sensate: eredità secondo le leggi di Westeros, faide, conseguenze. Deve sembrare di stare nella saga.
3. Realismo e spettacolo: grafica, audio e combattimento devono far sembrare Bannerlord un altro gioco.
4. Non noioso: varietà di cose da fare anche a metà partita, non solo guerra continua.
Proposta di massima per pilastro in `piano-mod.md`. **Lista definitiva verificata su Nexus e guida passo per passo in `guida-installazione.md`** (fonte principale da qui in avanti). Riepilogo di cosa cambia nel gioco in `cosa-aspettarsi.md`.

## Fatti verificati (3 dicembre 2026, da ModDB)
- Ultima versione: **ROT 8.2**, uscita il 30/11/2026, 13,43 GB, per **Bannerlord 1.5.7 + DLC War Sails**. Novità: metalupi, 4 missioni (fuga di Tyrion), assedi/arene Meereen, Pyke, Torri Gemelle, truppe Beesbury, Swann, Ashford, Corbray.
- Versione precedente: ROT 8.1.2 per Bannerlord 1.4.8 + War Sails.
- Senza War Sails: ROT 7.1 per Bannerlord 1.3.15 (versione finale senza DLC).
- Su ModDB sono ancora scaricabili tutte le versioni, compresa ROT 8.1.2 (24/08/2026).
- CORRETTO il 3/12/2026 (verificato su SteamDB): dall'11/11/2026 la versione NORMALE (public) di Steam è la **1.5.7**. La 1.4.8 resta disponibile come ramo **"v1.4.8"** in Proprietà > Beta. Per ROT 8.1.2 bisogna quindi SELEZIONARE quel ramo. Un'informazione precedente (1.4.8 = versione normale) era sbagliata, perché basata su pagine anteriori all'11/11.
- A Life of Ice and Fire (Nexus 12373): unica versione v1.0.0 del 29/07/2026, per Bannerlord 1.4.X e ROT 8.X. Consiglia anche: And Now My Watch Begins, Historical Gender Inequality (donne non guidano eserciti, come nei libri), Consequences of Crime, AI Influence. Forse incompatibile con "Realm of Thrones Expanded" e "Family Expanded". Va caricata sotto ROT. Gestisce anche gli eventi scriptati di ROT (morte di Tywin, Matrimonio Viola, ritorno degli Stark dopo la Battaglia dei Bastardi). Consiglia una nuova campagna.
- Esistono sub-mod "World State" (Conquista di Aegon, Ribellione di Robert, Danza dei Draghi): richiedono War Sails e una nuova campagna.

## Problema principale
ROT 8.2 è appena uscita: molte sub-mod sono state fatte per ROT 8.0/8.1 (Bannerlord 1.4.8). Opzioni:
1. ROT 8.2 subito con poche sub-mod, aggiungendone altre man mano che vengono aggiornate.
2. ROT 8.1.2 su Bannerlord 1.4.8 (verificare che sia selezionabile nelle beta di Steam) con lista completa.
3. ROT 7.1 su 1.3.15 senza War Sails (la più stabile).

## Mod candidate (da verificare una per una su Nexus: esistenza e compatibilità)
- Librerie obbligatorie: Harmony, ButterLib, UIExtenderEx, Mod Configuration Menu (MCM).
- Politica (sceglierne UNA base, si sovrappongono): Diplomacy / Small Council + Great Houses / A Life of Ice and Fire / Dramalord.
- Lore: Blood Debts & Faceless Men; And Now My Watch Begins; Fleets of Westeros; ROT Start; Family Lineage; Dynasty & Succession; Westeros Houses; New Villages for ROT; Pyromancers Guild.
- Combattimento: Realistic Battle Mod (RBM), Battle Atmosphere for ROT, Xorberax's Legacy, Dismemberment Plus, Distinguished Service.
- Overhaul pesanti da evitare per ora: A Clash of Kings (Banner Kings + ROT), Bellum Civile.
- Fonte principale delle sub-mod: video di Collier (https://youtu.be/06CSo-zonn4) e il documento Google linkato nella sua descrizione. Analisi completa con ID Nexus in `analisi-video-collier.md`. Il secondo video (https://youtu.be/s6T_WEZiGds) riguarda Bannerlord base, non ROT: utile solo per grafica, audio e combattimento.
- Sovrapposizione: A Life of Ice and Fire contiene già maestri, concilio ristretto e successione, quindi si sovrappone a Small Council e Dynasty & Succession.

## Note tecniche
- Installare gioco e mod su SSD; estrarre con 7-Zip; sbloccare i .dll (in PowerShell: `Get-ChildItem -Recurse *.dll | Unblock-File` nella cartella Modules).
- Ordine di caricamento: librerie in cima, moduli base al centro, moduli ROT in fondo; per le sub-mod seguire l'ordine indicato sulla pagina di ciascuna.
- Grafica: DLSS nativo presente; ReShade per look cinematografico; ombre solo statiche per guadagnare FPS. "DLSS 5 For Bannerlord" (Nexus 13022, verificato 3/12/2026): è un ponte ReShade non ufficiale (basato su github.com/NIGos/dlss5-bridge, MIT), costa circa il 50% degli FPS, in 4K serve almeno una 4080. NVIDIA rilascia ufficialmente DLSS 5 solo per RTX 50: per RTX 40 non c'è ancora una data. La mod per RTX 40 richiede una "patch" scaricata da un commento YouTube (fonte non verificabile, rischio sicurezza). Decisione: rimandare a quando NVIDIA rilascia DLSS 5 ufficiale per RTX 40, e comunque solo alla fine, a lista mod stabile.
- Traduzioni esistenti (verificato 3/12/2026): "Realm of Thrones - Traduzione italiana" (Nexus 5664) è la v4.0 del 2023 per ROT 4.x, obsoleta (utile al massimo come glossario). Nessuna traduzione italiana per ALOIAF e le altre sub-mod. Da controllare se ROT 8.1.2 ha già un file italiano in ModuleData/Languages.
- Il 3/12/2026 la pagina Nexus di ROT (2907) era "in revisione dei moderatori": scaricare ROT da ModDB.
- Italiano: il gioco base è già in italiano. Per le mod, tradurre i file XML in ModuleData/Languages con uno script, proteggendo i segnaposto tra graffe (es. {PLAYER.NAME}) e facendo backup. Da fare alla fine, quando la lista mod è stabile.

## Metodo di lavoro
Partire da un nucleo piccolo (ROT + librerie + una mod politica + combattimento), testare 2-3 ore, poi aggiungere una mod alla volta. Fare backup dei salvataggi prima di ogni aggiunta.

## Idee per mod e patch fatte da noi (dopo l'installazione)
In ordine di priorità. Sempre come moduli SEPARATI: non modificare né ridistribuire i file di altri autori (molti lo vietano, alcuni vietano esplicitamente le modifiche fatte con l'AI). Solo per uso personale.
1. Traduzione italiana di tutte le mod (XML in ModuleData/Languages), con glossario dei nomi delle edizioni italiane della saga e segnaposto {...} protetti.
2. Piccola mod C# (Harmony) per la reggenza del giocatore con erede minorenne su 1.4.8 + ROT 8.1.2, se A Life of Ice and Fire non lo fa già (da verificare in prova).
3. Patch XML per Improved Garrisons (riferimenti rotti al modello "Fanteria" con ROT), se la si vuole usare.
4. Più avanti: fidanzamenti e doti in stile Westeros.
5. IA dentro il gioco (valutazione 3/12/2026): AI Influence (Nexus 9711, v7.1.3, gira su 1.4.x e 1.5.x) fa già dialoghi liberi con i personaggi, diplomazia, eventi e voci con un modello linguistico. Da provare come fase 4, a gioco stabile. Nostro contributo possibile: "bibbia di Westeros" per il suo Content Editor (casate, personaggi, leggi, fatti dei libri, in italiano) e al massimo una sub-mod tramite la sua API pubblica. Non toccarne i file interni (licenza proprietaria). Le risposte dell'IA possono essere direttamente in italiano.
6. Altri usi dell'IA (idee 3/12/2026, nessuna richiesta ancora): diagnosi dei crash dai log di Crash Doctor; controllo di ordine di caricamento e dipendenze (SubModule.xml); nuovi dialoghi e missioni scritti da noi in XML/C# (es. patto di Astapor), fissi e senza costi; bilanciamento di truppe e armi secondo i libri; "Cronache della casata" scritte dall'IA da un registro di eventi esportato da una piccola mod nostra; immagini 2D (schermate di caricamento, ritratti, stemmi dipinti); modelli 3D generati da immagine solo come bozza da sistemare in Blender; musiche ed effetti sonori (integrazione FMOD difficile); taratura di ReShade dagli screenshot; trailer video della campagna. Vietato: voci clonate degli attori o materiale della serie TV.
7. "Registro del Maestro" e corvi (idea 3/12/2026): pulsante/tasto sulla mappa che apre una gazzetta del mondo (battaglie, morti, nascite, eredi, matrimoni, guerre, feudi) con eventi del gioco (CampaignEvents) + interfaccia Gauntlet; per realismo le notizie arrivano in ritardo in base alla distanza, portate dai corvi. Base comune con le "Cronache della casata". Prima provare le mod esistenti: World Events Announcer (12730, supporta 1.4.8) o World News (13755). Lettere con i corvi a scelte fisse (alleanza, matrimonio, riscatto, minaccia) con tempo di viaggio e risposta secondo le regole del gioco = fattibile da noi; lettere libere = già in AI Influence. Chat con giocatori umani NON fattibile: la campagna è solo giocatore singolo.
8. Idee per l'interfaccia (3/12/2026, nessuna richiesta ancora). Facili (testi/XML): voci dell'enciclopedia con la storia dei libri in italiano, titoli corretti (Ser, Lord, Vostra Grazia), date in anni "DC" dalla Conquista, motti nelle schermate di caricamento. Medie (C# + Gauntlet, con UIExtenderEx): pannello della linea di successione secondo le leggi di Westeros con reggente; pannello della casata (vassalli, debiti con la Banca di Ferro, faide aperte); avvisi del consigliere a regole (erede senza tutore, scorte per l'inverno, debiti in scadenza); riepilogo "nelle puntate precedenti" al caricamento; in battaglia stemmi delle casate sopra le formazioni, notizie delle uccisioni con nome e casata, modalità con interfaccia minima. Difficili: disegni sulla mappa 3D (fronti, confini personalizzati), minimappa in battaglia, tema grafico completo stile pergamena (sprite 2D). Con IA: "Chiedi al maestro" (consigli sulla situazione), ritratti generati offline per l'enciclopedia. Rischio: conflitti con altre mod che toccano le stesse schermate.
9. "Il Consigliere" (richiesto dall'utente il 3/12/2026, progetto in `progetto-consigliere.md`): compagno che cambia con la partenza, trama principale a capitoli (da zero a grande casata, draghi facoltativi), missioni secondarie, consigli sulla crescita del personaggio. Ossatura fissa in C# (sistema di missioni del gioco), IA facoltativa sopra per i dialoghi. È il progetto più grande: dopo il gioco stabile.
10. "Armeria e Forgia" (richiesto dall'utente il 3/12/2026, progetto in `progetto-armeria.md`): miglioramento di armi e armature dai fabbri con materiali, gradi del metallo, equipaggiamento dell'esercito pagato, accessori con bonus, in stile MMORPG ma con nomi e bonus da Westeros (acciaio di Valyria solo trovato o riforgiato, vetro di drago). Mod verificate per 1.4.8: ForgeMaster (12928, file "Game v1.4.8") e Retinues (8847, v1.4.14.34 negli Old files, cita le truppe di casata di ROT). Master Smith (11682) forse non trova i fabbri con ROT; Smithing Essentials (14782) solo per 1.5.7. Una sola mod di forgia alla volta. L'utente vuole un sistema "molto corposo" che lo renda partecipe.
Obiettivo a lungo termine dell'utente: una sua "versione 2.0" personale del gioco. Approccio: UN modulo nostro (es. "ROT Personale"), caricato per ultimo, che raccoglie traduzioni, override XML e patch C#/Harmony; sorgenti versionati in questo repository. Cosa si può cambiare: dati XML (truppe, equipaggiamento, personaggi, casate, regni, insediamenti, dialoghi, testi), logica di gioco via C#/Harmony (IA, economia, successione, battaglie, campagna), interfaccia (Gauntlet). Possibile ma lavoro manuale dell'utente con il Modding Kit ufficiale: scene e mappe; modelli 3D/texture/animazioni richiedono strumenti grafici. NON modificabile: il motore (rendering, fisica, rete), che è chiuso. Volti: codici BodyProperties nell'XML, presi dall'editor del gioco.
Grafica e asset (valutazione 3/12/2026): stemmi (codici banner), volti (BodyProperties), assegnazione e statistiche di armi e armature esistenti = fattibili da noi, alto impatto. Texture 2D (stemmi su scudi e sopravvesti, ricolorazioni) = fattibili, importazione nel Modding Kit a mano. Armi 3D nuove = possibili con Blender (script Python, render per controllare), qualità da affinare; import, materiali e LOD nel Modding Kit a mano. Armature 3D nuove = difficili (rigging sullo scheletro di Bannerlord): meglio ritexture di modelli esistenti. Animazioni e nuovi modelli del corpo = non realistici. Fonti: descrizioni dei libri; NON estrarre modelli o texture da altri giochi o dalla serie TV.
Servono le DLL del gioco (cartella bin di Bannerlord 1.4.8) per compilare, e i test li fa l'utente sul suo PC (log di Crash Doctor). Più comodo con Remote Control dell'app desktop di Claude sulla cartella di Bannerlord.

## Stato dei lavori
- 3/12/2026 sera: comprata la Seafarer Edition (Bannerlord + War Sails, 64 €). Download di Bannerlord (ramo v1.4.8) e di ROT 8.1.2 lasciati andare di notte. Cartella download: D:\Bannerlord-Mod\Download (o altra lettera SSD).
- Prossimo passo: 1.4 della guida (verificare "v1.4.8" in basso nel launcher e War Sails tra i moduli), poi Passo 2 (librerie + ROT).

## Configurazione dell'utente
- Comprerà il DLC War Sails. Store: Steam. Scheda video: RTX 4080 Super. Processore: Intel i9-14900K. Installazione su SSD.
- SCELTA CONFERMATA: ROT 8.1.2 su Bannerlord 1.4.8 (ramo "v1.4.8" in Proprietà > Beta di Steam). Passare a 8.2 solo più avanti, con nuova campagna, quando le sub-mod saranno aggiornate.
- Stile di gioco scelto: personaggio da zero (ROT Start), con ROT Dragon Hatching installata per poter arrivare ai draghi più avanti nella partita. La tana richiede una CITTÀ della propria casata.
- Realismo massimo richiesto anche sulla successione: vuole poter continuare con un erede MINORENNE. Stato (3/12/2026): nel gioco base senza adulti in famiglia la partita finisce. A Life of Ice and Fire ha la reggenza per i bambini ma non dice se vale per il giocatore: da verificare in prova. Bellum Civile (10609, file 1.4.12 per 1.4.8) ha la reggenza giocabile per il giocatore, ma su 1.4.8 non ha un ponte per ROT funzionante (Bellum ROT Fixes 14499 esiste solo per 1.5.7 / ROT 8.2) e chiude con la pace le guerre di trama di ROT: NON usarla ora. Chancellery (14738) non risolve il caso del giocatore. Ripiego: tenere sempre un adulto di sangue nel clan (moglie, fratello) e passare al figlio a 18 anni con Player Switcher. Al passaggio a ROT 8.2 valutare Bellum Civile + Bellum ROT Fixes (reggenti per matrimonio, maggiore età impostabile a 16).
- i9-14900K: consigliato aggiornare il BIOS della scheda madre (microcodice Intel 0x12B o successivo) per evitare l'instabilità nota dei 13ª/14ª gen, che causa crash scambiabili per crash delle mod.
