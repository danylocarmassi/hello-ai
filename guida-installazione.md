# Guida di installazione: ROT 8.1.2 su Bannerlord 1.4.8 (verificata su Nexus il 3/12/2026)

Link Nexus: `https://www.nexusmods.com/mountandblade2bannerlord/mods/<ID>?tab=files`
**Attenzione:** per molte mod il file per 1.4.x NON è quello principale, ma sta in fondo alla pagina in **"Old files"**. Prendere SEMPRE la versione indicata qui, non l'ultima: le ultime sono per 1.5.7 e manderebbero in crash il gioco.

## Fase 0 — Preparazione
1. Aggiornare il BIOS (microcodice Intel 0x12B o successivo) per il 14900K.
2. Steam: installare Bannerlord su SSD, poi Proprietà → Beta → scegliere **"v1.4.8"**. ATTENZIONE: dall'11/11/2026 la versione normale di Steam è la 1.5.7, che NON va bene per ROT 8.1.2. Controllare in basso nel launcher che la versione sia v1.4.8. Disattivare gli aggiornamenti automatici di Bannerlord (Proprietà → Aggiornamenti → "Aggiorna solo all'avvio"), così un aggiornamento non rompe le mod.
3. Installare War Sails e avviare il gioco una volta senza mod.
4. Account Nexus gratuito. Installazione manuale: estrarre con 7-Zip in `...\Mount & Blade II Bannerlord\Modules\`. Alla fine sbloccare le dll (PowerShell nella cartella Modules): `Get-ChildItem -Recurse *.dll | Unblock-File`

## Fase 1 — Nucleo (testare 2-3 ore in una campagna di PROVA)
| Mod | ID | Versione da scaricare | Note |
|---|---|---|---|
| Harmony | 2006 | 2.4.2.248 | Primo in assoluto nell'ordine |
| ButterLib | 2018 | 2.12.0 | Ha anche un report dei crash (sostituisce BetterExceptionWindow) |
| UIExtenderEx | 2102 | 3.0.3 | |
| Mod Configuration Menu (MCM) | 612 | 5.13.1 | |
| Realm of Thrones | ModDB | **8.1.2** | Su Nexus (2907) è negli Old files; ModDB: https://www.moddb.com/mods/realm-of-thrones/downloads/rot-812-for-bannerlord-warsails-148 |
| A Life of Ice and Fire | 12373 | 1.0.0 | Base politica e di trama. Sotto ROT. Tutto disattivabile da MCM. |
| RBM | 791 | **4.5.4** "for BL 1.4.8" + **RBM WS 1.2.8** (Old files) | |
| Xorberax's Legacy | 3462 | 1.0.8.8 "For V1.4.8" | Mosse finali |
| Dismemberment Plus | 2190 | 2.0.8.8 "for v1.4.8" | |
| RoT Elephant Crash Fix | 12897 | file per 1.4.8 + ROT 8.1.2 | Corregge il crash nelle battaglie con gli elefanti (Compagnia Dorata). Richiede Harmony. Subito dopo ROT-Core. Non scrive nei salvataggi |
| Crash Doctor | 11132 | **2.2.0.4** "1.4.x" | Quando il gioco va in crash indica la mod probabilmente colpevole (sostituisce BetterExceptionWindow). In FONDO all'ordine di caricamento |

## Fase 2 — Trama e saga (una alla volta, sempre in campagna di prova)
| Mod | ID | Versione | Note |
|---|---|---|---|
| Consequences of Crime | 12148 | 1.8.0 "1.4.X" | Crimini con testimoni, guardie, taglie, cacciatori di taglie, prigione giocabile, evasioni. Compatibile con ALOIAF (ne legge il rango) e con And Now My Watch Begins ("la Barriera invece della forca"). Richiede MCM e Harmony. Dopo ALOIAF e And Now My Watch Begins |
| Blood Debts & Faceless Men | 13340 | 1.0.1 | Fatta su una ROT "8.1.8" (probabile build Patreon): verificare sulla 8.1.2 pubblica |
| And Now My Watch Begins | 11899 | 1.0.1 | Stesso autore di ALOIAF, consigliata da lui |
| ROT Start | 14092 | file **"for BL 1.4.8"** (v5) | NON quello "BL1.5.7 ROT8.2" |
| Historical Gender Inequality | 7411 | 3.4.1 | Facoltativa (fedeltà ai libri). Compilata su 1.4.6: testare |
| New Villages for ROT | 7355 | 1.1.2 | Solo scene: rischio basso, si può togliere quando si vuole |
| Great Houses | 13129 | 1.0.0 | Da provare per ultima: nessuna dichiarazione su ALOIAF. Testata su 1.4.7 |
| Houses And Heirs | 13050 | 1.0.1 (versione di riferimento: 1.4.8) | Matrimoni combinati per figli, fratelli e vassalli; si possono chiedere eredi alle coppie. Non tocca successione e bastardi (restano ad A Life of Ice and Fire). Supporta l'italiano. Richiede MCM. Con ROT "non pienamente verificata": provarla subito combinando il matrimonio di un figlio |
| Bonds of Calradia | 13882 | 2.1.15 "For Bannerlord 1.4.8" | FACOLTATIVA, solo dopo aver provato Houses And Heirs: amanti, scandali, bastardi tra i nobili, faide e duelli per adulterio. Richiede Harmony e War Sails. Non testata su ROT: aggiungerla da sola, con backup |
| ROT Dragon Hatching | 13976 | 1.20.12 | **Scelta dall'utente.** Far schiudere e crescere draghi. Stesso autore di ROT Start; versione di Bannerlord non dichiarata (uscita prima di ROT 8.2, quindi probabilmente 1.4.8/ROT 8.1: dedotto). Beta pubblica: backup dei salvataggi. Richiede MCM, Harmony e il modulo ROT-Dragon |
| The Original Player Switcher | 2304 | **1.17.0** "Compiled with Bannerlord v1.4.8" (Old files) | Facoltativa: con il tasto Fine sulla mappa controlli qualsiasi eroe, per esempio Daenerys. ALOIAF è compatibile con i "character switcher" |

## Fase 3 — Spettacolo (grafica, audio, mare)
| Mod | ID | Versione | Note |
|---|---|---|---|
| Battle Atmosphere for ROT | 13192 | 1.5.0 | Voci per fazione. Si può togliere quando si vuole |
| Realistic Combat Sounds | 3765 | **3.9.10** "1.3 e 1.4 – WS" (Old files) | Suoni dei colpi |
| Raise Your Banner | 3253 | **17.0.8** (v1.4.x, Old files) | Richiede **Banner Fix** (4600): cercare la versione per 1.4.x |
| Raise Your Torch | 3289 | **7.3.6** (v1.4.x, Old files) | |
| Raise Your Patch ROT-Wights | 12546 | entrambi i file (Banner e Torch) | Gli Estranei non portano torce/stendardi |
| Perfect Fire Arrows | 3303 | **6.8.1** (v1.4.x, Old files) | |
| Immersive Battlefields | 4633 | **3.6.2** (v1.4.x, Old files) | |
| RTS Camera Universal | 11643 | 1.1.2.15 | In fondo all'ordine |
| Fleets of Westeros | 13815 | 1.1 "for 1.4.X" | Richiede War Sails. Ultima dell'ordine. Aggiungibile anche a campagna in corso |
| Pyromancers Guild | 12544 | v1 | Facoltativa: altofuoco molto potente |
| ReShade | reshade.me | ultima | Preset cinematografico da scegliere a parte |

## Escluse (per ora)
- **BetterExceptionWindow**: esiste solo per 1.3 e 1.5.7, non per 1.4.8. Al suo posto: Crash Doctor.
- **AI Influence** (9711): personaggi che parlano e decidono con un'intelligenza artificiale (dialoghi liberi scritti da te, diplomazia, eventi, memoria, voci). Verificato il 3/12/2026: la v7.1.3 (29/11/2026) "works for 1.4.x and 1.5.x", quindi gira anche su 1.4.8; A Life of Ice and Fire la consiglia. Richiede un servizio di IA: Player2 (modello gratuito, voci gratuite), OpenRouter o DeepSeek (a pagamento, con chiave), oppure un modello locale (Ollama/KoboldCpp) che occupa memoria video insieme al gioco. Il ponte per ROT esiste solo per 1.5.7 / ROT 8.2: su 8.1.2 la conoscenza di Westeros va scritta nel suo Content Editor. L'autore vieta di modificarne i file interni: personalizzazioni solo con il Content Editor o la sua API pubblica (AIInfluence.Modding.dll). Fase 4 facoltativa: da provare in una campagna di prova DOPO che le fasi 1-3 sono stabili.
- **World Events Announcer** (12730, v1.5.7.0 del 2/12/2026, "supported game versions: 1.5.7, 1.4.8, 1.4.7", richiede Harmony, MCM facoltativo): notizie stagionali dal mondo (morti, matrimoni, guerre...), ogni tipo attivabile o no. Alternativa più semplice: **World News** (13755, v1.0.0 per 1.4.8, senza librerie, 88 download, poco provata). Facoltative, da aggiungere a nucleo stabile; più avanti eventualmente sostituite dal nostro "Registro del Maestro" (vedi CLAUDE.md).
- **ForgeMaster** (12928, file "v1.8.1 - Game v1.4.8") e **Retinues** (8847, v1.4.14.34 negli Old files): forgia di armature e stendardi, e truppe della casata con equipaggiamento scelto da te. Facoltative, da provare a nucleo stabile. Dettagli e alternative in `progetto-armeria.md`.
- **Master Smith** (11682, file 1.3.0 "1.3.x, 1.4.x" negli Old files): migliora armi e armature dal Maestro Fabbro (CTRL+H dal fabbro). Con ROT: in MCM disattivare **"Use Specific Smith Cities"**. Facoltativa, insieme a ForgeMaster e Retinues.
- **Smithing Essentials** (14782): solo per 1.5.7, non testata su 1.4.8. Eventualmente da provare su un salvataggio di prova al posto di ForgeMaster.
- **Diplomacy** (832): ha un file per 1.4.8, ma rischia di disturbare le guerre di trama di ROT. Rimandata.
- **Distinguished Service** (nessun file 1.4.8, ultimo file messo in quarantena da Nexus), **Detailed Character Creation** (nessun file 1.4.8), **Realistic Bannerlord** (nessun file 1.4.8): scartate.
- **Improved Garrisons** (688, file 4.3.0.3 per 1.4.8 negli Old files): facoltativa da aggiungere a metà partita, quando si hanno feudi. Problema noto con ROT sul modello "Fanteria" (errore per riferimenti rotti negli XML di ROT): se dà errore, usare solo le altre funzioni.
- **Realistic Weather**: per 1.4.x restano solo file archiviati, non più supportati.
- **Hybrid Blocking**: file del 2022, nessuna versione dichiarata.
- **Daenerys Face**: non è un modulo, è un testo da applicare con Character Reload.
- **Small Council, Dynasty & Succession**: si sovrappongono ad A Life of Ice and Fire (concilio, successione). Dynasty & Succession richiede anche una nuova partita.
- **Family Lineage**: prima si chiamava "Families Expanded"; ALOIAF dice di poter essere incompatibile con "Family expanded". Da provare solo dopo, con cautela.
- **Marry Anyone, Dramalord**: vanno contro il realismo dei matrimoni combinati. **Romance Expanded** (dote, fidanzamento): bella idea ma ancora beta acerba, da rivalutare con ROT 8.2. **Arrange Marriage Rework**: fa le stesse cose di Houses And Heirs, non usarle insieme. **ROT Marriage Fix**: superata (era per ROT 6.2).
- **Westeros Houses**: nessuna versione dichiarata, file di maggio 2026 (era ROT 8.0). Da provare solo dopo.
- World State, Bellum Civile, A Clash of Kings: overhaul pesanti.

## Ordine di caricamento (bozza)
1. Harmony, ButterLib, UIExtenderEx, MCM
2. Native, SandBoxCore, Sandbox, CustomBattle, NavalDLC (War Sails)
3. RBM, RBM WS
4. ROT-Core, RoT Elephant Crash Fix, ROT-Content, ROT_Map (e gli altri moduli ROT nell'ordine indicato dalla ROT)
5. A Life of Ice and Fire, Blood Debts, And Now My Watch Begins, ROT Start, Historical Gender Inequality, Great Houses, New Villages
6. Battle Atmosphere, Realistic Combat Sounds, Banner Fix, Raise Your Banner, Raise Your Torch, Raise Your Patch Wights, Perfect Fire Arrows, Immersive Battlefields, Xorberax's Legacy, Dismemberment Plus, Pyromancers Guild
7. RTS Camera Universal
8. Fleets of Westeros
9. Crash Doctor (ultimissima)

Da ricontrollare: la posizione di RBM rispetto a ROT (seguire la pagina di RBM e di ROT). New Villages e Westeros Houses hanno l'ordine solo in un'immagine sulla loro pagina: guardarla.

## Regola d'oro
ALOIAF, Blood Debts, And Now My Watch Begins, ROT Start e Dynasty & Succession consigliano o richiedono una **nuova campagna**. Quindi: provare tutto con campagne di prova, e iniziare la campagna "vera" solo quando la lista è definitiva. Dopo, aggiungere solo mod che si possono togliere (audio, scene, Fleets of Westeros).

## Cose da verificare nella campagna di prova
Obiettivo: massimo realismo. Ogni punto va provato PRIMA di iniziare la campagna vera.

**Impostazioni di partenza (realismo massimo)**
- [ ] All'avvio della campagna: morte in battaglia ATTIVA per il giocatore.
- [ ] Opzioni di A Life of Ice and Fire in MCM: tutti i sistemi attivi (rango, pedaggi, successione, Banca di Ferro).
- [ ] Opzioni di ROT Dragon Hatching in MCM: tempi di cova e crescita lunghi, limite basso di draghi per l'IA.

**Successione ed eredi (priorità)**
- [ ] Con A Life of Ice and Fire, quando muore il personaggio del giocatore, la scelta dell'erede segue le leggi di Westeros (primogenito legittimo, bastardi esclusi)? Oppure resta la scelta libera tra gli adulti del gioco base?
- [ ] Se l'erede legittimo è MINORENNE: la partita continua (con un reggente) o finisce come nel gioco base? Nel gioco base finisce se in famiglia non c'è nessun adulto.
- [ ] Se finisce: nessuna mod la risolve in modo sicuro su 1.4.8 + ROT 8.1.2 (Bellum Civile ha la reggenza giocabile ma non ha un ponte per ROT su 1.4.8; Chancellery non vale per il giocatore). Ripiego: tenere sempre un adulto di sangue nel clan e passare al figlio a 18 anni con Player Switcher. Rivalutare Bellum Civile + Bellum ROT Fixes al passaggio a ROT 8.2.
- [ ] Come provarlo senza aspettare anni: in una partita di prova, fare un figlio e poi far morire il personaggio. Ad esempio in battaglia con la morte attiva, oppure con la console dei comandi se disponibile. Usare un salvataggio usa e getta.

**Famiglia**
- [ ] Erede femmina: se restano solo figlie, con A Life of Ice and Fire eredita la primogenita legittima (dopo i maschi). Verificare che si possa giocare con lei.
- [ ] Matrimonio della figlia CAPOFAMIGLIA: nel gioco base il coniuge di un capo clan entra nel clan del capo, quindi marito e figli dovrebbero restare nella casata. Verificare con tutte le mod attive.
- [ ] Matrimonio di una figlia NON capofamiglia (quando sei ancora vivo): nel gioco base di solito lei passa al clan del marito e la casata la perde. Verificare prima di combinare matrimoni.
- [ ] Historical Gender Inequality (se installata): in MCM attivare l'eccezione per le donne capo clan ("clan leader override"), altrimenti una figlia erede viene mandata a casa e non può guidare eserciti. Le donne incinte vengono SEMPRE mandate a casa: verificare cosa succede se è il personaggio del giocatore.
- [ ] ROT Start: creare una famiglia di partenza con almeno un fratello o una sorella adulti, come "assicurazione".
- [ ] Matrimonio e nascita dei figli funzionano con tutte le mod attive.

**Altre verifiche**
- [ ] Blood Debts e Dynasty & Succession citano una ROT "8.1.8". La patch degli elefanti dice "ROT 8.1.2 (ROT-Core v8.1.8)": probabilmente 8.1.8 è il numero interno di ROT-Core nella 8.1.2 pubblica (dedotto). Controllare la versione di ROT-Core nel launcher.
- [ ] Lingue: controllare se in `Modules/ROT-*/ModuleData/Languages` esiste una cartella o un file italiano.
- [ ] Draghi: spedizione in Valyria, costruzione della tana in una città, schiusa dell'uovo, poi salvare e ricaricare (il drago non deve sparire).
- [ ] Salvare e ricaricare dopo ogni mod aggiunta, e dopo almeno una battaglia, una città e un torneo.
