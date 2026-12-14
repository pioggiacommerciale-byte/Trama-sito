# Bacheca del team

Qui designer, sviluppatore e revisore si passano il lavoro. Ognuno la legge all'inizio del turno e la aggiorna alla fine. Il titolare può scriverci quando vuole: nuove migliorie, risposte, priorità.

## Settimana in corso

- Branch: `settimana/2026-51`, aperto **sopra** `settimana/2026-50` perché le pull request #1, #2, #3, #5, #6, #7 e #8 non sono ancora unite (su `main` mancherebbe tutto il lavoro delle settimane prima).
- Pull request: [#9](https://github.com/pioggiacommerciale-byte/trama-sito/pull/9) (in bozza). Contiene anche i commit di #1, #2, #3, #5, #6, #7 e #8: se il titolare le unisce prima, qui resta solo questa modifica.
- Stato: designer fatto (14/12). Tocca allo sviluppatore.
- Fatto dal designer (14/12): nessuna voce `[designer]` aperta nella lista, quindi ne ho proposta una, **dalle schede di Cosa realizziamo al modulo, con la scelta già segnata**. Prima le sei schede erano solo testo: chi si convinceva leggendo "Statuette" doveva scendere da solo fino ai Contatti e rifare la scelta a mano tra le pillole.
  - In `index.html`, in fondo a ogni scheda: un link `.service-go` verso `#contatti` con `data-tipo` (i valori delle caselle "tipo" del modulo). Testi: Chiedi una statuetta, Chiedi un quadro, Chiedi un vaso o una lampada, Chiedi bomboniere o segnaposti, Chiedi un gioco, Chiedi un pezzo unico (→ "Altro"). Nessun testo inventato: riprendono i nomi delle schede e delle pillole.
  - In `main.js`, prima degli errori del modulo: al clic segna le caselle giuste e manda l'evento `change`, così si aggiorna anche l'esempio in "La tua idea". Aggiunge, non toglie le scelte già fatte. Senza JavaScript il link porta comunque ai Contatti.
  - In `styles.css`: testo in `--ink` con sottolineatura leggera che si fa piena al passaggio o al tocco, solo sul testo e non sulla freccia; **niente bronzo** (resta a "Scrivici" e "Invia la richiesta"). Alto 44 px. La scheda ora ha le righe `auto auto 1fr auto`, così su computer i link della stessa riga stanno alla stessa altezza. La regola del testo grigio passa da `.service p:last-child` a `.service > p:not(.tag)` (il paragrafo non è più l'ultimo).
  - Movimento: la freccia avanza di 3 px in 0,18 s; con il movimento ridotto tutto fermo.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto, tocco e mouse: nessuno scorrimento orizzontale, link alti 44 px, scelta segnata giusta (anche due insieme), titolo dei Contatti mai sotto l'intestazione, nessun errore in console (caratteri di Google bloccati da qui).
- Lasciato allo sviluppatore:
  - provare con la tastiera (Invio sul link) e col lettore di schermo simulato: il nome del link deve essere solo "Chiedi una statuetta" (la freccia è nascosta), e arrivando al modulo la pillola deve risultare scelta;
  - valutare se, arrivati ai Contatti da uno di questi link, conviene portare il cursore sul campo Nome (io non l'ho fatto, per non far aprire la tastiera del telefono senza che uno lo chieda);
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Per il titolare: se preferisci le schede senza link, come prima, basta dirlo e si torna indietro.

## Settimana precedente (2026-50, pull request #8 in attesa del titolare)

- Branch: `settimana/2026-50`, aperto **sopra** `settimana/2026-49` perché le pull request #1, #2, #3, #5, #6 e #7 non sono ancora unite (su `main` mancherebbe tutto il lavoro delle settimane prima).
- Pull request: [#8](https://github.com/pioggiacommerciale-byte/trama-sito/pull/8) (pronta, in attesa del titolare). Contiene anche i commit di #1, #2, #3, #5, #6 e #7: se il titolare le unisce prima, qui resta solo il piè di pagina.
- Stato: designer (07/12), sviluppatore (09/12) e revisore (11/12) fatti. Settimana chiusa, pull request #8 pronta: tocca al titolare.
- Pull request #8 segnata **pronta** l'11/12.
- Fatto dal designer (07/12): nessuna voce `[designer]` aperta nella lista, quindi ne ho proposta una, **piè di pagina con la mappa del sito**. Prima la pagina finiva con la scritta grande e una riga sola: chi arriva in fondo (soprattutto su telefono, dopo un lungo scorrimento) non aveva un passo successivo se non risalire a cercare il menu.
  - In `index.html`, sotto la scritta "Trama": un `<nav aria-label="Sezioni, piè di pagina">` con le stesse sezioni del menu, più "Contatti" e "Torna all'inizio ↑" (porta a `#top`). Nessun testo nuovo inventato: solo i nomi delle sezioni già esistenti.
  - In `styles.css`: link in fila su computer con "Torna all'inizio" in mono a destra; su telefono (sotto 560 px) due colonne ordinate e il ritorno su una riga sua. Ogni link è alto 44 px per il dito. Colore `--ink-2` come il menu, sottolineatura che compare al passaggio o al tocco, nessun bronzo (sono indicazioni, non azioni). Una riga `--line` separa la mappa dalla riga finale.
  - Movimento: la sottolineatura sfuma in 0,18 s e la freccia sale di 2 px al passaggio del mouse; con il movimento ridotto tutto fermo.
  - Il menu che segna la sezione in cui ti trovi (`#menu a`) non tocca questi link: nessun `aria-current` nel piè di pagina.
  - Provato a 320, 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessuno scorrimento orizzontale, link tutti alti 44 px, "Torna all'inizio" riporta in cima, nessun errore in console (caratteri di Google bloccati da qui).
- Lasciato allo sviluppatore:
  - provare su telefono (tocco) i link del piè di pagina e "Torna all'inizio" con l'intestazione fissa: il titolo della sezione non deve finire sotto l'intestazione;
  - controllare la tastiera: ordine del Tab naturale dopo il modulo, focus visibile su ogni link;
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Per il titolare: se preferisci il piè di pagina di prima, più essenziale, basta dirlo e si torna indietro.
- Fatto dallo sviluppatore (09/12): solo prove, **nessuna modifica al sito**.
  - **Tocco e intestazione fissa**: telefono simulato (Pixel 7, iPhone SE, 400 × 740 con tocco vero) e 1280 px, chiaro e scuro, con e senza movimento ridotto. Toccato ogni link del piè di pagina partendo dal fondo: il titolo della sezione arriva sempre sotto l'intestazione (alta 65 px), a 172-174 px dall'alto su telefono e a 223-276 px su computer. "Torna all'inizio" riporta a 0 con il titolo d'apertura intero. Basta lo `scroll-padding-top` che c'era già su `html`.
  - **Tastiera**: dal bottone "Invia la richiesta" il Tab passa in ordine per le sette voci del piè di pagina (Cosa realizziamo … Torna all'inizio), poi esce dalla pagina. Su ogni link il contorno del focus è bronzo pieno da 2 px (come nel resto del sito) e il link scorre in vista. Dopo Invio su "Torna all'inizio" il Tab seguente va a "Raccontaci la tua idea", cioè riparte dall'apertura e non dal fondo.
  - **Misure**: link alti 44 px a ogni larghezza; a 320 e 360 px due colonne senza nomi tagliati e "Torna all'inizio" su una riga sua; nessuno scorrimento orizzontale da 320 a 1280 px; nessun errore in console (caratteri di Google bloccati da qui). Tra 561 e circa 700 px i link vanno a capo dopo "Il dettaglio": si legge bene, lasciato così.
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere le righe del piè di pagina in `index.html` e `styles.css` (nessun cambio dal 07/12); se possibile provare su un telefono vero il tocco su "Torna all'inizio" con la barra dell'indirizzo che compare e sparisce.
- Esito della revisione (11/12, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-49` (il resto era già rivisto in #1, #2, #3, #5, #6 e #7, nessun commit nuovo su quei branch); controllo veloce dell'intero confronto con `main` per indirizzi esterni e chiavi: solo i caratteri di Google, nessun segreto, nessun invio di dati. Le sette ancore esistono, i nomi sono identici al menu, nessun testo inventato, solo token (`--ink-2`, `--ink`, `--line`), niente bronzo tranne il contorno del focus come nel resto del sito. Provato a 320, 400, 700 e 1280 px, chiaro e scuro, con e senza movimento ridotto: link tutti alti 44 px e mai tagliati, contrasto 11,8:1 in chiaro e 12,8:1 in scuro, nessuno scorrimento orizzontale, nessun errore in console (con un server locale; caratteri di Google bloccati da qui). A 400 px toccando Catalogo e Contatti il titolo arriva a 173-174 px dall'alto, sotto l'intestazione; "Torna all'inizio" riporta a 0. Tab dopo "Invia la richiesta": le sette voci in ordine, contorno bronzo da 2 px su ognuna.
  - Unica correzione: tolta in `styles.css` una dichiarazione doppia (`text-decoration: none` subito sovrascritta da `text-decoration-line`). Nessun cambio visibile.
  - Ancora da fare a mano: "Torna all'inizio" su un telefono vero con la barra dell'indirizzo che compare e sparisce; dalle settimane prima, tablet vero in orizzontale, Domande su un iPhone vero, modulo con VoiceOver, menu su telefono vero e tempo al tocco di Voronoi e Organico.

## Settimana precedente (2026-49, pull request #7 in attesa del titolare)

- Branch: `settimana/2026-49`, aperto **sopra** `settimana/2026-48` perché le pull request #1, #2, #3, #5 e #6 non sono ancora unite.
- Pull request: [#7](https://github.com/pioggiacommerciale-byte/trama-sito/pull/7) (pronta, in attesa del titolare). Contiene anche i commit di #1, #2, #3, #5 e #6: se il titolare le unisce prima, qui restano solo le scelte senza bronzo e Il dettaglio senza salti.
- Stato: designer (30/11), sviluppatore (02/12) e revisore (04/12) fatti. Settimana chiusa, pull request #7 pronta: tocca al titolare.
- Pull request #7 segnata **pronta** il 04/12.
- Fatto dal designer (30/11): nessuna voce `[designer]` aperta nella lista, quindi ho preso la nota lasciata dal revisore il 30/10, **le scelte non usano più il bronzo**. `BRIEF.md` riserva il bronzo alle azioni principali e allo strato in stampa; le pillole scelte del modulo erano piene di bronzo proprio sopra "Invia la richiesta", e la miniatura della trama scelta aveva il bordo bronzo.
  - Pillola scelta (modulo): piena in `--ink` con testo `--bg`, cioè in negativo, col segno ✓ che c'era già. Contrasto circa 16:1 in chiaro e in scuro. Ora l'unico bronzo nel modulo è il bottone "Invia la richiesta".
  - Trama scelta (Il dettaglio): bordo pieno in `--ink` (doppio, come prima) e nome a peso 600, così la scelta si vede anche senza colore.
  - Solo due righe in `styles.css`, nessun testo cambiato, nessun colore nuovo (solo token). Il contorno del focus resta bronzo come nel resto del sito.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: colori giusti, nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
- Lasciato allo sviluppatore:
  - provare su telefono (tocco) che la pillola scelta e la miniatura si leggano bene, anche quando le trame si alternano da sole (il nome passa a peso 600: controllare che non faccia saltare la riga);
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Per il titolare: se preferisci il bronzo di prima sulle scelte, basta dirlo e si torna indietro (due righe).
- Fatto dallo sviluppatore (02/12): provate le scelte del designer su telefono simulato (Pixel 7 e iPhone SE, tocco vero) e a 320-1280 px; trovati e corretti **due salti** nella sezione Il dettaglio.
  - **Colori: a posto, nessuna modifica.** Pillola scelta toccata: contrasto 15,9:1 in chiaro e 15,7:1 in scuro. Trama scelta: nome 18:1 in chiaro, 14,6:1 in scuro, bordo `--ink` ben visibile. Il nome a peso 600 non fa saltare la riga: l'altezza delle miniature resta 242 px mentre le trame si alternano da sole.
  - **Nomi tagliati tra 861 e 940 px** (tablet in orizzontale, portatili piccoli): con testo e trama affiancati le sei miniature erano larghe 48-55 px e "Intreccio", "Diamanti", "Organico" finivano coi puntini (succedeva già prima, il peso 600 allargava un poco la fascia). Ora, quando la colonna è sotto i 480 px, le miniature vanno **tre per riga** come su telefono (regola `@container` su `.trame` in `styles.css`; i browser vecchi tengono il comportamento di prima). Provato da 320 a 1280 px: nessun nome tagliato.
  - **Miniature che saltavano su e giù ogni 6 secondi**: le descrizioni hanno lunghezze diverse (una o due righe, tre su iPhone SE), quindi a ogni cambio automatico le miniature sotto si spostavano di 21-44 px, anche sotto il dito. Ora `main.js` misura la descrizione più lunga su una copia nascosta (alla larghezza attuale, di nuovo se cambia la larghezza o arrivano i caratteri) e fissa l'altezza del riquadro: miniature ferme al pixel con tutte e sei le trame, a 400, 900 e 1280 px, su Pixel 7 e iPhone SE. Se JavaScript non parte non cambia nulla. Sotto le descrizioni corte resta un po' di spazio vuoto: è il prezzo per non saltare.
  - Provato a 400 px, Pixel 7, iPhone SE, 900 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere le tre righe nuove in `styles.css` (dopo `.tr-picker` a 560 px) e la funzione `holdInfo` in `main.js`; se possibile provare su un tablet vero in orizzontale (miniature tre per riga, nomi interi).
- Esito della revisione (04/12, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-48` (il resto era già rivisto in #1, #2, #3, #5 e #6, nessun commit nuovo su quei branch); controllo veloce dell'intero confronto con `main` per indirizzi esterni e chiavi: solo i caratteri di Google, nessun segreto. Solo token (`--ink`, `--bg`), nessun testo cambiato, il bronzo nel modulo resta solo su "Invia la richiesta". `holdInfo` corretta: la copia nascosta non ha `id` né `aria-live`, è `aria-hidden`, viene tolta subito (una sola didascalia nella pagina dopo ogni misura) e si rifà quando cambia la larghezza o arrivano i caratteri. Provato a 320, 400, 700, 861, 900, 940, 1000, 1030, 1100 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessun nome tagliato, miniature tre per riga da 861 a 1030 px (colonna sotto i 480 px) e sei per riga da 1100 px, miniature ferme al pixel scegliendo tutte e sei le trame, pillola scelta 15,9:1 in chiaro e 15,7:1 in scuro. Nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nessuna correzione al sito.
  - Ancora da fare a mano: tablet vero in orizzontale (miniature tre per riga); dalle settimane prima, Domande su un iPhone vero, modulo con VoiceOver, menu su telefono vero e tempo al tocco di Voronoi e Organico.

## Settimana precedente (2026-48, pull request #6 in attesa del titolare)

- Branch: `settimana/2026-48`, aperto **sopra** `settimana/2026-47` perché le pull request #1, #2, #3 e #5 non sono ancora unite.
- Pull request: [#6](https://github.com/pioggiacommerciale-byte/trama-sito/pull/6) (pronta, in attesa del titolare). Contiene anche i commit di #1, #2, #3 e #5: se il titolare le unisce prima, qui resta solo la modifica delle Domande.
- Stato: designer (23/11), sviluppatore (25/11) e revisore (27/11) fatti. Settimana chiusa, pull request #6 pronta: tocca al titolare.
- Pull request #6 segnata **pronta** il 27/11.
- Fatto dal designer (23/11): nessuna voce `[designer]` aperta nella lista, quindi ne ho proposta una, **le risposte delle Domande si aprono scorrendo**. Prima la risposta compariva di colpo e il resto della pagina saltava: era l'unico punto senza movimento morbido.
  - Solo CSS, in `styles.css` sezione "movimento": `::details-content` passa da altezza 0 ad `auto` (con `interpolate-size: allow-keywords` su `.faq`) in 0,32 s, con una sfumatura; la frase sale di 4 px. Anche la chiusura è animata.
  - Dentro `@supports selector(::details-content)` e dentro `prefers-reduced-motion: no-preference`: su Safari e Firefox che non lo supportano, e con il movimento ridotto, si apre subito come prima.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: altezza che cresce in più passaggi (69 → 171 → 196 px) in apertura e in chiusura, ferma col movimento ridotto, nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
- Lasciato allo sviluppatore:
  - controllare che la ricerca nella pagina (Ctrl+F / "Trova nella pagina") trovi ancora le parole dentro le risposte chiuse e le apra;
  - su telefono vero (o simulato) controllare che la pagina non salti mentre la risposta si apre vicino al fondo dello schermo;
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Fatto dallo sviluppatore (25/11): solo prove, **nessuna modifica al sito**.
  - **Ricerca nella pagina**: provata con la barra "Trova" vera di Chromium 153 (finestra aperta su schermo virtuale, Ctrl+F e parola digitata come da tastiera). Con "volentieri" si apre da sola la prima domanda, con "carbonio" la quarta; la parola trovata è dentro la risposta aperta e la pagina scorre fino a lei. Con "anteprima" il primo risultato è fuori dalle Domande e nessuna risposta si apre: giusto. La regola `::details-content` (altezza 0 da chiusa) non nasconde il testo alla ricerca.
  - **Pagina che non salta**: telefono simulato (400 × 740 e Pixel 7, tocco vero), domanda portata a 70 px dal fondo dello schermo, poi aperta e chiusa. La domanda resta ferma al pixel in tutti i 12 controlli durante l'apertura e la chiusura (prima e quinta domanda); la risposta cresce verso il basso (69 → 170 px) e si richiude. Sotto le Domande c'è ancora la sezione contatti, quindi chiudendo la pagina non si accorcia mai sotto lo schermo. Movimento ridotto: si apre e chiude subito, ferma.
  - Provato a 400 px e su Pixel 7, chiaro e scuro, con e senza movimento ridotto; ricerca a 1000 px: nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nota: vicino al fondo dello schermo la risposta si apre in parte sotto il bordo e va scorsa a mano. È il comportamento normale di `<details>`; non ho aggiunto uno scorrimento automatico per non muovere la pagina senza che lo chieda chi visita.
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere la regola del 23/11 in `styles.css` (nessun cambio da allora); se possibile provare su un iPhone vero che, senza animazione, le Domande si aprano subito come prima.
- Esito della revisione (27/11, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-47` (il resto era già rivisto in #1, #2, #3 e #5, nessun commit nuovo su quei branch); controllo veloce dell'intero confronto con `main` per indirizzi esterni e chiavi: solo i caratteri di Google, nessun segreto. Regola corretta: dentro `prefers-reduced-motion: no-preference` e `@supports selector(::details-content)`, nessun colore nuovo, nessun testo cambiato. Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: la risposta cresce in più passaggi (69 → 143 → 170 px a 400 px) e si richiude scorrendo; col movimento ridotto si apre e chiude subito. Nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Unica correzione: in `styles.css` il commento "la risposta sale di pochi pixel" era finito in fondo alla riga sbagliata; ora sta sopra la regola che descrive.
  - Ancora da fare a mano: provare le Domande su un iPhone vero (senza animazione devono aprirsi subito); dalle settimane prima, modulo con VoiceOver, menu su telefono vero e tempo al tocco di Voronoi e Organico.

## Settimana precedente (2026-47, pull request #5 in attesa del titolare)

- Branch: `settimana/2026-47`, aperto **sopra** `settimana/2026-46` perché le pull request #1, #2 e #3 non sono ancora unite.
- Pull request: [#5](https://github.com/pioggiacommerciale-byte/trama-sito/pull/5) (pronta, in attesa del titolare). Contiene anche i commit di #1, #2 e #3: se il titolare le unisce prima, qui resta solo il modulo.
- Stato: designer (16/11), sviluppatore (18/11) e revisore (20/11) fatti. Settimana chiusa, pull request #5 pronta: tocca al titolare.
- Pull request #5 segnata **pronta** il 20/11.
- Fatto dal designer (16/11): nessuna voce `[designer]` aperta nella lista, quindi ne ho proposta una, **il modulo spiega gli errori campo per campo**. Prima un campo sbagliato si riconosceva solo dal bordo rosso (solo colore, non basta per WCAG) e da un messaggio generico in fondo.
  - Sotto ogni campo obbligatorio un `<p class="field-err">` con una frase breve e un segno "!" a sinistra: nome vuoto, email vuota, email scritta male (frase diversa), idea vuota. Testi in `FIELD_ERR` in `main.js`.
  - Compare solo al primo invio; poi si aggiorna mentre scrivi (evento `input`) e sparisce quando il campo va bene. Il cursore va sul primo campo sbagliato; accanto al bottone "Mancano ancora due cose: le trovi segnate qui sopra."
  - Legata al campo con `aria-describedby`. Colore `--crit` (contrasto 5,4–6,1:1 in chiaro e scuro), bordo rosso un poco più marcato con un'ombra interna (nessun salto di impaginazione). Movimento ridotto: compare ferma; altrimenti sfuma in 0,25 s.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: frasi giuste, focus sul primo campo, nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
- Lasciato allo sviluppatore:
  - provare il modulo con un lettore di schermo (VoiceOver o TalkBack, se possibile simularlo): la frase deve essere letta entrando nel campo, e il messaggio accanto al bottone annunciato una volta sola;
  - su iPhone controllare che il bordo con l'ombra interna non si sommi male allo stile del focus;
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Fatto dallo sviluppatore (18/11):
  - **Lettore di schermo** (simulato leggendo l'albero di accessibilità di Chrome, niente VoiceOver vero da qui): entrando nel campo si sente nome, "non valido" e la frase giusta. Però la frase cominciava con "punto esclamativo", perché il segno "!" del CSS veniva letto. Ora il segno si vede ma non si legge (`content: "!" / ""`; i browser vecchi lo leggono ancora, nessun danno).
  - **Messaggio accanto al bottone**: ora si scrive 150 ms dopo aver portato il cursore sul campo sbagliato, così VoiceOver legge prima il campo e poi la frase, senza che una copra l'altra. Una sola scrittura per invio (controllato registrando ogni cambio della regione "status"). Prima restava "Mancano ancora tre cose" anche dopo averle sistemate: ora il conto si aggiorna quando esci da un campo (mai mentre scrivi, per non far parlare il lettore a ogni tasto) e la frase sparisce appena è tutto a posto.
  - **iPhone**: da qui non c'è Safari vero. Il bordo rosso con l'ombra interna sta dentro il campo e il contorno del focus (bronzo) fuori, a 1 px: non si sovrappongono. Per sicurezza tolto lo stile di sistema dei campi (`appearance: none` su `input` e `textarea` del modulo), che su iPhone aggiunge un'ombra interna sua in alto e si sarebbe sommata a quella dell'errore.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: frasi giuste, cursore sul primo campo sbagliato, nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere `sayMissing` e `countWrong` in `main.js` e le due righe nuove in `styles.css`; se possibile provare il modulo con VoiceOver su un iPhone vero (frase del campo, messaggio annunciato una volta, focus con bordo rosso).
- Esito della revisione (20/11, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-46` (il resto era già rivisto in #1, #2 e #3, nessun commit nuovo su quei branch); controllo veloce dell'intero confronto con `main` per indirizzi esterni e chiavi: solo i caratteri di Google, nessun segreto. Frasi in italiano semplice, nessun dato inventato; colori da token (`--crit`, `--surface`), segno "!" leggibile in chiaro e scuro e nascosto al lettore di schermo; `sayMissing` e `countWrong` corretti (al massimo tre campi, quindi "una/due/tre" basta; il timer si annulla a ogni nuova scrittura). Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: tre frasi giuste al primo invio, frase dell'email che passa a "Controlla l'email" se scritta male, cursore su Nome, conto accanto al bottone che scende 3 → 2 → 1 uscendo dai campi e sparisce quando è tutto a posto, poi il messaggio "non ancora collegato" come prima. Una sola scrittura della regione "status" per passaggio. Nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nessuna correzione al sito.
  - Ancora da fare a mano: provare il modulo con VoiceOver su un iPhone vero; dalle settimane prima, menu su telefono vero e tempo al tocco di Voronoi e Organico.
- Nota: c'è anche la pull request [#4](https://github.com/pioggiacommerciale-byte/trama-sito/pull/4) (11/11), aperta da un'altra sessione partendo da `main`, con la **prima foto vera** (Lampada Onda, foto orizzontale sotto il catalogo). Non l'ho toccata. Quando il titolare decide, la foto andrà portata nella cornice 3:4 del Catalogo (vedi `BRIEF.md`, "Foto dei lavori"): serve una versione verticale e i dati veri del pezzo.

## Settimana precedente (2026-46, pull request #3 in attesa del titolare)

- Branch: `settimana/2026-46`, aperto **sopra** `settimana/2026-45` perché le pull request #1 e #2 non sono ancora unite.
- Pull request: [#3](https://github.com/pioggiacommerciale-byte/trama-sito/pull/3) (pronta, in attesa del titolare). Contiene anche i commit di #1 e #2: se il titolare le unisce prima, qui restano solo le modifiche di questa settimana.
- Stato: designer (09/11), sviluppatore (11/11) e revisore (13/11) fatti. Settimana chiusa, pull request #3 pronta: tocca al titolare.
- Pull request #3 segnata **pronta** il 13/11.
- Fatto dal designer (09/11): nessuna voce `[designer]` aperta nella lista, quindi ne ho proposta una, **il menu segna la sezione in cui ti trovi**. La pagina è lunga e su telefono il menu è chiuso: ora si capisce dove sei.
  - Mentre scorri, il link della sezione sullo schermo (Cosa realizziamo, Come funziona, Catalogo, Domande) resta sottolineato e a colore pieno; nel pannello del telefono ha una tacca corta a sinistra. Nelle parti senza link (apertura, fascia, Il dettaglio, contatti) nessun link è segnato.
  - Niente bronzo: è un'indicazione, non un'azione (`BRIEF.md`). Colore `--ink`, quindi giusto in chiaro e scuro.
  - Per il lettore di schermo il link ha `aria-current="location"`. Conta la sezione che attraversa una linea a un terzo dello schermo (`IntersectionObserver`, nessun calcolo durante lo scorrimento). Non anima nulla, quindi vale uguale col movimento ridotto. Senza JavaScript il menu resta com'era.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto, passando per tutte le sezioni: link giusto in ognuna, nessuno scorrimento orizzontale, nessun errore in console (a parte i caratteri di Google, bloccati da qui).
- Lasciato allo sviluppatore:
  - controllare la soglia "un terzo dello schermo" su un telefono vero con la barra dell'indirizzo che compare e sparisce;
  - se ti sembra utile, aggiungere al menu anche "Il dettaglio" (`#firma`): ora è l'unica sezione grande senza link. Non l'ho fatto per non allungare il pannello su telefono senza sentire il titolare;
  - poi una miglioria `[sviluppatore]`, se ne compare una nella lista.
- Fatto dallo sviluppatore (11/11):
  - **Soglia "un terzo dello schermo" con la barra dell'indirizzo**: nessuna modifica necessaria. Simulata la barra che compare e sparisce (altezza della finestra che passa da 640 a 720 px e torna, a 400 px di larghezza) in 76 punti della pagina: in tutti e 228 i controlli il link segnato è quello della sezione che attraversa la linea a un terzo. `IntersectionObserver` ricalcola da solo quando cambia l'altezza, e la linea si sposta al massimo di una ventina di pixel: nessuno sfarfallio. Provati anche i tocchi sui link del menu: dopo il salto la sezione scelta è sempre quella segnata, anche Domande, che è corta e vicina al fondo. Da provare comunque su un telefono vero.
  - **"Il dettaglio" nel menu** (`#firma`), tra Catalogo e Domande, con lo stesso nome dell'occhiello della sezione come gli altri link. È la sezione delle trame, la nostra firma (`BRIEF.md`, punto 3), ed era l'unica grande senza link. Il pannello del telefono passa da quattro a cinque voci: arriva a 347 px dall'alto, quindi sta anche su uno schermo da 640 px. Su computer ci sta in una riga anche a 861 px (restano oltre 100 px di margine accanto al logo); senza JavaScript la riga di link scorre di lato come prima. Se il titolare preferisce il menu a quattro voci basta togliere la riga in `index.html`.
  - Provato a 400, 861 e 1280 px, chiaro e scuro, con e senza movimento ridotto, e senza JavaScript: scorrendo si segnano in ordine Cosa realizziamo, Come funziona, Catalogo, Il dettaglio, Domande; nessuno scorrimento orizzontale, nessun errore in console (servito in locale; i caratteri di Google sono bloccati da qui).
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere la riga nuova del menu in `index.html` e il commento aggiornato in `main.js`; provare il menu su un telefono vero (soglia con la barra dell'indirizzo, pannello a cinque voci).
- Esito della revisione (13/11, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-45` (il resto era già rivisto in #1 e #2, nessun commit nuovo su quei branch); controllo veloce dell'intero confronto con `main` per indirizzi esterni e chiavi: solo i caratteri di Google, nessun segreto. Riga nuova del menu e commento in `main.js` corretti; colori da token (`--ink`), niente bronzo, `aria-current` giusto. Provato a 400, 861 e 1280 px, chiaro e scuro, con e senza movimento ridotto: scorrendo si segnano in ordine Cosa realizziamo, Come funziona, Catalogo, Il dettaglio, Domande, e nessun link nell'apertura e nei contatti; menu su una riga a 861 px; pannello del telefono a cinque voci con la tacca; nessuno scorrimento orizzontale, nessun errore in console (caratteri di Google bloccati da qui).
  - Nessuna correzione al sito. Corretta solo la descrizione della pull request, che diceva ancora "Il dettaglio" senza link.
  - Ancora da fare a mano: provare il menu su un telefono vero (soglia con la barra dell'indirizzo); dalla #1, tempo al tocco di Voronoi e Organico e 3D su telefono vero.

## Settimana precedente (2026-45, pull request #2 in attesa del titolare)

- Branch: `settimana/2026-45`, aperto **sopra** `settimana/2026-44` perché la pull request #1 non è ancora unita (altrimenti avremmo rifatto da capo il lavoro della settimana scorsa).
- Pull request: [#2](https://github.com/pioggiacommerciale-byte/trama-sito/pull/2) (pronta, in attesa del titolare). Contiene anche i commit della #1: se il titolare unisce prima la #1, nella nuova restano solo le modifiche di questa settimana.
- Stato: designer (02/11), sviluppatore (04/11) e revisore (06/11) fatti. Settimana chiusa, pull request #2 pronta: tocca al titolare.
- Fatto dal designer (02/11): **spazio per le foto vere nel Catalogo**.
  - Ogni scheda ha una cornice 3:4 (`.fc-media`) con fondo `--stage` e angoli arrotondati: ci sta un disegno o una foto, stessa misura, nessun salto al caricamento.
  - Finché non c'è la foto vera, sui disegni c'è l'etichetta "disegno" (mono, piccola, in alto a sinistra); nel sottotitolo "quattro esempi di quello che stampiamo, per ora disegnati". Così nessuno scambia un disegno per un lavoro reale.
  - L'inclinazione al passaggio del mouse ora va sulla cornice intera (le variabili `--tilt-x/--tilt-y` stanno sulla `figure`), così etichetta e disegno si muovono insieme. Vale anche per le foto (solo sollevamento, niente rotazione dell'oggetto).
  - In `BRIEF.md` nuova sezione "Foto dei lavori": formato 1200 × 1600, peso, come scattare, didascalia con soli dati veri, testo alternativo. Esempio di codice pronto nel commento sopra il catalogo in `index.html`.
  - Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessuno scorrimento orizzontale, nessun errore in console (a parte i caratteri di Google, non raggiungibili da qui). Provata anche una foto finta inserita solo nel test: stessa altezza dei disegni.
- Lasciato allo sviluppatore:
  - quando arriveranno le foto: `srcset` con una versione da 600 × 800 per i telefoni;
  - controllare che con `loading="lazy"` la foto non sfarfalli durante la comparsa allo scorrimento;
  - poi la sua miglioria dalla lista.
- Fatto dallo sviluppatore (04/11):
  - **Foto pronte per i telefoni**: nell'esempio sopra il catalogo (`index.html`) ora ci sono `srcset` (600 e 1200 px di larghezza) e `sizes` (metà schermo meno il margine sotto i 980 px, 280 px su schermo largo). Su un telefono a 400 px e su computer il browser scarica la versione da 600 × 800, su tablet quella grande. In `BRIEF.md`, "Foto dei lavori": serve anche la copia `-600` (600 × 800, sotto gli 80 KB).
  - **Niente sfarfallio con `loading="lazy"`**: se la foto arriva mentre la scheda sta già comparendo, la cornice resta col suo fondo e la foto sfuma solo quando è caricata (classe `is-loaded` da `main.js`, attiva solo se nella pagina c'è almeno una foto). In caso di errore la foto si mostra comunque, così resta il testo alternativo. Senza JavaScript la foto si vede normalmente; con il movimento ridotto compare senza sfumare.
  - Provato con una foto finta inserita solo nel test, anche con caricamento rallentato di 2,5 s: a 400 px (densità 2) e 1280 px, chiaro e scuro, con e senza movimento ridotto. Nessuno scorrimento orizzontale, nessun errore in console (a parte i caratteri di Google, bloccati da qui), foto alta quanto i disegni.
  - Nessuna miglioria `[sviluppatore]` aperta nella lista: non ne ho presa un'altra.
- Lasciato al revisore: rileggere le righe nuove (esempio nel commento, regola CSS `[data-photos]`, blocco foto in `main.js`, riga in `BRIEF.md`).
- Esito della revisione (06/11, revisore): lette tutte le righe cambiate rispetto a `settimana/2026-44` (il resto era già rivisto nella #1, nessun commit nuovo lì). Testi e regole per le foto chiari, nessun dato inventato (la didascalia "PETG · 180 mm · trama Diamanti" è solo nell'esempio del commento), token, contrasto e sicurezza a posto. Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessuno scorrimento orizzontale, nessun errore in console (a parte i caratteri di Google, bloccati da qui). Provata una foto finta solo nel test, con caricamento rallentato: a 400 px (densità 2) e a 1280 px scarica la `-600`, a 800 px (densità 2) quella grande; foto alta quanto i disegni, compare solo a caricamento finito.
  - Corretto: l'etichetta "disegno" prendeva dimensione e colore delle didascalie (12,5 px, `--ink-3`) invece dei suoi 11 px in `--ink-2`, perché la regola `.form-card .mono` vinceva. Ora quella regola vale solo dentro la didascalia (`.form-card figcaption .mono`).
  - Ancora da fare a mano (dalla #1): tempo al tocco di Voronoi e Organico e 3D su un telefono vero.

## Settimana precedente (2026-44, pull request #1 in attesa del titolare)

- Branch: `settimana/2026-44`
- Pull request: [#1](https://github.com/pioggiacommerciale-byte/trama-sito/pull/1) (pronta, in attesa del titolare)
- Stato: revisione finita (30/10, mattina), comprese le aggiunte del 29/10. Settimana chiusa: tocca al titolare approvare e unire.
- Fatto dal designer (28/10, sera):
  - **Texture di filamento** sullo sfondo: strati da 4 px che ondeggiano e invertono la fase ogni quattro, come la trama dei vasi (`assets/filo.svg`, usata come maschera). Colore dal token `--texture` (chiaro e scuro), sfuma verso il basso a sinistra, è fissa e non si anima. Il `body` ora è trasparente e le fasce `.alt` lasciano trasparire appena la texture.
  - **Vaso 3D in apertura**, in WebGL scritto a mano (circa 300 righe in `main.js`, nessuna libreria). Stessa forma e stessa texture "trama" del disegno 2D, 150 strati con solco e cresta. Si stampa strato per strato con lo strato in corso in bronzo, poi ruota piano, guarda verso il mouse e si gira trascinando col dito (scorrimento verticale della pagina invariato). "Ristampa" funziona ancora. Movimento ridotto: vaso intero e fermo. Senza WebGL (o se la scheda grafica si ferma) torna il disegno 2D di prima.
  - **Perché niente three.js**: il titolare l'aveva autorizzato, ma pesa circa 600 KB e da questa sessione cdnjs non era raggiungibile, quindi non potevo provarlo né calcolarne l'impronta (SRI). Con WebGL diretto il vaso pesa pochi KB, si prova qui ed è più leggero sui telefoni. Se il titolare preferisce comunque three.js si può passare dopo.
- Secondo turno del designer (28/10, fuori programma): la voce del 3D era già fatta, quindi ho preso la successiva, **menu su telefono**. Sotto gli 860 px c'è un bottone "Menu" (due linee che diventano una croce) che apre un pannello con i quattro link, grandi e facili da toccare. Si chiude toccando un link, con Esc o toccando fuori; `aria-expanded` aggiornato, il focus torna al bottone. Senza JavaScript i link restano visibili in una riga sotto il logo. Movimento ridotto: si apre senza animazione.
- Richiesta del titolare (28/10): alcuni testi erano troppo chiari. Scuriti i grigi dei testi secondari (`--ink-2`, `--ink-3`, `--inv-fg-2`; nel tema scuro schiariti) e attenuata un poco la texture. Ora tutti i testi secondari superano il contrasto AA (almeno 4,5:1) su sfondo, fasce alterne e riquadri: prima `--ink-3` nel tema chiaro era tra 3,5 e 3,9.
- Seconda richiesta del titolare (28/10): i testi secondari erano ancora troppo chiari. Ora sono quasi neri nel tema chiaro (`--ink-2` #283035, `--ink-3` #343D43, contrasto tra 8,8 e 11,8:1) e quasi bianchi nel tema scuro (#D0D7DB, #BCC5CB). Etichette in mono e didascalie delle forme a peso 500. La gerarchia ora la fanno dimensione e carattere più che il grigio: non schiarirli di nuovo senza chiedere al titolare.
- Terza segnalazione del titolare (foto da iPhone, tema scuro): il problema vero non erano i grigi ma lo **sfondo**. Avevo reso trasparente il `body` per la texture; l'anteprima (e qualunque pagina ospite) toglie il fondo di `html`, così in tema scuro i testi chiari finivano su fondo bianco. Corretto: fondo `var(--bg)` anche sul `body`, con `isolation: isolate` perché la texture resti sopra al fondo e sotto ai contenuti. Provato simulando l'ospite (fondo di html forzato a bianco): chiaro e scuro corretti.
- Lasciato allo sviluppatore (fatto, vedi sotto):
  - prestazioni del 3D (già fatti: meno dettaglio e densità 1,5 sotto i 600 px, pausa quando il vaso è fuori schermo): manca il ripiego al 2D su telefoni lenti; da provare su un telefono vero;
  - profondità leggera nel resto della pagina (vedi lista);
  - su 400 px la riga "900 strati · 180 mm · modalità vaso" va a capo sotto il vaso: c'era già prima, da sistemare se lo ritieni utile.
- Fatto dallo sviluppatore (28/10, notte):
  - **Ripiego al 2D su telefoni lenti**: il vaso 3D misura i suoi primi fotogrammi (saltando l'avvio e le pause); se la mediana supera 45 ms (sotto i 22 fotogrammi al secondo) torna al disegno 2D, una volta sola, e libera la scheda grafica. Con risparmio dati attivo, 2 GB di memoria o meno, o telefono a 2 core il 3D non parte proprio. Provato qui simulando un telefono lento: torna al 2D senza errori; a velocità normale resta in 3D.
  - **Profondità leggera** (solo con movimento non ridotto, e solo nei browser che legano le animazioni allo scorrimento: Chrome, Edge, Safari recenti; altrove tutto resta fermo): la texture di filamento scorre molto più piano della pagina (160 px su tutta la pagina); in apertura il testo esce un po' più in fretta e il vaso un po' più piano; titolo della fascia scura e primo piano della trama scartano di ±12 px; la scritta "Trama" in fondo sale mentre entra. Usa la proprietà `translate`, quindi non si somma con la comparsa delle sezioni.
  - **Schede delle forme** che si inclinano verso il mouse (massimo 5 gradi, con un'ombra leggera), solo con mouse e movimento non ridotto.
  - **Riga dei dati sotto il vaso** su 400 px: resta su una riga accanto a "Ristampa" (margini più stretti sotto i 480 px, al limite si taglia con i puntini invece di andare a capo).
  - Miglioria dalla lista: **dati strutturati** per Google (solo nome e descrizione, nessun contatto).
  - Nota per il designer: la texture ora si muove (piano) con lo scorrimento; era indicata come fissa. Se preferisci fissa basta togliere la regola `.filo` nel blocco "profondità leggera" di `styles.css`.
- Lasciato al revisore: provare su un telefono vero il 3D e il ripiego; da questa sessione i caratteri di Google non si caricano, quindi le misure della riga dei dati sono state fatte con i caratteri di riserva.
- Esito della revisione (28/10, sera): lette tutte le righe cambiate rispetto a `main`. Marchio, testi, token, contrasto, movimento ridotto, sicurezza: a posto. Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto, menu (apertura, Esc, focus), comparsa allo scorrimento, 3D su schermo piccolo: nessun errore in console, nessuno scorrimento orizzontale.
  - Corretto un dettaglio: il menu su telefono usava `addEventListener` sulla media query senza controllo; sui Safari vecchi (iOS 13 e prima) avrebbe fermato lo script (modulo contatti compreso). Ora c'è il controllo, come per le altre media query.
  - Turno fuori programma (richiesta del titolare): riprovati i ripieghi a 400 px. Senza WebGL, con WebGL che dà errore, con la scheda grafica che si ferma e con risparmio dati: torna il disegno 2D, senza errori. Telefono lento simulato (fotogrammi da 66-110 ms): torna al 2D dopo circa 4-7 secondi, poi gira fluido. Movimento ridotto: vaso 3D intero e fermo, profondità e texture ferme, menu senza animazione.
  - Terza verifica (28/10, sera, revisore): riletti i commit dello sviluppatore e del designer, riprovati ripiego al 2D (fotogrammi lenti, 2 GB di memoria, risparmio dati), schede inclinabili, riga dei dati a 400 px su una riga, dati strutturati, sfondo del body in chiaro e scuro. Corretto un dettaglio: nel tema scuro l'ombra delle schede delle forme (e del pannello del menu) usava il colore del testo, quindi diventava un alone chiaro. Ora usa il nuovo token `--shadow` (scuro in entrambi i temi).
  - Ancora da fare a mano: provare il 3D e il ripiego su un iPhone vero e su un Android economico (da qui non c'è un telefono vero, e i caratteri di Google non si caricano).
- Richiesta del titolare (29/10), fatta in chat da Claude (coordinatore), sullo stesso branch:
  - **Modulo contatti**: al posto del menu a tendina, bottoni a pillola con scelta multipla: Statuetta, Quadro, Vaso, Lampada, Segnaposto, Bomboniera, Gioco, Altro. L'esempio nel campo "La tua idea" cambia con l'oggetto scelto. Nella mail l'oggetto diventa "Richiesta dal sito: Bomboniera, Segnaposto".
  - **Catalogo** (ex Forme, ora `#catalogo`): non più quattro vasi ma un esempio per tipo: vaso, statuetta, lampada (accesa, con luce calda tra gli strati), bomboniera (più piccola). Disegnati con lo stesso `drawVase`: per forme non da vaso c'è `r(th, t, i, a)` in `STYLES`, più `h` e `glow`.
  - **Testi verso la varietà**: apertura, descrizioni per Google e per la condivisione, "Cosa realizziamo" con sei voci (Statuette, Quadri, Vasi e lampade, Bomboniere e segnaposti, Giochi, Pezzi unici, tre colonne su schermo largo), domanda sulle serie, `BRIEF.md`.
  - Per il revisore: controllare i nuovi testi di Quadri e Giochi (descrizioni generiche, nessun dato inventato) e la scelta multipla con tastiera e lettore di schermo.
- Seconda richiesta del titolare (29/10), fatta in chat da Claude (coordinatore):
  - **Le trame** nella sezione “Il dettaglio”: al posto delle onde animate, le sei trame di Trama G-code Studio (Intreccio, Diamanti, Voronoi, Organico, Squame, Pelliccia), calcolate con le stesse formule dello strumento (rumore, celle, onde copiati dal suo motore). Parete srotolata con proporzioni vere: raggio 40 mm, strati da 0,2 mm, 3 px per strato.
  - **Animazione nuova**: il riquadro stampa la trama scelta dal basso verso l'alto, con l'ugello che corre, la linea bronzo dello strato in corso e gli ultimi strati ancora caldi; sopra, in trasparenza, la trama che sta per nascere. Sei miniature per scegliere; se nessuno sceglie, le trame si alternano da sole (pausa 3,4 s). Movimento ridotto: trama intera e ferma, niente alternanza.
  - Calcolo di una trama a grandezza piena: 60-130 ms su computer; la successiva si prepara durante la pausa. Per il revisore: provare su un telefono vero il tempo al tocco di Voronoi e Organico (le più pesanti).
- Revisione delle aggiunte del 29/10 (30/10, mattina, revisore): lette tutte le righe nuove (modulo, catalogo, testi, le trame). Testi di Quadri e Giochi generici, nessun dato inventato; marchio, token e contrasto a posto. Provato a 400 e 1280 px, chiaro e scuro, con e senza movimento ridotto: nessun errore in console, nessuno scorrimento orizzontale; scelta multipla del modulo usabile da tastiera (caselle vere dentro un gruppo con titolo), oggetto della mail corretto.
  - Corretto: il nome e la descrizione della trama erano annunciati dal lettore di schermo a ogni cambio automatico (ogni 6 secondi circa); ora solo quando chi visita sceglie una trama.
  - Corretto: le trame venivano ricalcolate a ogni "resize", che sui telefoni arriva di continuo con la barra dell'indirizzo; ora solo se cambiano tema o larghezza.
  - Corretto: le miniature delle trame restavano sollevate dopo il tocco su telefono (effetto al passaggio ora solo con il mouse).
  - Corretto: l'esempio "texture a onde" nel modulo (le onde non sono più nel sito) ora dice "trama a diamanti".
  - Nota per il designer, non bloccante: le pillole scelte del modulo e la miniatura scelta usano il bronzo; il `BRIEF.md` lo riserva ad azioni principali e strato in stampa. Qui segna una scelta e si legge bene: lasciato così, da confermare.
  - Ancora da fare a mano: tempo al tocco di Voronoi e Organico su un telefono vero.

## Lista migliorie

Una riga per miglioria, la prima in alto è la più importante. Tra parentesi quadre il ruolo che la prende.

- [x] [designer] **Nuova priorità del titolare (28/10, sera)**: sito più futuristico e minimale, più accattivante ma sempre professionale.
  - Sfondo con la texture di un filamento: **il titolare lascia la scelta al designer** (che filamento, quanto visibile). Deve restare discreta, dietro ai contenuti, leggibile in chiaro e scuro.
  - **Vaso 3D vero in apertura** che ruota e segue il mouse o il dito. Il titolare **autorizza una libreria 3D** (per esempio three.js da cdnjs, versione fissa): è l'unica eccezione alla regola "niente librerie".
  - Restano fissi: nome, logo, caratteri, accento bronzo, testi. Movimento ridotto: tutto fermo e visibile.
  - Fatto: texture di filamento e vaso 3D in WebGL senza librerie (vedi "Settimana in corso").
- [x] [sviluppatore] **Stessa richiesta, seconda parte**: profondità leggera nel resto della pagina (livelli che scorrono a velocità diverse, schede che si inclinano un poco al passaggio). Poi prestazioni del 3D su telefono: meno dettaglio su schermi piccoli, pausa quando il vaso è fuori schermo, ripiego statico se WebGL non c'è o il telefono è lento.
- [x] [designer] **Priorità del titolare (28/10)**: animazioni mentre si scorre la pagina. Le sezioni devono comparire e sfumare con effetti di transizione curati; bottoni e link cliccabili con un effetto al passaggio del mouse (e al tocco su telefono). Obiettivo: un sito dall'aspetto professionale, non vistoso. Partire da ciò che esiste in `assets/styles.css` (sezione "movimento") e rispettare il movimento ridotto.
- [x] [designer] Menu su telefono: sotto gli 860 px i link alle sezioni spariscono. Proporre un menu compatto. Fatto: bottone "Menu" con pannello (vedi "Settimana in corso").
- [x] [sviluppatore] Favicon con la T di Trama e meta tag per la condivisione (Open Graph). Mancano `og:url` e `og:image`, in attesa del dominio.
- [x] [designer] Sezione Forme (ora Catalogo): preparare lo spazio per le foto vere (formato, didascalie), senza inventare foto. Fatto il 02/11: cornice 3:4, etichetta "disegno", regole in `BRIEF.md`.
- [x] [sviluppatore] Dati strutturati di base per Google: solo nome e descrizione, niente indirizzi o telefoni finché il titolare non li conferma. Fatto (JSON-LD in `index.html`); `url` si aggiunge col dominio.
- [x] [designer] Menu che segna la sezione in cui ti trovi (proposta del designer, 09/11): link sottolineato mentre scorri, tacca nel pannello del telefono, `aria-current`. Fatto (vedi "Settimana in corso"); l'11/11 lo sviluppatore ha aggiunto al menu "Il dettaglio".
- [x] [designer] Modulo con errori spiegati campo per campo (proposta del designer, 16/11): frase sotto il campo, segno "!", `aria-describedby`, aggiornamento mentre scrivi. Fatto dal designer; il 18/11 lo sviluppatore l'ha provato col lettore di schermo simulato e rifinito (vedi "Settimana in corso"). Rivisto il 20/11.
- [x] [designer] Domande che si aprono scorrendo (proposta del designer, 23/11): apertura e chiusura morbide della risposta, solo CSS, ferme col movimento ridotto. Fatto dal designer; il 25/11 lo sviluppatore ha provato ricerca nella pagina e telefono, nessuna modifica. Rivisto il 27/11.
- [x] [designer] Scelte senza bronzo (dalla nota del revisore del 30/10): pillole scelte del modulo in negativo `--ink`, miniatura della trama scelta con bordo `--ink`. Il bronzo resta ad azioni principali e strato in stampa. Fatto dal designer il 30/11. Rivisto il 04/12.
- [x] [sviluppatore] Il dettaglio senza salti (dalle prove del 02/12): miniature tre per riga quando la colonna è stretta, così i nomi non si tagliano; altezza della descrizione fissa, così le miniature non si spostano a ogni cambio di trama. Fatto il 02/12. Rivisto il 04/12.
- [x] [designer] Piè di pagina con la mappa del sito (proposta del designer, 07/12): sezioni del menu, Contatti e "Torna all'inizio" a fine pagina, due colonne su telefono, link alti 44 px, niente bronzo. Fatto dal designer il 07/12; provato dallo sviluppatore il 09/12 (tocco, intestazione fissa, tastiera), nessuna modifica. Rivisto l'11/12.
- [x] [designer] Dalle schede di Cosa realizziamo al modulo (proposta del designer, 14/12): link "Chiedi una statuetta →" in fondo a ogni scheda, porta ai Contatti con la pillola giusta già scelta; niente bronzo, alto 44 px. Fatto dal designer il 14/12, tocca allo sviluppatore provarlo.
- [x] [revisore] Controllo completo di contrasto e testi del sito attuale. Fatto nella revisione del 28/10 sera: testi secondari tutti sopra 4,5:1, testi in italiano corretti.

## Domande per il titolare

- Quali contatti mostrare: email, WhatsApp, Instagram? (vedi `BRIEF.md`)
- Foto dei lavori veri per il Catalogo: ne avete già? Basta una per tipo (vaso, statuetta, lampada, bomboniera), verticale, con materiale e misure del pezzo. Regole in `BRIEF.md`, "Foto dei lavori".
- Lampada Onda (pull request #4): materiale, misure e strati del pezzo, per la didascalia. E se possibile una foto verticale (1200 × 1600) per la cornice del Catalogo.
- Per l'anteprima quando il sito viene condiviso (WhatsApp, social): qual è il dominio del sito, e c'è una foto di un lavoro vero da usare come immagine?

## Registro

- 2026-10-28 · setup · Prima versione del sito e ruoli del team (designer, sviluppatore, revisore).
- 2026-10-28 · designer · Animazioni allo scorrimento e effetti al passaggio/tocco su bottoni e link (branch settimana/2026-44, PR in bozza).
- 2026-10-28 · sviluppatore · Corretta la dissolvenza in uscita al caricamento, titolo d'apertura visibile da subito (LCP), favicon e meta Open Graph.
- 2026-10-28 · revisore · Revisione della settimana 2026-44: tutto a posto, nessuna correzione necessaria, pull request #1 segnata pronta.
- 2026-10-28 · titolare · Nuova richiesta: sito più futuristico e minimale, sfondo con texture di filamento, vaso 3D in apertura (libreria 3D autorizzata) e profondità leggera nel resto.
- 2026-10-28 · designer · Texture di filamento sullo sfondo e vaso 3D in apertura (WebGL senza librerie, ripiego 2D), PR #1 di nuovo in bozza.
- 2026-10-28 · designer · Turno fuori programma: il 3D era già fatto, preso il menu su telefono (bottone "Menu" con pannello, ripiego senza JavaScript), PR #1 in bozza.
- 2026-10-28 · designer · Su richiesta del titolare: testi secondari più scuri (contrasto AA) e texture un poco più leggera.
- 2026-10-28 · designer · Su seconda richiesta del titolare: testi secondari molto più scuri (chiaro) e più chiari (scuro), etichette mono a peso 500.
- 2026-10-28 · designer · Corretto lo sfondo del body (in tema scuro i testi finivano su fondo bianco nell'anteprima).
- 2026-10-28 · sviluppatore · Ripiego al 2D su telefoni lenti, profondità leggera allo scorrimento, schede delle forme inclinabili, riga dei dati su una riga a 400 px, dati strutturati (nome e descrizione). PR #1 in bozza, tocca al revisore.
- 2026-10-28 · revisore · Revisione finale della settimana 2026-44: un dettaglio corretto (menu su Safari vecchi), nessun problema grande, pull request #1 segnata pronta.
- 2026-10-28 · revisore · Turno fuori programma: riprovati prestazioni su telefono, movimento ridotto e ripieghi senza WebGL. Tutto a posto, nessuna modifica al sito, PR #1 resta pronta.
- 2026-10-28 · revisore · Terza verifica: ombra delle schede e del menu non più chiara nel tema scuro (nuovo token `--shadow`). PR #1 resta pronta.
- 2026-10-29 · coordinatore · Richiesta del titolare: modulo con più tipi di oggetto (scelta multipla), catalogo vario (vaso, statuetta, lampada, bomboniera), testi del sito verso la varietà.
- 2026-10-29 · coordinatore · Richiesta del titolare: sezione “Il dettaglio” con le sei trame di Trama G-code Studio e animazione di stampa strato per strato.
- 2026-10-30 · revisore · Revisione delle aggiunte del 29/10 (modulo, catalogo, testi, trame): quattro dettagli corretti (annunci del lettore di schermo, ricalcolo su telefono, effetto al tocco, esempio del modulo). PR #1 resta pronta.
- 2026-11-02 · designer · Catalogo pronto per le foto vere (cornice 3:4, etichetta "disegno", regole in BRIEF.md). Branch settimana/2026-45 aperto sopra la 2026-44 (PR #1 non ancora unita), PR #2 in bozza.
- 2026-11-04 · sviluppatore · Foto del catalogo pronte per i telefoni (srcset 600/1200, sizes) e senza sfarfallio al caricamento differito (sfumano quando sono pronte). PR #2 in bozza, tocca al revisore.
- 2026-11-06 · revisore · Revisione della settimana 2026-45: un dettaglio corretto (misura e colore dell'etichetta "disegno"), nessun problema grande, pull request #2 segnata pronta.
- 2026-11-09 · designer · Nessuna voce [designer] aperta: proposto e fatto il menu che segna la sezione in cui ti trovi. Branch settimana/2026-46 aperto sopra la 2026-45 (#1 e #2 non ancora unite), PR #3 in bozza.
- 2026-11-11 · sviluppatore · Soglia del menu provata con la barra dell'indirizzo simulata (nessuna modifica necessaria), aggiunto "Il dettaglio" al menu. PR #3 in bozza, tocca al revisore.
- 2026-11-13 · revisore · Revisione della settimana 2026-46: tutto a posto, nessuna correzione al sito (aggiornata la descrizione della PR), pull request #3 segnata pronta.
- 2026-11-16 · designer · Nessuna voce [designer] aperta: proposto e fatto il modulo con errori spiegati campo per campo. Branch settimana/2026-47 aperto sopra la 2026-46 (#1, #2 e #3 non ancora unite), PR #5 in bozza.
- 2026-11-18 · sviluppatore · Modulo provato col lettore di schermo simulato: il segno "!" non si legge più, messaggio accanto al bottone annunciato una volta e aggiornato, campi senza stile di sistema su iPhone. PR #5 in bozza, tocca al revisore.
- 2026-11-20 · revisore · Revisione della settimana 2026-47: tutto a posto, nessuna correzione al sito, pull request #5 segnata pronta.
- 2026-11-23 · designer · Nessuna voce [designer] aperta: proposto e fatto l'apertura morbida delle risposte nelle Domande. Branch settimana/2026-48 aperto sopra la 2026-47 (#1, #2, #3 e #5 non ancora unite), PR #6 in bozza.
- 2026-11-25 · sviluppatore · Domande provate con la ricerca nella pagina (le risposte chiuse si aprono da sole) e su telefono simulato (la pagina non salta): nessuna modifica al sito. PR #6 in bozza, tocca al revisore.
- 2026-11-27 · revisore · Revisione della settimana 2026-48: tutto a posto, corretto solo un commento fuori posto in styles.css, pull request #6 segnata pronta.
- 2026-11-30 · designer · Nessuna voce [designer] aperta: preso la nota del revisore del 30/10, le scelte (pillole del modulo, trama scelta) non usano più il bronzo ma --ink. Branch settimana/2026-49 aperto sopra la 2026-48 (#1, #2, #3, #5 e #6 non ancora unite), PR #7 in bozza.
- 2026-12-02 · sviluppatore · Scelte senza bronzo provate su telefono (contrasto 15-18:1, nessun salto di riga). Corretti due salti nel Dettaglio: nomi tagliati tra 861 e 940 px (ora tre miniature per riga) e miniature che si spostavano a ogni cambio di trama (altezza della descrizione fissa). PR #7 in bozza, tocca al revisore.
- 2026-12-04 · revisore · Revisione della settimana 2026-49: tutto a posto, nessuna correzione al sito, pull request #7 segnata pronta.
- 2026-12-07 · designer · Nessuna voce [designer] aperta: proposto e fatto il piè di pagina con la mappa del sito (sezioni, Contatti, Torna all'inizio). Branch settimana/2026-50 aperto sopra la 2026-49 (#1, #2, #3, #5, #6 e #7 non ancora unite), PR #8 in bozza.
- 2026-12-09 · sviluppatore · Piè di pagina provato su telefono simulato e con la tastiera: titoli mai sotto l'intestazione, Tab in ordine con focus visibile, Torna all'inizio riparte dall'apertura. Nessuna modifica al sito. PR #8 in bozza, tocca al revisore.
- 2026-12-11 · revisore · Revisione della settimana 2026-50: tutto a posto, tolta solo una dichiarazione doppia in styles.css, pull request #8 segnata pronta.
- 2026-12-14 · designer · Nessuna voce [designer] aperta: proposto e fatto il link "Chiedi …" in fondo a ogni scheda di Cosa realizziamo, che porta ai Contatti con la scelta già segnata. Branch settimana/2026-51 aperto sopra la 2026-50 (#1, #2, #3, #5, #6, #7 e #8 non ancora unite), PR #9 in bozza.
