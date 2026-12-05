# Idee prese da Throne and Liberty (studio del 3 dicembre 2026)

Throne and Liberty (TL) è il gioco online preferito dell'utente.

Fonti:
- pagina ufficiale "Gameplay" (playthroneandliberty.com), letta il 3/12/2026: armi, maestria, abitazioni, meteo, giorno e notte, trasformazioni, poteri dei boss, eventi dinamici, campi di battaglia;
- quello che so del gioco fino al 2025: tratti, rune, artefatti, collezione di oggetti, contratti, Amitoi, assedi.

Le novità del 2026 potrebbero mancare.

## Regola per l'adattamento
- Prendere da TL i **cicli che lo rendono coinvolgente**: obiettivi chiari, crescita costante, collezione, eventi a tempo, varietà di stili.
- **Lasciare** quello che è da MMORPG online: magia, monete e premi giornalieri, numeri che crescono all'infinito, giocatori contro giocatori.
- Tutto deve avere una spiegazione **dentro il mondo di Westeros**.

## Tabella di confronto

| In TL | Da noi (Westeros) | Fattibilità | Note |
|---|---|---|---|
| **Maestria dell'arma** (albero di nodi che cresce uccidendo nemici) | **Maestri d'armi e scuole di combattimento**: danza dell'acqua a Braavos, lancia dorniana, maestro d'armi del castello. Si studia con loro per sbloccare tecniche (bonus a un'arma) | Media (C#, pannello nostro) | Bannerlord ha già abilità per arma e talenti: noi aggiungiamo maestri e tecniche |
| **Potere dei boss sconfitti** (Guardian's Pledge) | **Trofei e soprannomi**: battere un cavaliere famoso dà la sua arma o il suo elmo e un soprannome ("Sterminatore di Re", "il Giovane Lupo") con piccoli bonus di fama e rispetto | Media | Molto da saga |
| **Gradi colorati degli oggetti** (comune → eroico) | Qualità del gioco (scadente → leggendario) con **cornici colorate** nell'inventario | Facile-media | Smithing Essentials lo fa già; Master Smith migliora la qualità |
| **Potenziamento +1…+N, tratti, risonanza** | **Segni dei fabbri**: un oggetto fatto da un maestro famoso ha un tratto (bilanciata, leggera, robusta) | Media | Niente numeri infiniti |
| **Rune e sinergie** | **Insieme della casata**: armatura, scudo e sopravveste con lo stemma della tua casata danno un bonus d'insieme (morale, riconoscimento dei tuoi vassalli) | Media (C#) | Al posto della magia, l'identità della casata |
| **Artefatti** | **Cimeli**: spade di acciaio di Valyria, corni antichi, corone, uova di drago. Unici, con nome e storia, si ereditano | Media | Già nel progetto Armeria |
| **Collezione di oggetti** (registri oggetti per bonus permanenti) | **Sala dei trofei** nel tuo castello: ogni cimelio o trofeo esposto dà un piccolo bonus permanente alla casata (prestigio, influenza) | Media (C# + menu) | Collezionare diventa un obiettivo a lungo termine |
| **Litografie** (pagine da raccogliere per creare oggetti) | **Libri e progetti**: tomi della Cittadella che danno esperienza nelle abilità; progetti dei maestri armaioli per forgiare pezzi speciali | Media | Tyrion insegna: leggere rende forti |
| **Meteo e giorno/notte che cambiano il combattimento** | Pioggia: archi meno efficaci, cavalleria rallentata nel fango. Notte: agguati e banditi più numerosi. **"L'inverno sta arrivando"**: un inverno di anni come evento del mondo (cibo, logoramento, Estranei più aggressivi) | Media-difficile | Il gioco base ha giorno, notte e stagioni sulla mappa; l'inverno lungo è il pezzo più "Westeros" |
| **Eventi dinamici a tempo** sulla mappa | **Eventi del mondo con conto alla rovescia**: tornei (il Torneo della Mano), scorrerie dei bruti e degli uomini di ferro, la Fratellanza senza Vessilli, i Guitti Sanguinari, epidemie, assemblee della Pietra del Re | Media (C#) | È la cura migliore contro la noia; si collega al Registro del Maestro |
| **Boss del mondo / Arciboss** | **Nemici leggendari** da cacciare: bande di fuorilegge famose, campioni come la Montagna, giganti e non-morti oltre la Barriera. Premio: trofei e fama | Media | Senza rompere la trama di ROT |
| **Contratti giornalieri e settimanali** | **Bacheca dei contratti** nelle taverne e **incarichi dei lord**, rinnovati ogni settimana | Media | Alimenta le missioni secondarie del Consigliere |
| **Codex** (diario della storia e del sapere) | **Cronache e enciclopedia** in italiano con la storia dei libri + diario della tua casata | Facile-media | Già nelle idee 6-8 |
| **Amitoi** (compagno mandato in spedizione) | **Incarichi ai compagni**: mandi un compagno o un agente in missione per giorni (spiare, commerciare, reclutare, cercare uova di drago) e torna con un risultato | Media (C#) | Dragon Hatching lo fa già per le uova: noi lo estendiamo |
| **Abitazione personalizzabile** | **La tua dimora**: nel tuo castello sblocchi e migliori stanze. Ognuna ha un effetto: Sala grande, Armeria, Biblioteca del maestro, Voliera dei corvi, Canile, Scuderia, Sala dei trofei, Tana del drago | Media (menu del gioco) | Diventa il "centro" che unisce tutti i nostri sistemi |
| **Indicatore di potenza** (combat power) | **Valore** del personaggio e del gruppo in un numero, utile per capire se una battaglia è alla tua portata | Facile-media | Facoltativo |
| **Interfaccia: tracciatore degli obiettivi e degli eventi** sullo schermo | **Riquadro obiettivi** sulla mappa: obiettivo attuale del Consigliere, contratti attivi, prossimo evento con il tempo che manca | Media (Gauntlet) | Molto utile per non perdersi |
| **Trasformazioni in animale** | Solo i metamorfi della saga (Bran, Varamyr). Non fattibile ora | Non realistica | ROT 8.2 aggiunge i metalupi: da rivedere più avanti |
| **Magia (bastoni, bacchette)** | No: Westeros è quasi senza magia | Esclusa | Restano draghi, altofuoco, vetro di drago |
| **Campi di battaglia contro altri giocatori, case d'asta, premi giornalieri** | No: gioco per un solo giocatore | Esclusa | Al massimo un mercante di rarità a Braavos con merce che cambia ogni settimana |

## Priorità proposte (miglior rapporto effetto/lavoro)
1. **Riquadro obiettivi + bacheca dei contratti.** Dà subito un filo e si appoggia al Consigliere.
2. **Eventi del mondo a tempo:** tornei, scorrerie, bande famose, insieme al Registro del Maestro.
3. **Trofei, soprannomi, cimeli e Sala dei trofei** (collezione).
4. **La tua dimora** con le stanze, il centro che unisce armeria, corvi, biblioteca e trofei.
5. **Insieme della casata** (bonus d'insieme) e segni dei fabbri.
6. **Incarichi ai compagni.**
7. **Maestri d'armi e scuole di combattimento.**
8. **Meteo che conta e inverno lungo** (il più difficile, il più spettacolare).

Tutto va nel modulo "ROT Personale". Si fa dopo che il gioco con le mod è stabile, un sistema alla volta, provato dall'utente.
