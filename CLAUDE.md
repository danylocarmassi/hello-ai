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
- Su Steam la versione NORMALE di Bannerlord è la 1.4.8; la 1.5.x (ora 1.5.7) è un ramo BETA (Proprietà > Beta). Quindi ROT 8.2 richiede la beta, ROT 8.1.2 gira sulla versione normale.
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
- Italiano: il gioco base è già in italiano. Per le mod, tradurre i file XML in ModuleData/Languages con uno script, proteggendo i segnaposto tra graffe (es. {PLAYER.NAME}) e facendo backup. Da fare alla fine, quando la lista mod è stabile.

## Metodo di lavoro
Partire da un nucleo piccolo (ROT + librerie + una mod politica + combattimento), testare 2-3 ore, poi aggiungere una mod alla volta. Fare backup dei salvataggi prima di ogni aggiunta.

## Configurazione dell'utente
- Comprerà il DLC War Sails. Store: Steam. Scheda video: RTX 4080 Super. Processore: Intel i9-14900K. Installazione su SSD.
- SCELTA CONFERMATA: ROT 8.1.2 su Bannerlord 1.4.8 (ramo normale di Steam, nessuna beta). Passare a 8.2 solo più avanti, con nuova campagna, quando le sub-mod saranno aggiornate.
- Stile di gioco scelto: personaggio da zero (ROT Start), con ROT Dragon Hatching installata per poter arrivare ai draghi più avanti nella partita. La tana richiede una CITTÀ della propria casata.
- i9-14900K: consigliato aggiornare il BIOS della scheda madre (microcodice Intel 0x12B o successivo) per evitare l'instabilità nota dei 13ª/14ª gen, che causa crash scambiabili per crash delle mod.
