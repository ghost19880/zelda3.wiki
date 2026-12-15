# Bug fixes / Correzioni

[English](#english) · [Italiano](#italiano)

---

## English

Zelda 3 HD has three independent buttons for fixes. You find them in the launcher under **Gameplay > Bug fixes** and in the in-game options menu. They are all off by default. The `zelda3.ini` key is in brackets.

### 1. Miscellaneous minor fixes (`MiscBugFixes`)

Fixes for bugs of the original game that do not change how the game plays.

**Link and movement**
- Dash buffering: Link can no longer start a dash without holding the dash button, which let him float over pits.
- Dash buffering while holding B and turbo-pressing the dash button no longer skips the slope check.
- Walking on water: the "near a pit" state is reset when Link moves away from a hole.
- Diagonal walls (slopes) push Link the right way when walking up or down along them.
- The exploration glitch can no longer be armed by jumping off a dungeon ledge into a pit.
- The Magic Mirror used as Link starts hopping off a ledge stops him on the ledge: he no longer warps while hopping (in a dungeon he came back to the entrance with the exploration glitch armed; off a Dark World side ledge he came out in mid-air in the Light World, untouchable and drawn above everything).
- Quitting while jumping from a ledge and getting hit on a platform no longer lets Link walk under solid layers.
- Using the Magic Mirror near a movable statue no longer lets Link pull thin air and break the camera.
- Using the Magic Mirror on a conveyor belt or on ice no longer keeps Link's momentum (he no longer clips into the entrance wall).
- Quadrant glitch: the camera no longer loses track of which part of a big room Link is in (it stopped scrolling, showed the wrong part of the room or let Link walk off screen into other rooms):
  - the camera is no longer moved twice in the same frame (for example with a spin attack between bumpers);
  - crossing into another quadrant while pushed twice in the same frame (spin attack while bouncing off Moldorm, beetles or bumpers, on a conveyor belt or on a Cane of Somaria platform) counts once;
  - if the room's quadrant still ends up wrong (for example moving diagonally across a quadrant line while hurt or casting a medallion in the Desert Palace), it is put back on Link's real position at once.
- The flute bird no longer carries Link away still running with the Pegasus Boots (going down wooden stairs afterwards made him run very fast).
- The returning boomerang heads straight back to Link even when he is far away (with Link more than 127 pixels away it went the wrong way: boomerang glitch).
- Link can no longer change rooms through a door in the wrong game state.
- The temporary bunny walks with the correct animation.
- Walking into the arch of a spiral staircase, Link's head no longer shows over the arch: he goes behind its beam at once (before, only when the staircase started).
- Hopping off a ledge into an entrance no longer freezes Link: he goes in once he lands (backdoor lockup, walking backwards off Spectacle Rock into the cave below).
- The flute bird always puts Link down on the ground: taken while hopping into deep water he no longer swims on land.
- Bounced back to the Dark World by the Magic Mirror (a wall at the Light World spot), Link keeps the spot where he used the mirror (Death Mountain descent: moving one pixel while bounced he came back one pixel further each time, until the Light World spot was free on the bridge; from there the portal let him out over the gap of the Dark World bridge and down into the Dark World before Agahnim).

**Items and magic**
- Bombos, Ether and Quake are no longer cancelled by a spin attack at the same time, and potions are no longer interrupted.
- Dying right after a medallion no longer locks the save menu.
- Magic can no longer overflow above the maximum (Cane of Somaria bug).
- Using the Cane of Somaria with two bombs and the boomerang out no longer refunds magic without spending it.
- After the "no magic" message, switching to the mushroom or the Magic Powder no longer sprinkles powder by itself.
- An Anti-Fairy draining magic while the Magic Cape is on no longer makes the magic go below zero.
- Grabbing or pulling with the Magic Cape on drains magic as it should.
- If the boomerang throw is interrupted before it leaves (for example when Link is hit), the boomerang vanishes instead of flying off on its own.
- The super bomb keeps the follower state correctly when it explodes (it can no longer come back after dying with a bottled fairy) and flashes its colours from the first frame.
- Kiki's big bomb bug: the super bomb is defused when Kiki attacks.
- The explosion of the super bomb is drawn whole: each of its nine blasts uses its own sprite places, so they are no longer cut in pieces by Link and the enemies and Link no longer shows over them (the game counted the places of the blasts before twice and ran over the others).
- What Link carries no longer vanishes when he jumps off a high ledge (invisible rock: he was left with his arms up and nothing to throw).

**Enemies and bosses**
- Swamolas in Misery Mire no longer glitch (the original code read the wrong memory bank).
- The missing sound is played when Link is electrocuted by an enemy and when Giant Moldorm knocks him back.
- An item hidden under a rock no longer stays hooked to the enemy that grabbed it with the hookshot.
- Absorbable items (hearts, rupees…) are no longer collected twice in the same frame.
- The fireballs of the red Goriyas, the Lynels and the Zazaks burst as soon as they reach a wall, instead of sinking halfway into it.

**Palettes**
- Dying as a permanent bunny restores Link's palette during the death animation.
- The gloves get the right colour when the gear palettes are reloaded.
- The shield has the right palette after a Pikit gives it back.
- An area without sprite colours of its own keeps those of its world: coming out of a Dark World palace the green soldiers of the Light World no longer turn gold, purple or orange (colour-changing soldiers).
- Kholdstare's shell palette fades completely.

**Dungeons, world and saves**
- Entering a staircase exactly when a room tag triggers no longer spawns items in the wrong place.
- Leaving Skull Woods while the Cane of Somaria block is on a door button no longer breaks the game state.
- The mushroom is not picked up in the middle of a mirror warp.
- The discovery chime plays when lifting the rock that hides the portal to the Ice Palace.
- Saving and quitting during a mosaic effect (for example when a Buzz Blob shocks Link) no longer skips the location prompt.
- The death counter in the save file only counts real deaths, not save and quit.
- The music no longer restarts by mistake when you return to an area (music track check).
- Leaving the Haunted Grove with the Magic Mirror or a portal while the flute boy is playing stops his flute together with the music (it played on forever in the Dark World).
- The rings left behind by Mothula's beam keep their colors after the beam hits a wall (they turned bluish when a spike trap appeared in the beam's sprite slot before they faded).
- The world always matches the area Link comes out in. Dying in the Dark World before Agahnim (after the Death Mountain descent) no longer brings Link back there as Link with the Light World music, and walking on no longer mixes the two worlds (reality overlap, danger bunny); in a Dark World palace he starts again at its entrance still in the Dark World.
- A bunny revived by a fairy on deep water stays a bunny (metamorphosis fairy: he came back as Link in the Dark World without the Moon Pearl).
- Without the Moon Pearl, a bunny falling down a hole in the Dark World lands as a real bunny (he kept the looks but got the sword and the items back).
- Link without the flippers, or as a bunny, can no longer be hit between falling in deep water and being taken back to land.
- Ganon is there as soon as his room lights up after the fall (he was missing for one frame).
- Ganon's Tower stairs: Link no longer seems to skip part of the stairs under the balcony.
- Misery Mire: in the rooms where the pits lead to a room below, the void under the pits and under the floor grating is no longer black (a bug of the SNES version) but has a dark green weave (the game's own, from the void of a room in Ganon's Tower, with its bars cut in two), which scrolls at half the speed of the camera. With the "Room below in pits" graphics option on, the room below is seen in all the void, through the pits and the grating.
- Dashing into a tree, whatever falls out of it has its sound; on SNES the sound of the bump covered it.
- Digging game: when a prize comes out of the ground only the prize sound plays, without the sound of the dig.
- Agahnim at the top of Ganon's Tower: one of his copies no longer takes wrong colours while it turns from shadow to Agahnim and back (on SNES the room's sprite palette took the place of Agahnim's colours that the fade is based on).

### 2. Game changing bug fixes (`GameChangingBugFixes`)

Fixes that change the game's behaviour. Inside the Palace of the Four Swords they are always on (in the options menu the button is locked on): they go back to your choice as soon as Link comes out.

- In Misery Mire some Ku are placed in shallow water and could never appear: now they appear after a short delay.
- Cane of Somaria used too quickly: no new block is created while the old one is bursting or its shards are flying. If you keep Y held, the new block appears as soon as the shards disappear (based on Conn's "cane_somaria_fix" patch).
- Mothula can be damaged by the Golden Sword and by the Tempered Sword spin attack, and takes the correct damage on spikes.
- The Stalfos that appear out of nowhere (for example in the Eastern Palace) cannot be hit by arrows, bombs and the other weapons before they appear; on SNES they could be defeated before showing up.
- Death Mountain: the sky around the plateaus (the clouds and the open sky) is a pit. Everything falls into it: Link, bombs, pots and rocks. Link comes back to the last ground he walked on and loses half a heart, as in the pits of the east of Death Mountain. On the SNES you could stand on the sky.

### 3. Various GBA fixes (`GbaMinorFixes`)

Small differences of the Game Boy Advance version.

- The super bomb swells and shrinks while it follows Link and grows in its last second.
- A sound plays when a bomb or a Cane of Somaria block falls into a pit.
- The Great Fairy's harp chords play only the first time.
- The item thrown into a Great Fairy's fountain floats up and down beside the fairy.
- The maidens' messages are shown one page at a time: when you press the button the page is erased from left to right, one line after the other, and the next page starts from the first line. Works with both the classic and the modern dialogue text.
- Slow text (for example the maidens' messages) speeds up when you press a button.
- Eyegores instead of Goriyas in the Light World cave reached with the mirror from the ledge outside Turtle Rock.
- A small ruined bridge on the east bank of the river in the north-west of the Dark World, where you use the Hookshot.
- The spin attack also cuts the grass under Link.
- In the intro story all soldiers carry the spear of the red soldier, whatever their colour.
- In dark rooms the Lantern light stays around Link until the torches light the room completely (three torches); on SNES it disappears with the first torch. It comes back as soon as a torch goes out. With one or two torches lit the room is darkened (to half and to three quarters of its light, also with dynamic lighting; in the secret passage of the castle two torches give seven eighths) and the cone keeps the same tones it has in the dark. Only the third torch lights the room completely.
- In dark rooms the darkness covers every sprite: enemies and objects are seen only in the light. On SNES the sprites of some palettes (for example the Bumpers) stay in sight in the dark.
- In the Desert of Mystery the Geldmen (the sand creatures) come out of the sand: every one that is down and to the right of Link, at any distance, comes out at once, so there are many more around Link; on SNES only the ones within three steps of Link come out.
- The talking trees of the Dark World first talk (Link talks to them with the A button) and only after their first message push Link back and spit the bomb, then they can be talked to again; when Link is near they move their mouth. On SNES they spit the bomb as soon as Link touches them and can be talked to only after.
- In the quest history of the credits and in the captions of the ending of the Palace of the Four Swords, the red word before the number of a dungeon is the one of the GBA: "L" in Italian and German, "N" in Spanish, "NIV" in French, "LEVEL" in English. Without this fix it is the whole word: "LIVELLO", "NIVEL", "NIVEAU", and "LEVEL" in English and German.
- In the credits the house on the mountains of the background is gone.
- In the ending scenes the captions are closer together vertically. With or without this fix, the title of the lost old man's scene is at the same height as the others; on SNES it is a little higher.
- The areas next to Kakariko Village (the blacksmiths' one to its east, the one with the library and the one to its left to its south) have the Light World music instead of the village one: the village music starts only in the village itself.
- The item menu closes with Start and also with A and B (on GBA it opens with Select and closes with Select, A or B). On the side arrow of the modern menu A still changes page.
- Continue / Save and quit menu: it has the GBA's own sounds when it opens and when its box closes going back to the game (both remade from the GBA's notes), and the SNES sounds of those moments are off (the one as the choices appear and the confirming one going back to the game). Saving keeps only the SNES sound. Select, the key that opens it, also takes the choice, as Start on GBA: on Continue it closes the menu. B goes back to the game whatever the choice.
- The world map also closes with B. On the improved map zoomed in, where holding B scrolls faster, B closes it when released without having scrolled.
- Graveyard: inside the fence of the stairway closed by the hammer pegs, the ground above the two posts beside the pegs is a ledge: walking down Link hops over the post and out of the fence. On SNES the posts only block him.
- Digging game: once the time is up, dropping from the ledge below the dig site puts the man back as at the start: the game can be played again without leaving the area. On SNES he only says to come back later until Link changes screen.
- Goriyas keep copying Link's moves while he pushes against a wall (on SNES they stop), and stop for a moment when Link's sword bounces off a hit.
- Agahnim's Tower: in the lower left part of a room there is only one red soldier, the one with the key.
- The item button, pressed in front of a sign or a chest, reads the sign or opens the chest instead of using the item. So Link as a bunny can open chests and read signs too; on SNES the bunny cannot.
- The Magic Cape comes off when the magic is used up also while Link lifts or carries something; on SNES it stayed on with no magic in that case.
- With the Magic Cape on or the sparks of the Cane of Byrna around Link, hitting Agahnim's magic barrier with the sword gives no shock: on SNES it did, although they protect Link from all damage.

---

## Italiano

Zelda 3 HD ha tre bottoni separati per le correzioni. Si trovano nel launcher in **Gioco > Correzioni** e nel menu delle opzioni del gioco. Sono tutti spenti all'inizio. Fra parentesi c'è la chiave di `zelda3.ini`.

### 1. Correzioni minori varie (`MiscBugFixes`)

Correzioni di errori del gioco originale che non cambiano il modo di giocare.

**Link e movimento**
- Scatto "bufferizzato": Link non può più partire in corsa senza tenere premuto il tasto della corsa (gli permetteva di volare sopra le buche).
- Lo scatto tenendo B e premendo a ripetizione il tasto della corsa non salta più il controllo delle pendenze.
- Camminare sull'acqua: lo stato "vicino a una buca" si azzera quando Link si allontana dalla buca.
- I muri in diagonale spingono Link nel verso giusto quando ci cammina lungo.
- Il glitch di esplorazione non si può più attivare saltando da una sporgenza del labirinto in una buca.
- Lo Specchio Magico usato mentre Link comincia a saltare da una sporgenza lo ferma sulla sporgenza: non viaggia più a metà del salto (in un labirinto tornava all'ingresso col glitch di esplorazione pronto; da una sporgenza laterale del Mondo delle Tenebre arrivava a mezz'aria nel Mondo della Luce, intoccabile e disegnato sopra tutto).
- Uscire durante un salto da una sporgenza ed essere colpiti su una piattaforma non fa più passare Link sotto gli strati solidi.
- Lo Specchio Magico vicino a una statua spostabile non permette più di tirare il vuoto e rompere la telecamera.
- Lo Specchio Magico su un nastro trasportatore o sul ghiaccio non conserva più lo slancio (Link non entra più nel muro dell'ingresso).
- Quadrant glitch: la telecamera non perde più di vista in quale parte di una stanza grande si trova Link (smetteva di scorrere, mostrava la parte sbagliata della stanza o lasciava Link uscire dallo schermo verso altre stanze):
  - la telecamera non si sposta più due volte nello stesso fotogramma (per esempio con l'attacco rotante fra i respingenti);
  - passare in un altro quadrante mentre Link viene spinto due volte nello stesso fotogramma (attacco rotante rimbalzando su Moldorm, sui Poon o sui respingenti, su un nastro trasportatore o su una piattaforma del Bastone di Somaria) conta una volta sola;
  - se il quadrante della stanza risulta comunque sbagliato (per esempio muovendosi in diagonale sul confine fra due quadranti mentre si viene colpiti o si usa un medaglione nel Castello di Sabbia), viene subito rimesso sulla posizione vera di Link.
- L'uccello dell'Ocarina non porta più via Link mentre corre con i Calzari di Pegaso (poi, scendendo dalle scale di legno, correva velocissimo).
- Il boomerang torna dritto verso Link anche quando è lontano (con Link a più di 127 pixel sbagliava strada: glitch del boomerang).
- Link non può più cambiare stanza da una porta in uno stato sbagliato del gioco.
- Il coniglio temporaneo cammina con l'animazione giusta.
- Entrando nell'arco di una scala a chiocciola, la testa di Link non si vede più sopra l'arco: passa subito dietro la trave (prima solo quando partiva la scala).
- Saltare da una sporgenza dentro un ingresso non blocca più Link: entra appena atterra (scendendo all'indietro dalla Roccia Belvedere nella grotta di sotto restava immobile).
- L'uccello dell'Ocarina posa sempre Link a terra: preso mentre saltava in acqua alta non nuota più sulla terraferma.
- Rimandato nel Mondo delle Tenebre dallo Specchio Magico (un muro nel punto del Mondo della Luce), Link resta nel punto in cui aveva usato lo specchio (discesa dal Monte Morte: muovendosi di un pixel mentre veniva rimandato indietro tornava ogni volta un pixel più in là, finché nel Mondo della Luce trovava posto sul ponte; da lì il portale lo faceva uscire sul vuoto del ponte del Mondo delle Tenebre e scendere nel Mondo delle Tenebre prima di Agahnim).

**Strumenti e magia**
- Il Medaglione della Fiamma, il Medaglione dell'Etere e il Medaglione Sisma non si annullano più con un attacco rotante nello stesso momento, e le pozioni non si interrompono più.
- Morire subito dopo un medaglione non blocca più il menu di salvataggio.
- La magia non può più superare il massimo (errore del Bastone di Somaria).
- Il Bastone di Somaria con due bombe e il boomerang in volo non restituisce più la magia senza consumarla.
- Dopo il messaggio "niente magia", passare al fungo o alla Polvere Magica non sparge più la polvere da sola.
- Un Anti-Fata che toglie magia con il Mantello Magico addosso non fa più scendere la magia sotto zero.
- Afferrare o tirare con il Mantello Magico addosso consuma la magia come deve.
- Se il lancio del boomerang viene interrotto prima che parta (per esempio quando Link viene colpito), il boomerang sparisce invece di partire da solo.
- La super bomba gestisce bene lo stato del compagno quando esplode (non può più tornare dopo una morte con una fata in un'ampolla) e lampeggia a colori fin dal primo fotogramma.
- Errore della super bomba con Kiki: la bomba si disinnesca quando Kiki attacca.
- L'esplosione della super bomba si vede intera: ognuno dei nove scoppi usa i suoi posti degli sprite, così Link e i nemici non la tagliano più a pezzi e Link non compare più sopra di essa (il gioco contava due volte i posti degli scoppi precedenti e finiva sopra gli altri).
- Quello che Link porta in mano non sparisce più quando salta da una sporgenza alta (sasso invisibile: restava con le braccia alzate e niente da lanciare).

**Nemici e boss**
- I Moldarm della Malapalude non danno più problemi (il codice originale leggeva il banco di memoria sbagliato).
- Si sente il suono che mancava quando Link prende la scossa da un nemico e quando il Moldorm Gigante lo respinge.
- Un oggetto nascosto sotto un sasso non resta più agganciato al nemico che l'ha preso con l'Arpione.
- Gli oggetti da raccogliere (cuori, rupie…) non vengono più presi due volte nello stesso fotogramma.
- Le palle di fuoco dei Goriya rossi, dei Lynel e degli Zazak esplodono appena toccano un muro, invece di entrarci per metà.

**Palette**
- Morire da coniglio permanente rimette la palette di Link durante l'animazione della morte.
- I guanti hanno il colore giusto quando si ricaricano le palette dell'equipaggiamento.
- Lo scudo ha la palette giusta quando un Pikit lo restituisce.
- Un'area senza colori propri per gli sprite tiene quelli del suo mondo: uscendo da un labirinto del Mondo delle Tenebre i soldati verdi del Mondo della Luce non diventano più dorati, viola o arancioni (soldati che cambiano colore).
- La palette del guscio di Augenfrost si dissolve fino in fondo.

**Labirinti, mondo e salvataggi**
- Entrare su una scala proprio quando scatta l'evento della stanza non fa più comparire oggetti nel posto sbagliato.
- Uscire dal Bosco d'Ossa con il blocco di Somaria su un interruttore della porta non rompe più lo stato del gioco.
- Il fungo non si raccoglie a metà di un viaggio con lo Specchio.
- Si sente il suono della scoperta sollevando la roccia che nasconde il portale verso il Forte Ghiaccio.
- Salvare e uscire durante un effetto a mosaico (per esempio la scossa di un Buzz Blob) non salta più la scelta del punto di partenza.
- Il contatore delle morti nel salvataggio conta solo le morti vere, non "Salva ed esci".
- La musica non riparte più per errore tornando in un'area (controllo del brano in corso).
- Lasciando il Bosco Infestato con lo Specchio Magico o un portale mentre il ragazzo suona, la sua ocarina si ferma insieme alla musica (prima continuava all'infinito nel Mondo delle Tenebre).
- Gli anelli lasciati dal raggio di Tarmantula tengono i loro colori dopo che il raggio ha colpito il muro (diventavano azzurri se una punta compariva nel posto sprite del raggio prima che svanissero).
- Il mondo corrisponde sempre all'area in cui Link esce. Morire nel Mondo delle Tenebre prima di Agahnim (dopo la discesa dal Monte Morte) non lo riporta più lì con l'aspetto di Link e la musica del Mondo della Luce, e camminando i due mondi non si mescolano più (sovrapposizione dei mondi, coniglio con la spada); in un labirinto del Mondo delle Tenebre ricomincia dall'ingresso, sempre nel Mondo delle Tenebre.
- Un coniglio rianimato da una fata in acqua alta resta coniglio (fata della metamorfosi: tornava Link nel Mondo delle Tenebre senza la Perla Lunare).
- Senza la Perla Lunare, un coniglio che cade in una buca del Mondo delle Tenebre atterra da vero coniglio (l'aspetto restava, ma tornavano la spada e gli oggetti).
- Senza le pinne, o da coniglio, Link non può più essere colpito fra la caduta in acqua alta e il ritorno a terra.
- Ganon c'è già quando la sua stanza si illumina dopo la caduta (mancava per un fotogramma).
- Scale della Torre di Ganon: Link non sembra più saltare un pezzo di scale sotto il balcone.
- Malapalude: nelle stanze in cui le buche portano a una stanza di sotto, il vuoto sotto le buche e sotto la grata del pavimento non è più nero (un errore della versione SNES) ma ha una trama verde scura (quella del gioco stesso, dal vuoto di una stanza della Torre di Ganon, con le barre tagliate in due), che scorre a metà velocità della telecamera. Con l'opzione grafica "Stanza sotto le buche" accesa la stanza di sotto si vede in tutto il vuoto, dalle buche e dalla grata.
- Correndo contro un albero, quello che ne cade ha il suo suono; sullo SNES lo copriva il suono dell'urto.
- Gioco della pala: quando dalla terra esce un premio si sente solo il suono del premio, senza quello della scavata.
- Agahnim in cima alla Torre di Ganon: una delle sue copie non prende più colori sbagliati mentre passa da ombra ad Agahnim e viceversa (sullo SNES la palette degli sprite della stanza prendeva il posto dei colori di Agahnim su cui si basa la dissolvenza).

### 2. Correzioni maggiori (`GameChangingBugFixes`)

Correzioni che cambiano il comportamento del gioco. Dentro il Palazzo Quadrispada sono sempre attive (nel menu delle opzioni il bottone è bloccato su attivo): tornano come le hai scelte appena Link esce.

- Nella Malapalude alcuni Ku sono messi in acqua bassa e non comparivano mai: ora compaiono dopo un breve ritardo.
- Bastone di Somaria usato troppo in fretta: finché il vecchio blocco si spacca o le schegge volano non se ne crea uno nuovo. Se Y resta premuto, il blocco nuovo esce appena le schegge spariscono (dalla patch "cane_somaria_fix" di Conn).
- Tarmantula prende danno dalla Spada d'Oro e dall'attacco rotante della Spada Temprata, e il danno giusto sulle punte.
- Gli Stalfos che compaiono dal nulla (per esempio nel Palazzo dell'Est) non si possono colpire con frecce, bombe e le altre armi prima che compaiano; sullo SNES si potevano sconfiggere prima che si vedessero.
- Monte Morte: il cielo attorno agli altipiani (le nuvole e il cielo aperto) è una buca. Tutto ci cade dentro: Link, bombe, vasi e rocce. Link torna sull'ultimo terreno su cui ha camminato e perde mezzo cuore, come nelle buche della parte est del Monte Morte. Sullo SNES si poteva stare sul cielo.

### 3. Correzioni varie GBA (`GbaMinorFixes`)

Piccole differenze della versione Game Boy Advance.

- La super bomba si gonfia e si sgonfia mentre segue Link e cresce nell'ultimo secondo.
- Un suono quando una bomba o un blocco di Somaria cade in una buca.
- Gli accordi d'arpa della Fata radiosa suonano solo la prima volta.
- L'oggetto gettato nella fontana della Fata radiosa galleggia su e giù accanto alla fata.
- I messaggi delle fanciulle compaiono una pagina alla volta: premendo il tasto la pagina si cancella da sinistra a destra, una riga dopo l'altra, e la pagina dopo comincia dalla prima riga. Vale sia col testo classico sia con quello moderno.
- Il testo lento (per esempio i messaggi delle fanciulle) accelera se si preme un tasto.
- Statue di Igor al posto dei Goriya nella grotta del Mondo della Luce raggiunta con lo Specchio dalla sporgenza fuori dalla Rocca Tartaruga.
- Un piccolo ponte in rovina sulla riva est del fiume nel nord-ovest del Mondo delle Tenebre, dove si usa l'Arpione.
- L'attacco rotante taglia anche l'erba sotto Link.
- Nel racconto dell'intro tutti i soldati hanno la lancia del soldato rosso, di qualunque colore siano.
- Nelle stanze buie la luce della Lanterna resta attorno a Link finché le torce non illuminano del tutto la stanza (tre torce); sullo SNES sparisce con la prima torcia. Torna appena una torcia si spegne. Con una o due torce accese la stanza si scurisce (a metà e a tre quarti della luce, anche con l'illuminazione dinamica; nel passaggio segreto del castello due torce danno sette ottavi) e il cono tiene le stesse tonalità che ha al buio. Solo la terza torcia illumina del tutto la stanza.
- Nelle stanze buie il buio copre tutti gli sprite: nemici e oggetti si vedono solo nella luce. Sullo SNES gli sprite di alcune palette (per esempio i Bumper) restano visibili al buio.
- Nel Deserto del Mistero i Gheldman (le creature di sabbia) escono dalla sabbia: escono subito tutti quelli che sono in basso a destra di Link, a qualunque distanza, quindi attorno a Link ce ne sono molti di più; sullo SNES escono solo quelli a tre passi da Link.
- Gli alberi parlanti del Mondo delle Tenebre prima parlano (si parla con loro con il tasto A) e solo dopo il loro primo messaggio respingono Link e sputano la bomba, poi si può parlare di nuovo con loro; quando Link è vicino muovono la bocca. Sullo SNES sputano la bomba appena Link li tocca e solo dopo si può parlare con loro.
- Nella storia dell'avventura dei titoli di coda e nelle didascalie del finale del Palazzo Quadrispada, la parola rossa davanti al numero del labirinto è quella del GBA: "L" in italiano e tedesco, "N" in spagnolo, "NIV" in francese, "LEVEL" in inglese. Senza questa correzione c'è la parola intera: "LIVELLO", "NIVEL", "NIVEAU", e "LEVEL" in inglese e tedesco.
- Nei titoli di coda non c'è la casa sulle montagne dello sfondo.
- Nelle scene del finale le scritte sono più vicine in verticale. Con o senza questa correzione, il titolo della scena del vecchio perduto è alla stessa altezza degli altri; sullo SNES è un po' più in alto.
- Le aree vicine al Villaggio Calbarico (quella dei fabbri a est, quella della biblioteca e quella alla sua sinistra a sud) hanno la musica del Mondo della Luce invece di quella del villaggio: la musica del villaggio parte solo nel villaggio vero e proprio.
- Il menu degli oggetti si chiude con Start e anche con A e B (sul GBA si apre con Select e si chiude con Select, A o B). Sulla freccia laterale del menu moderno A continua a cambiare pagina.
- Menu Continua / Salva ed esci: ha i suoni propri del GBA quando si apre e quando il riquadro si chiude tornando al gioco (rifatti dalle note del GBA), e i suoni SNES di quei momenti sono spenti (quello della comparsa delle scelte e quello di conferma tornando al gioco). Salvando si sente solo il suono SNES. Select, il tasto che lo apre, conferma anche la scelta, come Start sul GBA: su Continua chiude il menu. B torna al gioco qualunque sia la scelta.
- Anche la mappa del mondo si chiude con B. Sulla mappa migliorata ingrandita, dove B tenuto premuto la fa scorrere più veloce, B la chiude se lo si lascia senza averla fatta scorrere.
- Cimitero: dentro il recinto della scala chiuso dai pioli, il terreno sopra i due paletti accanto ai pioli è una sporgenza: andando verso il basso Link salta oltre il paletto e fuori dal recinto. Sullo SNES i paletti lo bloccano e basta.
- Gioco della pala: finito il tempo, scendendo dalla sporgenza sotto il campo il gestore torna come all'inizio: si può rigiocare senza lasciare la zona. Sullo SNES dice solo di tornare più tardi finché Link non cambia schermata.
- I Goriya continuano a copiare i movimenti di Link anche mentre spinge contro un muro (sullo SNES si fermano) e si fermano un attimo quando la spada di Link rimbalza dopo un colpo.
- Torre di Agahnim: nella parte in basso a sinistra di una stanza c'è un solo soldato rosso, quello con la chiave.
- Il tasto degli oggetti, premuto davanti a un cartello o a un forziere, legge il cartello o apre il forziere invece di usare l'oggetto. Così anche Link trasformato in coniglio può aprire i forzieri e leggere i cartelli; sullo SNES il coniglio non può.
- Il Mantello Magico si toglie quando la magia è finita anche mentre Link solleva o porta qualcosa; sullo SNES in quel caso restava addosso senza magia.
- Con il Mantello Magico addosso o le scintille del Bastone di Byrna attorno a Link, colpire con la spada la barriera magica di Agahnim non dà la scossa: sullo SNES la dava, anche se proteggono Link da ogni danno.