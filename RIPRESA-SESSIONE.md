# Ripresa del progetto: tutto quello che serve per continuare (aggiornato al 5/12/2026)

Documento di passaggio per una NUOVA sessione di Claude Code sul PC Windows dell'utente.
**Per la sessione che lo legge:** rispondi sempre in italiano. Leggi anche `CLAUDE.md` (note complete) e `guida-installazione.md` (lista mod e passi). Quando l'utente scrive "continuiamo", riparti dalla sezione 5.

---

## 1. Chi è l'utente e cosa vuole
- Vuole Mount & Blade II: Bannerlord + **Realm of Thrones (ROT)** reso il più fedele possibile ai **libri** delle Cronache del Ghiaccio e del Fuoco.
- Priorità in ordine:
  1. fedeltà alla saga, niente Calradia;
  2. trama e successione secondo le leggi di Westeros;
  3. realismo e spettacolo (grafica, audio, combattimento);
  4. un gioco non noioso.
- Alla fine **tutto in italiano**.
- Lungo termine: una sua **"versione 2.0"** personale, con un nostro modulo ("ROT Personale").
- Vuole essere guidato **passo passo**, con spiegazioni semplici.

## 2. Il PC
- Windows, Steam, **RTX 4080 Super**, **i9-14900K** (consigliato aggiornare il BIOS: microcodice Intel 0x12B o successivo).
- **Gioco:** `C:\Program Files (x86)\Steam\steamapps\common\Mount & Blade II Bannerlord`. Le mod vanno nella sua cartella `Modules`; per scriverci servono i diritti di amministratore.
- **Versioni confermate dal launcher (4/12):** Bannerlord **v1.4.8.119303** (ramo Steam "v1.4.8" in Proprietà → Beta) e **War Sails v1.2.8.119303**, attivo.
- Moduli ufficiali "Birth and Aging Options" e "Fast Mode": lasciarli **spenti**.
- **Download:** `C:\Bannerlord-Mod\Download\`:
  - `ROT_8.1.2`: zip da circa 13,3 GB, completo, scaricato da ModDB;
  - cartella `Mount & Blade II Bannerlord`: NON è quella usata da Steam. Capire cos'è prima di cancellarla.
- Nel launcher esiste già un salvataggio senza mod: non usarlo con le mod.

## 3. Decisioni prese (non rimetterle in discussione)
- **ROT 8.1.2 su Bannerlord 1.4.8 + War Sails.** Il passaggio a ROT 8.2 / 1.5.7 avverrà solo più avanti, con una nuova campagna.
- **Base politica e di trama:** A Life of Ice and Fire (ALOIAF). Niente Small Council, Dynasty & Succession, Bellum Civile, A Clash of Kings, Diplomacy.
- **Stile di gioco:**
  - personaggio da zero con **ROT Start**;
  - **ROT Dragon Hatching** per arrivare ai draghi (la tana richiede una città della casata);
  - **Player Switcher** facoltativo.
- **Successione con erede minorenne:** da verificare in prova se ALOIAF la gestisce per il giocatore. Ripiego: tenere sempre un adulto di sangue nel clan e passare al figlio a 18 anni.
- **Matrimoni realistici:** Houses And Heirs. Niente Marry Anyone o Dramalord.
- **DLSS 5:** rimandato a un rilascio ufficiale NVIDIA per le RTX 40.
- **Metodo:**
  - un nucleo piccolo, provato 2-3 ore;
  - poi una mod alla volta, con backup dei salvataggi;
  - campagne di prova finché la lista non è definitiva, poi la campagna "vera" da zero.

## 4. Lista mod (dettagli, versioni esatte e ordine in `guida-installazione.md`)
Attenzione: per 1.4.8 il file giusto è spesso negli **"Old files"** di Nexus. Le versioni più nuove sono per 1.5.7 e mandano il gioco in crash.

- **Fase 1, nucleo:**

  | Mod | Nexus | Versione |
  |---|---|---|
  | Harmony | 2006 | 2.4.2.248 |
  | ButterLib | 2018 | 2.12.0 |
  | UIExtenderEx | 2102 | 3.0.3 |
  | MCM | 612 | 5.13.1 |
  | ROT | ModDB | 8.1.2 |
  | A Life of Ice and Fire | 12373 | 1.0.0 |
  | RBM | 791 | 4.5.4 |
  | RBM WS | 791 | 1.2.8 |
  | Xorberax's Legacy | 3462 | 1.0.8.8 |
  | Dismemberment Plus | 2190 | 2.0.8.8 |
  | RoT Elephant Crash Fix | 12897 | file per 1.4.8 + ROT 8.1.2 |
  | Crash Doctor | 11132 | 2.2.0.4 |

- **Fase 2, trama:**
  - Consequences of Crime, Blood Debts & Faceless Men, And Now My Watch Begins;
  - ROT Start (file "for BL 1.4.8");
  - Historical Gender Inequality (facoltativa);
  - New Villages, Great Houses (per ultima), Houses And Heirs;
  - Bonds of Calradia (facoltativa, dopo);
  - ROT Dragon Hatching, Player Switcher 1.17.0.
- **Fase 3, spettacolo:**
  - Battle Atmosphere for ROT, Realistic Combat Sounds;
  - Raise Your Banner + Banner Fix, Raise Your Torch, Raise Your Patch Wights;
  - Perfect Fire Arrows, Immersive Battlefields;
  - RTS Camera, Fleets of Westeros;
  - Pyromancers Guild (facoltativa);
  - ReShade.
- **Facoltative, a gioco stabile:**
  - World Events Announcer (12730), notizie dal mondo;
  - AI Influence (9711), dialoghi con l'IA;
  - forgia ed esercito: **Master Smith** (11682, file 1.3.0; con ROT disattivare "Use Specific Smith Cities" in MCM) + **Retinues** (8847, v1.4.14.34) + **ForgeMaster** (12928, file "Game v1.4.8");
  - Smithing Essentials (14782) solo come prova, perché è per 1.5.7.

## 5. A che punto siamo e cosa fare adesso (Passo 2 della guida)
Già fatto: gioco e DLC installati e verificati, ROT 8.1.2 scaricata.

1. **Controlli iniziali:**
   - spazio libero su C: (servono 20-25 GB);
   - cos'è la cartella `C:\Bannerlord-Mod\Download\Mount & Blade II Bannerlord`: dimensione e contenuto. Chiedere prima di cancellare;
   - 7-Zip installato.
2. **ROT:**
   - estrarre lo zip con 7-Zip in una cartella separata, per esempio `C:\Bannerlord-Mod\Download\ROT_8.1.2_estratta`;
   - mostrare la struttura all'utente PRIMA di copiare in `Modules`.
3. **Librerie:**
   - l'utente le scarica da Nexus con il suo account ("Manual download") in `C:\Bannerlord-Mod\Download\Librerie`: Harmony, ButterLib, UIExtenderEx, MCM, Elephant Crash Fix, Crash Doctor;
   - poi si estraggono e si copiano in `Modules`;
   - ogni cartella deve avere `SubModule.xml` al primo livello, non due cartelle una dentro l'altra.
4. **Sblocco delle dll** (PowerShell come amministratore):
   `Get-ChildItem -Path "C:\Program Files (x86)\Steam\steamapps\common\Mount & Blade II Bannerlord\Modules" -Recurse -Filter *.dll | Unblock-File`
5. **Prova 1:** launcher con le 4 librerie in cima (Harmony, ButterLib, UIExtenderEx, MCM), avvio fino al menu principale.
6. **Prova 2:** aggiungere ROT + Elephant Crash Fix (subito dopo ROT-Core) + Crash Doctor (in fondo), nell'ordine della guida. Avviare una campagna di prova.
   - Controllare la versione di ROT-Core: probabilmente "8.1.8", il numero interno della 8.1.2.
   - Controllare se esiste un file italiano in `Modules\ROT-*\ModuleData\Languages`.
7. Poi il resto della Fase 1 (ALOIAF, RBM, Xorberax, Dismemberment), una mod alla volta, e la lista di verifiche in fondo alla guida.

**Regole per la sessione sul PC:**
- spiegare ogni comando prima di eseguirlo;
- chiedere conferma prima di cancellare o sovrascrivere;
- non modificare i file delle mod di altri autori;
- in caso di crash, leggere il log di Crash Doctor o i log in `%ProgramData%\Mount and Blade II Bannerlord\logs`.

## 6. Progetti futuri (dopo che il gioco è stabile)
Tutti dentro UN modulo nostro "ROT Personale", caricato per ultimo, con i sorgenti in questo repository. In ordine:
1. **Traduzione italiana** di tutte le mod, con un glossario dei nomi delle edizioni italiane e i segnaposto {...} protetti.
2. **Reggenza** per un erede minorenne (C#/Harmony), se ALOIAF non la fa.
3. **Il Consigliere** (`progetto-consigliere.md`): compagno che cambia con la partenza, trama a capitoli, missioni, crescita del personaggio.
4. **Armeria e Forgia** (`progetto-armeria.md`): gradi del metallo di Westeros, fabbri con un livello, acciaio di Valyria solo trovato o riforgiato, oggetti di rango con bonus, armeria della casata.
5. **Idee da Throne and Liberty**, il gioco preferito dell'utente (`idee-throne-and-liberty.md`):
   - riquadro obiettivi e bacheca dei contratti;
   - eventi del mondo a tempo;
   - trofei, soprannomi e Sala dei trofei;
   - la dimora con le stanze;
   - insieme della casata;
   - incarichi ai compagni;
   - maestri d'armi;
   - inverno lungo.
6. **Registro del Maestro e corvi** (gazzetta del mondo con notizie in ritardo), lettere con i corvi, pannello della successione e della casata.
7. **IA:** diagnosi dei crash, Cronache della casata, AI Influence con una "bibbia di Westeros" in italiano.
8. **Grafica:**
   - stemmi, volti e assegnazione dell'equipaggiamento: facili;
   - texture 2D;
   - armi 3D con Blender;
   - niente asset presi da altri giochi o dalla serie TV.

## 7. File del repository
- `CLAUDE.md`: note complete e stato dei lavori;
- `guida-installazione.md`: guida e lista mod verificate;
- `cosa-aspettarsi.md`: com'è il gioco con tutte le mod;
- `progetto-consigliere.md`, `progetto-armeria.md`, `idee-throne-and-liberty.md`: progetti futuri;
- `analisi-video-collier.md`, `piano-mod.md`: materiale iniziale, superato dalla guida.

## 8. Fine sessione
Prima di chiudere: aggiornare "Stato dei lavori" in `CLAUDE.md` e questo file, poi fare commit e push sul ramo `claude/new-session-6celus`.
