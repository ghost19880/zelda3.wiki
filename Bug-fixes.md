# Bug fixes / Correzioni

[English](#english) · [Italiano](#italiano)

---

## English

Zelda 3 HD has three separate buttons for fixes. You find them in the launcher under **Gameplay > Bug fixes** and in the in-game options menu. They are all off by default. The `zelda3.ini` key is in brackets. Where a fix changes the place Link is in, its button is locked: the game keeps that fix as it is, even if you change it in the launcher, and your choice takes effect as soon as Link leaves.

### 1. Miscellaneous minor fixes (`MiscBugFixes`)

They fix bugs of the original game without changing how it plays.

**Link and movement**
- Link could start a dash without holding the dash button, and with this trick he passed over pits without falling. Now he only dashes while the button is held.
- While holding B and repeatedly pressing the dash button, the game did not check slopes. Now it always checks them.
- Link could walk on water, because the game thought he was still at the edge of a pit he had already left. Now it notices as soon as Link moves away.
- Diagonal walls could push Link the wrong way while he walked along them. Now they push him the right way.
- Jumping off a dungeon ledge into a pit could trigger the exploration glitch. Now this is no longer possible.
- The Magic Mirror could be used while Link was starting to jump off a ledge. In a dungeon he came back to the entrance with the exploration glitch ready, while in the Dark World he could end up in mid-air in the Light World, where nothing could hit him. Now the mirror stops him on the ledge.
- After quitting the game during a jump off a ledge and then getting hit on a platform, Link could walk under the floors. Now he always stays on the right level.
- When using the Magic Mirror near a movable statue, Link could keep pulling thin air and the camera broke. Now this no longer happens.
- When using the Magic Mirror on a conveyor belt or on ice, Link kept his momentum and ended up inside the entrance wall. Now his momentum is reset.
- In big rooms the camera could lose track of Link (Quadrant glitch): it stopped scrolling, showed the wrong part of the room or let Link walk off screen into other rooms. It happened mostly when Link was pushed twice at the same instant, for example with a spin attack between Bumpers, against Moldorm or on a conveyor belt. Now the camera always follows him and, if its position still ends up wrong, it is corrected at once.
- The Flute's bird could carry Link away while he was running with the Pegasus Boots, and afterwards Link went down wooden stairs far too fast. Now it no longer picks him up while he is running.
- If the Flute's bird picked Link up while he was jumping into deep water, it put him down on land still swimming. Now Link always lands on his feet.
- The boomerang went the wrong way if Link was too far away. Now it comes straight back to him from any distance.
- Link could go through a door and change rooms at moments when the game should not allow it. Now he no longer can.
- The temporary bunny walked with the wrong animation. Now it uses the right one.
- When Link walked into the arch of a spiral staircase, his head showed over the arch until the staircase started. Now he goes behind it at once.
- When jumping off a ledge into an entrance, Link could get stuck, for example when walking backwards off Spectacle Rock into the cave below. Now he goes in as soon as he lands.
- When the Magic Mirror sent Link back to the Dark World because there was a wall in the Light World, moving could bring him back one pixel further each time. By repeating the trick during the descent from Death Mountain, you could reach the Dark World before facing Agahnim. Now Link always returns to the exact spot where he used the mirror.
- When the Magic Mirror sent Link back because there was a wall in the Light World, an entrance he had just blown open with a bomb came back with two right halves. Now it keeps its left half.
- The spin attack did not cut the grass under Link. Now it cuts that too.

**Items and magic**
- A spin attack done at the same moment could cancel the Bombos, Ether or Quake Medallion, and potions could be interrupted too. Now the effect is always completed.
- When Link died right after using a medallion, the save menu locked up. Now it works normally.
- Because of a Cane of Somaria bug, magic could go above the maximum. Now it stops at the maximum.
- When using the Cane of Somaria with two bombs and the boomerang already out, magic was refunded without having been spent. Now the count is right.
- After the "no magic" message, switching to the mushroom or the Magic Powder made the powder sprinkle by itself. Now this no longer happens.
- An Anti-Fairy could make magic drop below zero if Link was wearing the Magic Cape. Now it stops at zero.
- Link could grab and pull with the Magic Cape on without using magic. Now it uses magic as it should.
- If Link was hit while he was about to throw the boomerang, it flew off on its own. Now it disappears and is not thrown.
- A super bomb that had already exploded could follow Link again if he died and a bottled fairy revived him. Now it does not come back after the explosion. It also flashes its colours from the very first instant.
- The super bomb caused problems when Kiki attacked. Now it is defused in that case.
- The explosion of the super bomb looked cut in pieces by Link and the enemies, and Link could show over it. Now it is seen whole.
- When Link jumped off a high ledge with a rock in his hands, the rock vanished: he was left with his arms up and nothing to throw. Now what he carries stays visible and can be thrown.
- If magic ran out while Link was lifting or carrying something, the Magic Cape stayed on. Now it comes off in that case too.
- When Link hit Agahnim's magic barrier with the sword, he got a shock even if he was protected by the Magic Cape or the Cane of Byrna. Now the protection works there too.

**Enemies and bosses**
- The Swamolas in Misery Mire could misbehave because of a bug in the game. Now they work correctly.
- The sounds of Link being shocked by an enemy and of Giant Moldorm knocking him back were missing. Now both are heard.
- If the Hookshot or the Boomerang hit a tree with an item hidden in it, and Link later dashed into the tree, the item was collected by itself as soon as it came out. Now it drops to the ground and is picked up normally.
- After the Bombos, Ether or Quake Medallion, the bomb hidden in a tree came out with the wrong picture when Link dashed into the tree. Now it is the usual green bomb.
- Hearts, rupees and other items could be collected twice at the same instant. Now they count only once.
- The fireballs of the red Goriyas, the Lynels and the Zazaks sank halfway into walls. Now they burst as soon as they touch them.
- When Ganon puts out the torches, relighting the left one at once with the Lantern left the right one burning forever. Now Ganon puts it out too.
- After Link bumped into a wall while dashing, touching the flames Ganon leaves on the floor made him jump twice. Now he bounces back as when an enemy hits him.

**Colours**
- When Link died as a permanent bunny, he had the wrong colours during the death animation. Now they are right.
- The gloves could lose their colour when the game reloaded the colours of the equipment. Now they keep it.
- The shield given back by a Pikit could have the wrong colours. Now it has its own.
- When leaving a Dark World dungeon, the green soldiers of the Light World could turn gold, purple or orange. Now they keep the colours of their world.
- On entering an area, a soldier could be missing because another enemy took its place while they were loading. Now they are all there.
- On closing the dungeon map, the room faded in empty and Link and the enemies popped up at the end. Now they fade in with the room.
- Kholdstare's shell did not fade out completely. Now it disappears entirely.
- The rings left by Mothula's beam could turn bluish after the beam had hit a wall. Now they keep their colours until they fade away.
- At the top of Ganon's Tower, one of Agahnim's copies took wrong colours while turning from shadow to Agahnim and back. Now the change has the right colours.

**Dungeons and world**
- Taking a staircase just as the room's event was triggered could make items appear in the wrong place. Now this no longer happens.
- Leaving Skull Woods with the Cane of Somaria block on a door switch could break the game. Now you can leave without problems.
- The mushroom could be picked up in the middle of a Magic Mirror warp. Now it no longer can.
- Lifting the rock that hides the portal to the Ice Palace did not play the discovery sound. Now it does.
- When Link died in the Dark World before facing Agahnim, he could start again there with his normal looks and the Light World music, and walking on mixed the two worlds. Now the world is always the right one for the place he is in. If he dies in a Dark World dungeon, he starts again from its entrance.
- A bunny revived by a fairy in deep water turned back into Link in the Dark World even without the Moon Pearl. Now he stays a bunny.
- Without the Moon Pearl, a bunny that fell down a hole in the Dark World could use the sword and items again while still looking like a bunny. Now he stays a bunny in every way.
- Without the flippers, or as a bunny, Link could be hit between falling into deep water and returning to land. Now he is safe during that time.
- When Ganon's room lit up after the fall, Ganon disappeared for one frame. Now he stays.
- On the stairs of Ganon's Tower, Link seemed to skip part of the stairs under the balcony. Now he walks all of them.
- In Misery Mire, the void under the pits and under the floor grating was black. Now it has a dark green pattern that scrolls with the camera. If the "Room below in pits" graphics option is on, the room below is seen instead.
- Slow text, for example the maidens' messages, could not be sped up. Now it goes faster when you press a button.
- In Kakariko Village the N on the ground behind the weathervane was missing while the bird was still on it, and it appeared only once the bird was freed. Now it is always there.

**Sounds and saves**
- When returning to an area, the music could restart by mistake. Now it continues if the track is the same.
- When Link left the Haunted Grove with the Magic Mirror or a portal while the boy was playing, his flute went on forever in the Dark World. Now it stops together with the music.
- When dashing into a tree, the noise of the bump covered the sound of whatever fell out. Now both are heard.
- In the digging game, the sound of the dig overlapped with the sound of the prize. Now, when a prize comes out, only its own sound is heard.
- When saving and quitting during a mosaic effect, for example the shock of a Buzz Blob, the game skipped the choice of the starting point. Now the choice always appears.
- The death counter also went up with "Save and quit". Now it only counts real deaths.
- Bombs and Cane of Somaria blocks fell into pits silently. Now a sound is heard.
- The Great Fairy's harp chords started again every time. Now they play only the first time.

**Ending**
- In the ending scenes, the title of the lost old man was higher than the others. Now it is at the same height.

### 2. Game changing bug fixes (`GameChangingBugFixes`)

They change how the game behaves. Inside the Palace of the Four Swords they are always on and the button is locked on. As soon as Link comes out, the player's choice is restored.

- Mothula took no damage from the Golden Sword and from the spin attack of the Tempered Sword, and the damage on spikes was wrong. Now every hit does the right damage.
- The Stalfos that appear out of nowhere, for example in the Eastern Palace, could be defeated with arrows and bombs before they were even seen. Now they can only be hit after they have appeared.
- On Death Mountain, Link could stand on the sky around the plateaus. Now the sky is a pit, and bombs, pots and rocks fall into it too. If Link falls, he loses half a heart and returns to the last ground he walked on.
- The item button always used the item, even in front of a sign or a chest. Now it reads the sign or opens the chest. Link can do this as a bunny too.
- In the Light World cave reached with the Magic Mirror from the ledge outside Turtle Rock there were Goriyas. Now there are Eyegore statues in their place.

### 3. Various GBA fixes (`GbaMinorFixes`)

They add small details and conveniences.

**Link and items**
- The super bomb always stayed the same size. Now it swells and shrinks while it follows Link and grows in its last second.
- After the Bombos, Ether or Quake Medallion, the bomb hidden in a tree came out with the wrong picture when Link dashed into the tree. Now it has the head of the maiden. With these fixes on, this one takes the place of the minor fix that gives the usual green bomb.

**Dark rooms**
- The Lantern's light around Link disappeared as soon as one torch was lit. Now it stays until three torches light the room completely, and it comes back as soon as one goes out. With one or two torches the room is only partly lit.
- Some enemies and objects, for example the Bumpers, could be seen even in the dark. Now they are only seen where there is light.

**Enemies and characters**
- In the Desert of Mystery, only the Geldmen close to Link came out of the sand. Now all those below and to the right of him come out at once, at any distance, so there are many more of them.
- The Goriyas stopped when Link pushed against a wall. Now they keep copying his moves and only stop for a moment when his sword bounces off a hit.
- While a boss was dying, Link could go on using the items. Now the item button does nothing until the last explosion is over. With the Lanmolas, the three worms of the Desert Palace, it happens each time one of them dies.
- In Agahnim's Tower, in the lower left part of a room, there is now only one red soldier, the one with the key.
- In Ganon's Tower, in the room of Moldorm, the platform with the chest was further away. Now it is larger and closer to the ledge Link reaches it from with the Hookshot.
- The talking trees of the Dark World spat out a bomb as soon as Link touched them, and only then could he talk to them. Now you talk to them with the A button: after the first message they push Link back and spit out the bomb, then you can talk to them again. They also move their mouths when Link is near.
- The item thrown into the Great Fairy's fountain stayed still. Now it floats up and down beside her.
- When the fairy of the fountain where rupees are thrown let Link carry more bombs or arrows, only the number went up. Now a bomb or an arrow also rises above Link, as when he gets an item.

**World**
- On the east bank of the river, in the north-west of the Dark World, there is now a small ruined bridge at the spot where the Hookshot is used.
- In the graveyard, the two posts beside the pegs of the stairway fence blocked Link. Now, walking down, he can jump over them and leave the fence.
- Once the time was up in the digging game, you had to change screens to play again. Now you only have to drop off the ledge below the field.
- The music of Kakariko Village was also heard in the nearby areas: the blacksmiths' one, the library's one and the one next to it. Now the Light World music plays there, and the village music starts only in the village.
- In the Eastern Palace, in the middle of the raised platform where a chest appears, there was a green octagon. Now there is a green cross with small squares.
- When Link got the gloves, his hands changed colour. Now they keep their color.
- Items dropped by enemies, keys and stunned or thrown enemies had a ripple around them in water, even while still in the air. Now they have none; the splash when they land stays.
- In Chris Houlihan's secret room there was a telepathic tile on the wall. Now there is only the wall.
- In the swamp of the Dark World, Link's steps in the water had a sound of their own. Now they sound as in any shallow water.

**Messages and menus**
- The maidens' messages scrolled line by line. Now they appear one page at a time: when you press the button, the page is erased from left to right and the next one starts again from the top.
- The item menu closed only with Start. Now it also closes with A and B. In the modern menu, A on the side arrow still changes page.
- The Continue / Save and quit menu now has its own sounds when it opens and when you go back to the game. Select also confirms the choice, besides opening the menu, and B goes back to the game whatever the choice.
- The world map could not be closed with B. Now it can. On the improved map zoomed in, holding B makes it scroll faster, while pressing and releasing B without scrolling closes it.

**Intro and ending**
- In the opening story, the soldiers had swords. Now they all have the red soldier's spear, whatever their colour.
- At the start of the game, while Zelda calls Link in his sleep, the room was dark blue. Now it is violet, and the colour fades away as Link wakes up.
- In the ending scenes, the lines of the captions are now closer together.
- In the credits, there was a house on the mountains in the background. Now it is gone.
- In the quest history of the credits and in the captions of the ending of the Palace of the Four Swords, the whole word for "level" was written before the dungeon numbers. Now there is its short form: "L" in Italian and German, "N" in Spanish and "NIV" in French. In English it stays "LEVEL".

---

## Italiano

Zelda 3 HD ha tre bottoni separati per le correzioni. Si trovano nel launcher in **Gioco > Correzioni** e nel menu delle opzioni del gioco. Sono tutti spenti all'inizio. Fra parentesi c'è la chiave di `zelda3.ini`. Dove una correzione cambia il posto in cui si trova Link, il suo bottone è bloccato: il gioco la tiene com'è, anche se la cambi dal launcher, e la tua scelta vale appena Link esce.

### 1. Correzioni minori varie (`MiscBugFixes`)

Correggono errori del gioco originale senza cambiare il modo di giocare.

**Link e movimento**
- Link poteva partire in corsa senza tenere premuto il tasto della corsa, e con questo trucco passava sopra le buche senza cadere. Ora corre solo se il tasto resta premuto.
- Tenendo premuto B e premendo a ripetizione il tasto della corsa, il gioco non controllava le pendenze. Ora le controlla sempre.
- Link poteva camminare sull'acqua, perché il gioco lo credeva ancora sul bordo di una buca da cui si era già allontanato. Ora se ne accorge appena Link si allontana.
- I muri in diagonale potevano spingere Link dalla parte sbagliata mentre ci camminava lungo. Ora lo spingono nel verso giusto.
- Saltando da una sporgenza del labirinto in una buca, si poteva attivare il glitch di esplorazione. Ora non è più possibile.
- Si poteva usare lo Specchio Magico mentre Link cominciava a saltare da una sporgenza. In un labirinto tornava all'ingresso con il glitch di esplorazione pronto, mentre nel Mondo delle Tenebre poteva arrivare a mezz'aria nel Mondo della Luce, senza poter essere colpito. Ora lo specchio lo ferma sulla sporgenza.
- Uscendo dal gioco durante un salto da una sporgenza e facendosi poi colpire su una piattaforma, Link poteva camminare sotto i pavimenti. Ora resta sempre al livello giusto.
- Usando lo Specchio Magico vicino a una statua spostabile, Link poteva continuare a tirare il vuoto e la telecamera si rompeva. Ora non succede più.
- Usando lo Specchio Magico su un nastro trasportatore o sul ghiaccio, Link conservava lo slancio e finiva dentro il muro dell'ingresso. Ora lo slancio si azzera.
- Nelle stanze grandi, la telecamera poteva perdere di vista Link (Quadrant glitch): smetteva di scorrere, mostrava la parte sbagliata della stanza o lasciava uscire Link dallo schermo verso altre stanze. Succedeva soprattutto quando Link veniva spinto due volte nello stesso istante, per esempio con un attacco rotante fra i Bumper, contro Moldorm o su un nastro trasportatore. Ora la telecamera lo segue sempre e, se la posizione risulta comunque sbagliata, viene corretta subito.
- L'uccello dell'Ocarina poteva portare via Link mentre correva con i Calzari di Pegaso, e dopo Link scendeva le scale di legno a una velocità esagerata. Ora non lo prende più mentre corre.
- Se l'uccello dell'Ocarina prendeva Link mentre saltava in acqua alta, lo posava a terra che nuotava ancora. Ora Link arriva sempre in piedi.
- Il boomerang sbagliava strada se Link era troppo lontano. Ora torna dritto verso di lui da qualsiasi distanza.
- Link poteva attraversare una porta e cambiare stanza in momenti in cui il gioco non doveva permetterlo. Ora non può più.
- Il coniglio temporaneo camminava con l'animazione sbagliata. Ora usa quella giusta.
- Entrando nell'arco di una scala a chiocciola, la testa di Link si vedeva sopra l'arco finché non partiva la scala. Ora passa subito dietro.
- Saltando da una sporgenza dentro un ingresso, Link poteva restare bloccato, per esempio scendendo all'indietro dalla Roccia Belvedere nella grotta di sotto. Ora entra appena atterra.
- Se lo Specchio Magico rimandava Link nel Mondo delle Tenebre perché nel Mondo della Luce c'era un muro, muovendosi si poteva tornare un pixel più in là ogni volta. Ripetendo il trucco durante la discesa dal Monte Morte, si arrivava nel Mondo delle Tenebre prima di affrontare Agahnim. Ora Link torna sempre nel punto esatto in cui ha usato lo specchio.
- Quando lo Specchio Magico riportava indietro Link perché nel Mondo della Luce c'era un muro, un ingresso appena aperto con una bomba tornava con due metà destre. Ora conserva la sua metà sinistra.
- L'attacco rotante non tagliava l'erba sotto Link. Ora taglia anche quella.

**Strumenti e magia**
- Un attacco rotante fatto nello stesso momento poteva annullare il Medaglione della Fiamma, dell'Etere o Sisma, e anche le pozioni potevano interrompersi. Ora l'effetto arriva sempre fino in fondo.
- Morendo subito dopo aver usato un medaglione, il menu di salvataggio si bloccava. Ora funziona normalmente.
- Per un errore del Bastone di Somaria, la magia poteva superare il massimo. Ora si ferma al massimo.
- Usando il Bastone di Somaria con due bombe e il boomerang già in uso, la magia veniva restituita senza essere stata consumata. Ora il conto è giusto.
- Dopo il messaggio "niente magia", passando al fungo o alla Polvere Magica la polvere si spargeva da sola. Ora non succede più.
- Un Anti-Fata poteva far scendere la magia sotto zero se Link aveva addosso il Mantello Magico. Ora si ferma a zero.
- Link poteva afferrare e tirare con il Mantello Magico addosso senza consumare magia. Ora la consuma come deve.
- Se Link veniva colpito mentre stava per lanciare il boomerang, questo partiva da solo. Ora sparisce e non viene lanciato.
- La super bomba già esplosa poteva tornare a seguire Link se moriva e una fata in un'ampolla lo rianimava. Ora, dopo l'esplosione, non torna più. Inoltre lampeggia a colori fin dal primo istante.
- La super bomba creava problemi quando Kiki attaccava. Ora in quel caso si disinnesca.
- L'esplosione della super bomba appariva tagliata a pezzi da Link e dai nemici, e Link poteva comparirci sopra. Ora si vede intera.
- Saltando da una sporgenza alta con un sasso in mano, il sasso spariva: Link restava con le braccia alzate e niente da lanciare. Ora quello che porta resta visibile e si può lanciare.
- Se la magia finiva mentre Link sollevava o portava qualcosa, il Mantello Magico gli restava addosso. Ora si toglie anche in quel caso.
- Colpendo con la spada la barriera magica di Agahnim, Link prendeva la scossa anche se era protetto dal Mantello Magico o dal Bastone di Byrna. Ora la protezione vale anche lì.

**Nemici e boss**
- I Moldarm della Malapalude potevano comportarsi male per un errore del gioco. Ora funzionano correttamente.
- Mancavano il suono della scossa presa da un nemico e quello della spinta del Moldorm Gigante. Ora si sentono entrambi.
- Colpendo con l'Arpione o il boomerang un albero che nascondeva un oggetto, e poi urtandolo in corsa, l'oggetto veniva raccolto da solo appena usciva. Ora cade a terra e si raccoglie normalmente.
- Dopo il Medaglione della Fiamma, dell'Etere o Sisma, la bomba nascosta in un albero usciva con un disegno sbagliato quando Link ci correva contro. Ora è la solita bomba verde.
- Cuori, rupie e altri oggetti potevano essere raccolti due volte nello stesso istante. Ora contano una volta sola.
- Le palle di fuoco dei Goriya rossi, dei Lynel e degli Zazak entravano per metà nei muri. Ora esplodono appena li toccano.
- Quando Ganon spegne le torce, riaccendere subito quella di sinistra con la Lanterna lasciava accesa per sempre quella di destra. Ora Ganon spegne anche quella.
- Dopo che Link aveva sbattuto contro un muro correndo, toccare le fiamme che Ganon lascia a terra lo faceva saltare due volte. Ora rimbalza indietro come quando lo colpisce un nemico.

**Colori**
- Morendo da coniglio permanente, Link aveva i colori sbagliati durante l'animazione della morte. Ora sono quelli giusti.
- I guanti potevano perdere il loro colore quando il gioco ricaricava i colori dell'equipaggiamento. Ora lo mantengono.
- Lo scudo restituito da un Pikit poteva avere i colori sbagliati. Ora ha i suoi.
- Uscendo da un labirinto del Mondo delle Tenebre, i soldati verdi del Mondo della Luce potevano diventare dorati, viola o arancioni. Ora mantengono i colori del loro mondo.
- Entrando in un'area, poteva mancare un soldato, perché un altro nemico prendeva il suo posto durante il caricamento. Ora ci sono tutti.
- Chiudendo la mappa del labirinto, la stanza riappariva vuota e Link e i nemici spuntavano di colpo alla fine. Ora riappaiono insieme alla stanza.
- Il guscio di Augenfrost non si dissolveva del tutto. Ora sparisce fino in fondo.
- Gli anelli lasciati dal raggio di Tarmantula potevano diventare azzurri dopo che il raggio aveva colpito il muro. Ora mantengono i loro colori finché non svaniscono.
- In cima alla Torre di Ganon, una delle copie di Agahnim prendeva colori sbagliati mentre si trasformava da ombra ad Agahnim e viceversa. Ora la trasformazione ha i colori giusti.

**Labirinti e mondo**
- Prendendo una scala proprio mentre scattava l'evento della stanza, potevano comparire oggetti nel posto sbagliato. Ora non succede più.
- Uscire dal Bosco d'Ossa lasciando il blocco di Somaria su un interruttore della porta poteva rompere la partita. Ora si può uscire senza problemi.
- Il fungo si poteva raccogliere a metà di un viaggio con lo Specchio Magico. Ora non si può più.
- Sollevando la roccia che nasconde il portale verso il Forte Ghiaccio, non si sentiva il suono della scoperta. Ora si sente.
- Morendo nel Mondo delle Tenebre prima di affrontare Agahnim, Link poteva ripartire da lì con il suo aspetto normale e la musica del Mondo della Luce, e camminando i due mondi si mescolavano. Ora il mondo è sempre quello giusto per il posto in cui si trova. Se muore in un labirinto del Mondo delle Tenebre, riparte dal suo ingresso.
- Un coniglio rianimato da una fata in acqua alta tornava Link nel Mondo delle Tenebre anche senza la Perla Lunare. Ora resta coniglio.
- Senza la Perla Lunare, un coniglio che cadeva in una buca del Mondo delle Tenebre poteva di nuovo usare spada e strumenti pur avendo l'aspetto del coniglio. Ora resta coniglio a tutti gli effetti.
- Senza le pinne o da coniglio, Link poteva essere colpito fra la caduta in acqua alta e il ritorno a terra. Ora in quel momento è al sicuro.
- Quando la stanza di Ganon si illuminava dopo la caduta, Ganon spariva per un frame. Ora resta.
- Sulle scale della Torre di Ganon, Link sembrava saltare un pezzo di scale sotto il balcone. Ora le percorre tutte.
- Nella Malapalude, il vuoto sotto le buche e sotto la grata del pavimento era nero. Ora ha una trama verde scura che scorre con la telecamera. Se è accesa l'opzione grafica "Stanza sotto le buche", al suo posto si vede la stanza di sotto.
- Il testo lento, per esempio quello delle fanciulle, non si poteva velocizzare. Ora accelera premendo un tasto.
- Nel Villaggio Calbarico la N per terra dietro la banderuola mancava finché c'era ancora l'uccello, e compariva solo dopo averlo liberato. Ora c'è sempre.

**Suoni e salvataggi**
- Tornando in un'area, la musica poteva ripartire da capo per errore. Ora continua se il brano è lo stesso.
- Lasciando il Bosco Infestato con lo Specchio Magico o un portale mentre il ragazzo suonava, la sua ocarina continuava all'infinito nel Mondo delle Tenebre. Ora si ferma insieme alla musica.
- Correndo contro un albero, il rumore dell'urto copriva il suono di quello che cadeva. Ora si sentono entrambi.
- Nel gioco della pala, il suono dello scavo si sovrapponeva a quello del premio. Ora, quando esce un premio, si sente solo il suo.
- Salvando e uscendo durante un effetto a mosaico, per esempio la scossa di un Buzz Blob, il gioco saltava la scelta del punto di partenza. Ora la scelta compare sempre.
- Il contatore delle morti aumentava anche con "Salva ed esci". Ora conta solo le morti vere.
- Le bombe e i blocchi di Somaria cadevano nelle buche in silenzio. Ora si sente un suono.
- Gli accordi d'arpa della Fata radiosa ripartivano ogni volta. Ora suonano solo la prima.

**Finale**
- Nelle scene del finale, il titolo del vecchio perduto era più in alto degli altri. Ora è alla stessa altezza.

### 2. Correzioni maggiori (`GameChangingBugFixes`)

Cambiano il comportamento del gioco. Nel Palazzo Quadrispada sono sempre attive e il bottone è bloccato su attivo. Appena Link esce, torna la scelta del giocatore.

- Tarmantula non subiva danni dalla Spada d'Oro e dall'attacco rotante della Spada Temprata, e il danno sulle punte era sbagliato. Ora tutti i colpi fanno il danno giusto.
- Gli Stalfos che compaiono dal nulla, per esempio nel Palazzo dell'Est, si potevano sconfiggere con frecce e bombe ancora prima di vederli. Ora si possono colpire solo dopo che sono comparsi.
- Sul Monte Morte, Link poteva stare in piedi sul cielo attorno agli altipiani. Ora il cielo è una buca e ci cadono dentro anche bombe, vasi e rocce. Se cade, Link perde mezzo cuore e torna sull'ultimo terreno su cui ha camminato.
- Il tasto degli strumenti usava sempre lo strumento, anche davanti a un cartello o a un forziere. Ora legge il cartello o apre il forziere. Così può farlo anche Link trasformato in coniglio.
- Nella grotta del Mondo della Luce che si raggiunge con lo Specchio Magico dalla sporgenza fuori dalla Rocca Tartaruga c'erano dei Goriya. Ora al loro posto ci sono statue di Igor.

### 3. Correzioni varie GBA (`GbaMinorFixes`)

Aggiungono piccoli dettagli e comodità.

**Link e strumenti**
- La super bomba aveva sempre la stessa grandezza. Ora si gonfia e si sgonfia mentre segue Link e cresce nell'ultimo secondo.
- Dopo il Medaglione della Fiamma, dell'Etere o Sisma, la bomba nascosta in un albero usciva con un disegno sbagliato quando Link ci correva contro. Ora ha la testa della fanciulla. Con queste correzioni attive vale questa al posto di quella delle correzioni minori, che dà la solita bomba verde.

**Stanze buie**
- La luce della Lanterna attorno a Link spariva appena si accendeva una torcia. Ora resta finché tre torce non illuminano del tutto la stanza, e torna appena una si spegne. Con una o due torce la stanza è illuminata solo in parte.
- Alcuni nemici e oggetti, per esempio i Bumper, si vedevano anche al buio. Ora si vedono solo dove c'è luce.

**Nemici e personaggi**
- Nel Deserto del Mistero, uscivano dalla sabbia solo i Gheldman vicini a Link. Ora escono subito tutti quelli in basso a destra di lui, a qualunque distanza, quindi ce ne sono molti di più.
- I Goriya si fermavano quando Link spingeva contro un muro. Ora continuano a copiare i suoi movimenti e si fermano solo un attimo quando la sua spada rimbalza dopo un colpo.
- Mentre un boss moriva, Link poteva continuare a usare gli strumenti. Ora il tasto dello strumento non fa niente finché non finisce l'ultima esplosione. Con i Lanmola, i tre vermi del Castello di Sabbia, succede ogni volta che ne muore uno.
- Nella Torre di Agahnim, nella parte in basso a sinistra di una stanza, ora c'è un solo soldato rosso, quello con la chiave.
- Nella Torre di Ganon, nella stanza di Moldorm, la piattaforma con il forziere era più lontana. Ora è più grande e più vicina alla sporgenza da cui Link la raggiunge con il Rampino.
- Gli alberi parlanti del Mondo delle Tenebre sputavano una bomba appena Link li toccava, e solo dopo ci si poteva parlare. Ora si parla con loro con il tasto A: dopo il primo messaggio respingono Link e sputano la bomba, poi si può parlare di nuovo. Muovono anche la bocca quando Link è vicino.
- L'oggetto gettato nella fontana della Fata radiosa restava fermo. Ora galleggia su e giù accanto a lei.
- Quando la fata della fontana in cui si gettano le rupie permetteva a Link di portare più bombe o frecce, aumentava solo il numero. Ora sopra Link sale anche una bomba o una freccia, come quando riceve un oggetto.

**Mondo**
- Sulla riva est del fiume, nel nord-ovest del Mondo delle Tenebre, ora c'è un piccolo ponte in rovina nel punto in cui si usa l'Arpione.
- Nel cimitero, i due paletti accanto ai pioli del recinto della scala bloccavano Link. Ora, andando verso il basso, può saltarli e uscire dal recinto.
- Finito il tempo nel gioco della pala, bisognava cambiare schermata per rigiocare. Ora basta scendere dalla sporgenza sotto il campo.
- La musica del Villaggio Calbarico si sentiva anche nelle aree vicine: quella dei fabbri, quella della biblioteca e quella accanto. Ora lì c'è la musica del Mondo della Luce, e quella del villaggio parte solo nel villaggio.
- Nel Palazzo dell'Est, al centro della pedana rialzata su cui compare un forziere, c'era un ottagono verde. Ora c'è una croce verde con dei quadratini.
- Quando Link otteneva i guanti, le sue mani cambiavano colore. Ora restano del loro colore.
- Gli oggetti lasciati dai nemici, le chiavi e i nemici storditi o lanciati avevano un'increspatura attorno nell'acqua, anche quando erano ancora in aria. Ora non ce l'hanno più; lo spruzzo quando toccano l'acqua resta.
- Nella stanza segreta di Chris Houlihan c'era una tessera telepatica sul muro. Ora c'è solo il muro.
- Nella palude del Mondo delle Tenebre, i passi di Link nell'acqua avevano un suono tutto loro. Ora suonano come in qualsiasi acqua bassa.

**Messaggi e menu**
- I messaggi delle fanciulle scorrevano riga per riga. Ora compaiono una pagina alla volta: premendo il tasto, la pagina si cancella da sinistra a destra e la successiva ricomincia dall'alto.
- Il menu degli strumenti si chiudeva solo con Start. Ora si chiude anche con A e B. Nel menu moderno, A sulla freccia laterale continua a cambiare pagina.
- Il menu Continua / Salva ed esci ora ha suoni propri quando si apre e quando si torna al gioco. Inoltre Select conferma la scelta, oltre ad aprire il menu, e B torna al gioco qualunque sia la scelta.
- La mappa del mondo non si poteva chiudere con B. Ora si può. Nella mappa migliorata ingrandita, B tenuto premuto la fa scorrere più veloce, mentre premuto e lasciato senza scorrere la chiude.

**Introduzione e finale**
- Nel racconto iniziale, i soldati avevano le spade. Ora hanno tutti la lancia del soldato rosso, di qualunque colore siano.
- All'inizio della partita, mentre Zelda chiama Link nel sonno, la stanza era blu scuro. Ora è viola, e il colore svanisce a poco a poco quando Link si sveglia.
- Nelle scene del finale, le righe delle scritte ora sono più vicine fra loro.
- Nei titoli di coda, c'era una casa sulle montagne dello sfondo. Ora non c'è più.
- Nella storia dell'avventura dei titoli di coda e nelle scritte del finale del Palazzo Quadrispada, davanti al numero dei labirinti c'era scritto "LIVELLO". Ora c'è una "L". Lo stesso vale per le altre lingue: "L" in tedesco, "N" in spagnolo e "NIV" in francese. In inglese resta "LEVEL".
