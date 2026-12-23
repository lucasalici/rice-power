# 🍣 Rice Power — La leggenda del Riso Supremo

**[▶ Gioca ora](https://lukslx.github.io/rice-power/)** — direttamente nel browser, su PC, tablet e telefono. Gioco completo, versione 2.1.

Un action-adventure pixel art con visuale dall'alto, nello spirito dei classici a 8 bit e con la grafica di quelli a 16, con un protagonista insolito: un nigiri al salmone che non ha nessuna intenzione di farsi mangiare.

> Ristorante Karaguashi. Ore 20:47. Tavolo 12 aspetta il suo nigiri.
> Ma questo nigiri si chiama Giri, e stasera scappa.

## La storia

Giri salta giù dal piatto e fugge dal ristorante. In città incontra Onigiri, un vecchio e misterioso onigiri che conosce un'antica leggenda: ogni sushi contiene un po' di **Rice Power**, ma esistono rarissimi **Chicchi del Riso Supremo** capaci di moltiplicarla. Chi li riunisce risveglia il **Cuore del Sushi Supremo**… e l'ultimo frammento è nelle mani dello Chef Karaguashi.

Il viaggio attraversa cinque mondi:

1. **Prologo — La fuga** dal ristorante e la città, fino al parco dove aspetta Onigiri.
2. **La Risaia di Montagna** — cervi che caricano, branchi di lupi, orsi affamati e il Grande Orso della Risaia.
3. **L'Isola del Vulcano** — calamari di fuoco, serpenti velenosi, polli con la mitragliatrice e Tako Inferno nel cratere.
4. **La Città Invasa** — alieni ossessionati dal sushi, barriere laser, il Razzo Rimbalzo e l'Imperatore Gnam-Zor.
5. **Ritorno al Karaguashi** — sala, cucina, magazzino, cella frigorifera, i sushi da liberare e lo Chef in tre fasi. Poi il finale.

Più si va avanti, più il mondo diventa assurdo. Nessuno lo spiega: è semplicemente Rice Power.

## Come si gioca

Apri il link qui sopra e premi **Gioca**. Non serve installare nulla.

Per averlo sulla schermata Home come un'app (a schermo intero e anche offline):

- **Android** (Chrome): menu ⋮ → *Installa app*
- **iPhone / iPad** (Safari): *Condividi* → *Aggiungi alla schermata Home*
- **Windows / Mac / Chromebook**: icona *Installa* nella barra degli indirizzi, oppure tasto **F** per lo schermo intero

### Controlli

| Azione | PC | Tablet / telefono |
|---|---|---|
| Muoversi | Frecce o WASD | Levetta virtuale (metà sinistra dello schermo) |
| Sparare salsa di soia | SPAZIO o click (si può tenere premuto, con il mouse si mira) | Pulsante **ATTACCO** |
| Schivata | SHIFT | Pulsante **SCHIVATA** |
| Abilità (Wasabi o Razzo Rimbalzo) | E | Pulsante **ABILITÀ** |
| Cambiare abilità | Q (oppure 1 / 2) | Pulsante **CAMBIA** |
| Pausa | ESC | Pulsante **II** |
| Audio on/off | M | — |
| Schermo intero | F | pulsante in alto (dove supportato) |

**Mira assistita**: tenendo premuto l'attacco, Giri punta da solo il nemico più vicino che ha in vista, anche mentre scappa nella direzione opposta. Con il mouse si continua a mirare a mano; su tablet si può trascinare il dito fuori dal pulsante **ATTACCO** per scegliere la direzione. Si spegne dalla schermata **OPZIONI**.

**Controller**: levetta sinistra o croce per muoversi, **A** attacco, **B** o **RB** schivata, **X** abilità, **Y** o **LB** cambia abilità, **START** pausa, levetta destra per mirare e sparare.

Il progresso si salva da solo nel browser a ogni cambio di zona: dal titolo basta scegliere **CONTINUA**.

Suggerimenti: la pistola non è in mano a Giri all'inizio, va trovata. La schivata rende invulnerabili per un istante: è il modo giusto per passare attraverso una carica. Il Wasabi confonde i nemici (anche i boss, ma per poco). Il Razzo Rimbalzo rispedisce i colpi nemici a chi li ha sparati, con danno doppio. Ogni boss ha un momento di debolezza: quando sbatte, quando è stordito, quando riemerge.

## Novità della versione 2.1

Ritocchi nati dalle prove su tablet.

- **Bilanciamento**: gli orsi resistono meno, i boss molto di più. La salsa di soia ai livelli alti non moltiplica più il danno: solo la goccia centrale colpisce a piena forza.
- **Bottino più ricco**: più salsa e più Tonno XL, soprattutto quando Giri è a corto dell'una o dell'altro. Nei duelli Onigiri lancia bottigliette più spesso.
- **Proporzioni**: nemici, animali e umani sono più grandi di Giri, che resta il piccolo nigiri della storia.
- **Trasformazione in Supreme Giri**: il mondo si oscura, i tre Chicchi girano attorno a Giri, l'aura dorata cresce tra i fulmini e poi esplode.
- **Musica**: le note sono programmate con più anticipo, così sui tablet il brano non perde più il tempo.

## Novità della versione 2.0

- **Grafica in stile 16 bit**: contorni, luce radente, ombre portate da palazzi e rocce, bordi irregolari fra i terreni, luci di lampioni, lava e finestre, acqua e lava animate. Dalle opzioni si può tornare allo stile classico della 1.1.
- **Movimento fluido**: personaggi e telecamera si spostano a frazioni di pixel, senza più il tremolio di un pixel durante la camminata.
- **Comandi**: partenza e frenata morbide, Giri scivola attorno agli spigoli, i comandi premuti un attimo in anticipo non vanno persi, la schivata lascia una scia.
- **Mira assistita**, **controller**, **salvataggio automatico** e schermata **OPZIONI** (volumi, scosse dello schermo, mira, stile grafico, fluidità).
- Motore più leggero: fuori schermo non si disegna nulla, le mappe si preparano una alla volta, la risoluzione si adatta al dispositivo.

## Tecnica

- Un solo file HTML (`index.html`), nessuna libreria, nessuna immagine, nessun file audio.
- Tutta la grafica è disegnata via Canvas 2D su una griglia di 384×216 pixel; il canvas reale è un multiplo intero, così il movimento avviene a frazioni di pixel. Contorni e ombreggiature degli sprite sono calcolati dal codice. Il font è una bitmap 5×7 con gli accenti italiani.
- Musica e effetti sonori sono sintetizzati con la Web Audio API.
- Le mappe sono griglie di caratteri generate da codice e pre-renderizzate; collisioni rettangolari asse per asse.
- `manifest.json`, `sw.js` e le icone rendono il gioco installabile e giocabile offline.

## Fare una copia

Fai il fork del repository oppure scarica `index.html`: si apre con un doppio clic in qualsiasi browser moderno. Per pubblicare la tua versione basta attivare GitHub Pages sul branch `main`.

## Crediti

Idea, storia e game design: **lukslx**. Codice e pixel disegnati via codice realizzati con l'aiuto di **Claude** (Anthropic).

Nessun sushi è stato mangiato nella realizzazione di questo gioco.
