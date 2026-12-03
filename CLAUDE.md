# Progetto: Realm of Thrones moddato al massimo (Bannerlord, PC Windows)

Rispondi sempre in italiano.

## Obiettivo
Installare Mount & Blade II: Bannerlord con la mod Realm of Thrones (ROT) nella versione più aggiornata, più realistica e fedele possibile alla saga, con grafica migliorata e, alla fine, tutto tradotto in italiano.

## Priorità dell'utente (in ordine)
1. Fedeltà alla saga: ambientazioni, personaggi e casate uguali ai libri, eliminando ogni traccia di Calradia.
2. Trama e successione sensate: eredità secondo le leggi di Westeros, faide, conseguenze. Deve sembrare di stare nella saga.
3. Realismo e spettacolo: grafica, audio e combattimento devono far sembrare Bannerlord un altro gioco.
4. Non noioso: varietà di cose da fare anche a metà partita, non solo guerra continua.
Proposta di massima per pilastro in `piano-mod.md`.

## Fatti verificati (3 dicembre 2026, da ModDB)
- Ultima versione: **ROT 8.2**, uscita il 30/11/2026, 13,43 GB, per **Bannerlord 1.5.7 + DLC War Sails**. Novità: metalupi, 4 missioni (fuga di Tyrion), assedi/arene Meereen, Pyke, Torri Gemelle, truppe Beesbury, Swann, Ashford, Corbray.
- Versione precedente: ROT 8.1.2 per Bannerlord 1.4.8 + War Sails.
- Senza War Sails: ROT 7.1 per Bannerlord 1.3.15 (versione finale senza DLC).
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
- Grafica: DLSS nativo presente; ReShade per look cinematografico; ombre solo statiche per guadagnare FPS. "DLSS 5 For Bannerlord" non verificato: diffidare.
- Italiano: il gioco base è già in italiano. Per le mod, tradurre i file XML in ModuleData/Languages con uno script, proteggendo i segnaposto tra graffe (es. {PLAYER.NAME}) e facendo backup. Da fare alla fine, quando la lista mod è stabile.

## Metodo di lavoro
Partire da un nucleo piccolo (ROT + librerie + una mod politica + combattimento), testare 2-3 ore, poi aggiungere una mod alla volta. Fare backup dei salvataggi prima di ogni aggiunta.

## Da chiarire con l'utente
- Possiede il DLC War Sails?
- Store (Steam/Epic/Xbox), scheda video e processore.
- Percorso di installazione di Bannerlord.
