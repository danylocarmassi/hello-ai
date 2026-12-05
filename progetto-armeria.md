# Progetto "Armeria e Forgia" (bozza, 3 dicembre 2026)

Richiesta dell'utente: un sistema di crescita dell'equipaggiamento in stile MMORPG (esempio: Throne and Liberty). Comprende:
- fabbri e mercanti che migliorano armi, armature e accessori in cambio di materiali;
- livelli di materiale;
- equipaggiamento dell'esercito scelto e pagato dal giocatore;
- accessori con bonus in battaglia, nel mondo e nella storia.

Decisione di stile (da confermare con l'utente): **stesse meccaniche, ma vestite da Westeros**. I livelli "legno, bronzo, argento, oro, platino, diamante" diventano materiali e maestri della saga, e i bonus restano realistici, niente magia. Così il sistema non va contro la priorità n. 1, la fedeltà alla saga.

## Cosa c'è già nel gioco base
- **Forgia:** si costruiscono armi da parti (lama, guardia, impugnatura, pomo). I materiali si raffinano a livelli: ferro grezzo, ferro battuto, ferro, acciaio, acciaio fine, acciaio "Thamaskene", più legno e carbone. Solo armi, non armature.
- **Qualità degli oggetti:** ogni oggetto può essere scadente (arrugginito, incrinato...), normale, buono, magistrale o leggendario, con statistiche diverse. È già un sistema a livelli.
- **Stendardi da battaglia:** oggetti con effetti sulle truppe. È già un "accessorio con bonus".
- **Truppe:** si promuovono pagando, ma l'equipaggiamento di ogni tipo di truppa è fisso.

## Mod esistenti (verificate su Nexus il 3/12/2026)

| Mod | ID | File per 1.4.8 | Cosa fa | Note |
|---|---|---|---|---|
| ForgeMaster | 12928 | Sì: "v1.8.1 - Game v1.4.8" | Forgia di armature, scudi, archi, balestre, frecce, stendardi, anche oggetti di altre mod; qualità magistrale e leggendaria; fusione delle armature | La candidata principale per la forgia |
| Retinues | 8847 | Sì: v1.4.14.34 (Old files, "for Bannerlord v1.4 and v1.5") | Truppe personalizzate del clan e del regno: sblocchi l'equipaggiamento in battaglia, lo assegni, promuovi la scorta, dottrine con bonus | Il registro delle modifiche cita le "Household Troops" di ROT. La candidata per l'esercito |
| Master Smith | 11682 | Sì: file 1.3.0 "1.3.x, 1.4.x" (Old files) | Porti l'equipaggiamento dal Maestro Fabbro (CTRL+H dal fabbro) e lo fai salire a buono, magistrale o leggendario; prezzi settimanali, giorni di lavoro, ordine urgente, consegna automatica | La pagina dichiara: compatibile con **Realm of Thrones** disattivando "Use Specific Smith Cities" nelle impostazioni (MCM), così i maestri fabbri compaiono in tutte le città. Incompatibile con Enlistment (non in lista). Non serve adattarla |
| Smithing Essentials | 14782 | No: v4.2.0 per 1.5.7, "most likely compatible with 1.4.8 but not tested" | Armature, archi, scudi forgiabili, ricette da imparare smontando oggetti, qualità Mitica, legame con le abilità, modulo per Retinues | L'autore avverte possibili conflitti con overhaul/conversioni totali (ROT) e con mod che cambiano le statistiche degli oggetti (forse RBM). Adattarla noi: NO senza permesso (modifiche, modifiche con IA e versioni parallele richiedono il suo consenso). Strade: provarla così com'è su un salvataggio di prova, chiedere all'autore, oppure aspettare il passaggio a ROT 8.2 |

Regola: **una sola mod di forgia** alla volta (ForgeMaster OPPURE Smithing Essentials), perché si sovrappongono. Master Smith invece non forgia: migliora gli oggetti che hai, quindi può stare insieme a una delle due (da verificare in prova).

Scelta dell'utente (3/12/2026): ok la proposta. Combinazione da provare: **Master Smith + Retinues + ForgeMaster**. Se Smithing Essentials funziona su 1.4.8 con ROT in un salvataggio di prova, sostituisce ForgeMaster.

## Il nostro sistema (modulo "ROT Personale")

### 1. Gradi del metallo, alla maniera di Westeros
1. Ferro grezzo e cuoio: banditi, popolo libero, reclute.
2. Ferro: soldati comuni.
3. Acciaio: uomini d'armi e cavalieri.
4. Acciaio di castello: le forge delle grandi casate.
5. Acciaio dei maestri armaioli: Tobho Mott ad Approdo del Re, le forge di Qohor. Si ordina, costa caro e richiede tempo.
6. **Acciaio di Valyria:** non si forgia più. Si trova, si eredita, si conquista o si **riforgia** (come Ghiaccio, divisa in Giuramento e Lamento di Vedova). Ogni spada ha un nome e una storia.
- A parte: **vetro di drago** (ossidiana), fragile ma letale contro gli Estranei e i non-morti.

### 2. Fabbri come personaggi con un livello
- Ogni città ha un fabbro di un certo livello. I maestri famosi stanno solo in alcuni luoghi.
- Migliorare un oggetto richiede materiali, oro e **giorni di lavoro**: lo lasci e torni a prenderlo.
- Rapporto con il fabbro: più lavori gli dai, più sconti e accesso a lavori migliori.
- I lavori più alti richiedono il rango della casata. Esempio: riforgiare l'acciaio di Valyria solo da lord con una città.

### 3. Equipaggiamento dell'esercito
- Con Retinues: la tua **guardia della casata** con l'equipaggiamento che scegli e paghi, nei colori e con lo stemma della casata.
- Nostra aggiunta possibile: un'**armeria della casata** come edificio nel tuo castello. La migliori, sblocchi equipaggiamento migliore per le truppe e paghi il mantenimento.
- Con RBM la qualità conta davvero: una buona armatura ferma colpi che una scadente non ferma.

### 4. Accessori con bonus (realistici, niente magia)
I posti dell'equipaggiamento sono fissi: testa, mantello, corpo, guanti, gambe, cavallo, bardatura, 4 armi, stendardo. Aggiungerne di nuovi è molto difficile.

Soluzione:
- usare i posti esistenti, cioè mantello e stendardo;
- aggiungere **oggetti di rango** che danno bonus finché li hai con te.

Esempi:
- **Anello con sigillo della casata:** più peso nelle trattative e nelle lettere con i corvi.
- **Spilla della Mano del Re:** autorità sui lord del regno, solo se sei davvero la Mano.
- **Mantello bianco della Guardia Reale / nero dei Guardiani della Notte:** rispetto o paura, a seconda di chi incontri.
- **Corno da guerra della casata:** morale delle truppe in battaglia.
- **Simbolo della fede** (stella a sette punte, albero-diga, fuoco di R'hllor): rapporti migliori con chi ha la stessa fede.
- **Lettera di credito della Banca di Ferro:** prestiti più alti.

I bonus vanno su morale, persuasione, relazioni, velocità, reclutamento e prezzi, cioè numeri del gioco che si possono modificare in C#.

### 5. Legami con gli altri progetti
- Il **Consigliere** dà missioni legate alla forgia, per esempio "Ritrovare la spada di famiglia" o "Commissionare l'armatura per il torneo".
- La **gazzetta / Registro del Maestro** riporta le spade famose che cambiano mano.

## Rischi
- **Sbilanciamento:** con tutto leggendario il gioco diventa facile e meno realistico. Bonus piccoli, materiali rari, tempi lunghi.
- **Compatibilità con ROT:**
  - ROT ha i suoi oggetti e le sue culture;
  - le mod di forgia vanno provate su ROT prima di fidarsi;
  - Master Smith in particolare.
- **Non toccare i file delle altre mod:** le nostre aggiunte stanno nel nostro modulo.

## Fasi di lavoro
1. Provare ForgeMaster + Retinues su ROT, a gioco stabile.
2. Nostri gradi del metallo, fabbri e acciaio di Valyria (dati XML + C#).
3. Accessori e oggetti di rango con bonus (C#).
4. Armeria della casata (C# + interfaccia).
