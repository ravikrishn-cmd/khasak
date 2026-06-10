# Khasak — A World Bible

**Source:** *The Legends of Khasak* (Khasakkinte Itihasam) by O.V. Vijayan, translated by the author (Penguin, 1994).
**Purpose:** Reference document for building an in-browser walking-exploration game set in Khasak. Every location, object, creature, sound, and atmospheric effect below is drawn from the text of the novel. Direct quotations are given wherever the author's own words are the best guide for art direction.

---

## 1. Overview

Khasak is a small, remote rice-and-palmyra village in the **Palghat (Palakkad) countryside of Kerala, South India**, set in the **1950s** — a world of kerosene lamps, bullock carts, palm-fibre torches, a single rural bus route, and no electricity, piped water, or paved roads. It sits in a shallow green bowl of paddy fields and palm groves at the foot of a rock-crowned mountain, **Chetali**, near the great mountain pass through which the wild **east wind** blows.

The village is reached only on foot: a six-mile walk over a footpath from the bus terminus at **Koomankavu**. Khasak is mixed Hindu and Muslim ("Bouddha" in the local upper-caste slang), bound together by "the great oral legend… and a shared indigence." Its founding myth: a cavalcade of **a thousand and one horses** carrying the Badrin warriors, led by the holy **Sayed Mian Sheikh**, rode into the palm grove long ago; the Sheikh's ailing horse died and was buried there, and the people of Khasak trace their descent from those thousand horsemen. The Sheikh himself "sleeps in a rock crypt on top of Chetali," and both Muslims and Hindus look on him as their protecting deity.

The defining quality of the place is **enchantment lying over poverty**: every pond, tree, lizard, and dragonfly carries a spirit or a memory. Time moves differently here — the author calls the village's time "the duration of faster-than-light tachyons come home to rest." The game world should feel drowsy, sun-struck, mythic, and slightly haunted at the edges.

---

## 2. The Approach — Koomankavu and the Footpath

### 2.1 Koomankavu (bus terminus, gateway hamlet)

- "A forlorn outpost beneath the immense canopy of trees, with its dozen shops and shacks **raised on piles**… the benign age of the trees, their riven bark and roots arched above the earth."
- The dirt road "ended in a **circular patch of turf**, encircling which stood the mounted shacks. Behind them were mud houses lost in the green of planted vegetation — pulses and plantain, and gourds which ripened on thatches."
- A huge **banyan** shades the terminus; a breeze rustles its leaves.
- **The sherbet shack** (on piles, with a bench in front): inside hang "crazed jars and gothic lemonade bottles with deep green irises," a large lurid **print depicting the tortures of hell**, and "a phonograph with a little dog embossed on its horn," damp and rusted. Water is kept in earthen pots that chill it naturally — "the tangy taste of the monsoon's first shower."
- **Attar's beedi "factory"**: a run-down thatched shed where ten ill-paid men sit from dawn to dusk rolling beedis; behind it Attar's mud-walled house with a proud little second-storey attic ("malika"). Walls of Koomankavu carry **misspelt advertising slogans emblazoned in turmeric and charcoal** across culverts and quarried rocks ("Nizam Photo health-giving…"). A red-painted board on a one-room hut reads *Koomankavu Beedi Workers' Union*, lettered in tar.
- After the great storm at the novel's end, the mounted shacks are all blown away and a heap of sodden clods marks the bus shelter.

### 2.2 The footpath to Khasak (~6 miles)

- Leaves the bazaar of shacks through "a **lane cut between deep embankments** which soon opened out into a valley. **Wild tulsi scented the air**."
- The path climbs; looking back, the roofs of Koomankavu shrink to "dull little specks." Then it slopes down again and Koomankavu is lost to view.
- Past mid-day the gentle breeze becomes "the **east wind** which blew in through the mountain pass, wild and tumultuous on the **palmyra fronds**."
- A high bird-call above the wind: the **Maniyan**, the bird that prophesies rain.
- Approach view of the village: "As a streamer of cloud moved away, **red roof-tiles gleamed through dense greenery**."

---

## 3. The First Sight of Khasak (key establishing shot)

When Ravi first arrives, the village announces itself as "a mélange of sounds and sights":

- a mother calling her daughter home, "the arcane name stretched out like a melody"
- whistling pigeons and "hosts of other querulous perchers in the green"
- a water buffalo, horns raised in alarm at strangers
- "the swift-flowing **brook, its banks aflame with flowering screw pine**"
- "a flight of complaining crows rising in the distance **like pterodactyls** into the crystal arches of the sun"
- Behind everything: "**the mountain, Chetali, its crown of rock jutting over the paddies below. Wild beehives, one waxed to the other, hung in immense formations underneath the rock, inaccessible to man.**"

At night, the village seen from the brook is "**starlit with kerosene wicks**," with Chetali's "looming promontory" behind it.

---

## 4. Spatial Layout (game map)

A workable plan consistent with every movement described in the book:

```
                         N (mountains / pass, east wind from the pass)
                              CHETALI MOUNTAIN
            (rock crown, beehives, Sheikh's crypt, rocky pool,
             scrub fires, foothills of loam and thickets)
                                   |
   Arasu grove ●          mountain footpaths / Sheikh's valley
   (rain of flowers)               |
                                   |
  burial marsh ●———— great tamarind tree (the Devi's tree)
       |                           |
  ring of TWELVE RUINED MOSQUES around the village (in marsh & waste)
       |                           |
  MOSQUE OF THE KING ●——— ARABY TANK (haunted crystal pond)
   (haunted ruin, Khazi's home)    |
       |                grasslands / wastes (avoided by villagers)
       |                           |
  13th (living) MOSQUE ●—— Muslim graveyard —— mullah's house ●
       |                           |
       +–––––––– VILLAGE CORE ––––+
       |  central square: GREAT BANYAN with brick-paved platform
       |  ● Aliyar's teashop + granite LOAD-REST in front
       |  ● Madhavan Nair's tailor shop (Singer machine)
       |  ● Maimoona's veranda shop (pendent lamp)
       |  ● little shops ringing the square
       |  ● madrassa  ● ezhutthu-palli (astrologer's writing school)
       |  ● Kuttadan's shrine (mud-walled, of Nallamma)
       |  mud houses, shacks, lanes, wells in every yard
       |                           |
  village outskirts:               |
  ● THE SCHOOL (seedling house), tamarind yard, bamboo gate, well
  ● LOTUS POND (seen from the school window)
  ● Sivaraman Nair's house ("just outside the village")
  ● Neeli's hut (patch of chalkstone and brittle grass, by the ridge)
  ● Chand Umma's hut, Kuppu-Acchan's hut, Chathelan's still
       |
   THE BROOK (screw pines, pebble bed, bathing spots)
       |
   PADDIES with the BIG RIDGE running across them
       |
   RAIL TRACK (east-bound trains) ——— owl grove ——— teak forests
       |                                   |
   footpath W ➜ KOOMANKAVU (6 mi)    "fugitive village" (no name)
                                      in the painted foothill valley
   far SW ➜ Kozhanasseri (small township, temple of the Devi, doctor)
   farther ➜ PALGHAT TOWN (Tipu Sultan's fort, hospital, bazaars)
   10 mi ➜ the DAM SITE (quarries, guest-house, vast lake)
```

Distances/relations stated in the text: Koomankavu is a long walk ("about three miles and… as much more to go"); Kelan's upper-primary school is "two miles across shelterless fields" in the adjoining village; the dam site is "ten miles away"; Kozhanasseri is reachable by bicycle "over perilous tracks"; Palghat town is reached by bus from Koomankavu, or by bullock cart over "parched fields."

---

## 5. Locations in Detail

### 5.1 The School — "the seedling house" (player's home base)

The single-teacher school of the District Board, in a leased shed that once stored rice seedlings for Sivaraman Nair.

- "A modest dwelling of **two rooms and corridor**, with a **large yard shaded by tamarind trees**." It stands **on the outskirts** of the village.
- A **bamboo gate**; a **well** in the yard ("the well is over there, draw some water and wash"); stucco steps warm with sunset where visitors sit.
- Inside: "the scent of mould and mildew hung heavy in the air." A blackboard, a table and chair, a couple of benches with a little aisle between them, a rickety easy chair, Ravi's cot in the corridor (which serves as kitchen and bedroom both), a kerosene stove, a medicine chest, a teapot and cups, an ink bottle, a shaving set, books "pulp and scripture" stacked on the window-sill, reluctant **cockroaches** and a **black hairy spider** on the wall.
- On the wall: "framed and colourful pictures of **Gandhi, Hitler and the monkey god, Hanuman**" (the landlord's personal touch).
- The classroom window frames the best view in Khasak: "It was the **lotus pond of Khasak, proud in newly blooming purple**" — waterfowl chicks get caught in the lotus meshes; parent birds peck them free.
- A solitary **glass roof-tile** lets a single "epiphanic beam" of sun into the corridor at noon.
- After the cretin Appu-Kili moves in, "on the blackboard, over the walls, across the veranda, wherever there was space for graffiti," the Malayalam letter **'Ttha'** is chalked in enchanted repetition.
- At night Ravi's bedside lamp burns in the window — visible from the mosque far away; this lone light is a recurring image.
- The school yard is once dressed for an exorcism: "lit by **large oil-lamps**," a drum tattoo, the oracle in a red sari.

### 5.2 The Village Square

The social heart of Khasak. "The little shops that bounded the village square."

- **The great banyan** at the centre, with a **brick-paved platform around its foot** where panchayats are held and elders gather; "congregations beneath the banyan."
- **Aliyar's teashop**: benches inside, a brass **samovar** behind which Aliyar works, glasses and cups, aappams smelling "of the toddy the dough was leavened with," murukkus, vadas wrapped in old newspaper, steamed bananas, buffalo-meat curry. The hub of all gossip.
- **The load-rest**: "the **granite ledge** in front of Aliyar's teashop… on which pack-carriers of old rested their loads." Kuppu-Acchan the village gossip perches there permanently, "head tucked in between bent knees, infinitely old." Later the feast goat is tethered to it.
- **Madhavan Nair's tailor shop**: just the space one man needs, with a **Singer sewing machine** (its "slender neck" garlanded during the festival), litter of cut cloth pieces; a cloth cradle is hung for Appu-Kili from a **tamarind branch** beside it.
- **Maimoona's shop**: her veranda converted into "a little shop where she sold odds and ends of grocery," lit at night by a **pendent lamp** where "fragile moths fly and burn their wings"; a bench laid out in front.
- During the festival: ribbons over shop-fronts, pedlars weaving through the crowd — "rustic toy-makers, sellers of cheap and abrasive cosmetics, women with trayfuls of knick-knacks."

### 5.3 The Thirteen Mosques

One of the most distinctive world-features.

- "**Twelve mosques in ruin, a desolate ring round the village; in them lay stagnant the infinite time of Khasak.**"
- Legend: pagan deities tried to rebuild the oldest, but could build only in the dark; demon-spirits turned into roosters and crowed before dawn, the deities fled, and a curse keeps every one of them unfinished. Villagers say the oldest is "millennia" old — "the moss had softened the bricks until the mosque was a print of outlines in the marsh."
- **The Mosque of the King** (the twelfth, most recent ruin): "Its walls and roof covered with picturesque disfigurement, the mosque exuded the dismal well-being of an antique." A haunted ruin with "early dark… ancient interior. Cobwebs and dust," gravestones around it luminous blue at night, set on a rise above the Araby tank, surrounded by burial marshes. The Khazi tames its spirits and lives there; Ravi convalesces from smallpox inside it. Approach is "over sharp quartz and slippery rock," marshy and slippery underfoot.
- **The thirteenth (living) mosque**, where the mullah Allah-Pitcha leads prayer: "the sad brooding mosque, its **attic breeding bats and vermin**" — a "disused storey, where it was dark both night and day. **Tiny bats flew in frenetic circles, screeching**," with a balcony from which the muezzin's cry goes out. It has a **graveyard** beside it and **grasslands between the mosque and the village**; its gravestones "kept no count, they softened and crumbled over men changing to mould and marsh." From the mosque the school's lit window can be seen far away, and beyond it Chetali.

### 5.4 The Araby Tank

- "A **pond of crystal water**" below the Mosque of the King.
- Haunted: "In the wars of a different age, the Arabs had put renegades and infidels to the sword and flung their dismembered bodies into the tank. Even now the **kabandhas** [beings dismembered in ancient wars] were believed to return to the tank **in the dense night and at desolate noontide**" to bathe their unhealed wounds.
- The water is **phosphorescent** at night; migrant fish "bubble at play" and shoal toward a shown light; its banks are sodden and can give way.
- Villagers avoid it; only the fearless (Maimoona, the Khazi) bathe there.

### 5.5 The Brook

- Swift-flowing, banks "aflame with flowering **screw pine**" (kaitha/pandanus — the signature plant of Khasak's water edges).
- Bed of pebbles; "the rich warm rush of the water swirling over his shoulders"; still warm at dusk from the day's sun.
- Women bathe downstream "waists and bosoms covered precariously with towels"; rocks warm with sunset on the walk down.
- A "soft carpet of **Krishna Kantis, the blue-flowered grass**" grows beside it.
- Appu-Kili stalks **big green dragonflies** amid the screw pines here — his permanent haunt.
- Migrant fish swim up the brook and crawl over the mire to breed in the Araby tank. The legendary **crested fish** ("a silver crest and red spots"), the Sheikh's messenger, is seen in the brook before the great storm.

### 5.6 The Paddies, the Big Ridge, the Lotus Pond

- Open paddy fields surround the village; women transplant seedlings stooping in rows; the fields are "shelterless" under sun and lightning.
- "**The big ridge across the paddies**" is the main raised walking path — for evening walks, for watching the dragonfly swarms, for the route toward the rail track and Chetali. "The ridge stretched before him becoming infinite."
- The **lotus pond**, purple in bloom, with waterfowl; framed by the school window; on walks one passes "the lotus pond and over the ridge."
- Cloud shadows "moved like cows grazing over the pastures of Khasak."
- From the ridge at dusk: "Far beyond Khasak… **the train race towards the mountain pass like a serpent with a flaming jewel on its forehead**. Now the black palmyras were lost in the oncoming night."

### 5.7 The Burial Marsh and the Great Tamarind Tree

- The **burial marshes** lie on the village edge near the mosque ruins; "funereal vegetation" chest-high, "renuncient grounds garlanded with bone and plastered with ancestral ash"; "the mould and marsh of a million endings." Sorcerers conduct midnight exorcisms here; figures walking over the marshes at night are seen as occult signs.
- "**The great tamarind tree** which stood on the edge of the burial marsh… Old beyond reckoning, Khasak believed the tree wouldn't die until it was redeemed in some way."
- Its legend: an old widowed astrologer and his daughter lived beneath it; white cavalrymen killed him and raped her; scorpions and black cobras destroyed the riders at the foothills; the dead girl rose from the marsh and made the tamarind her abode, worshipped as a **Devi, guardian of the chaste**.
- "The trunk was covered with **slippery lichen** and the canopy infested with **venomous ants**" (ants "glimmering violet and magenta"). The tree bears abundant fruit no one dares harvest; each season it falls into the marsh or is eaten by "flights of bats." If a climber has a chaste wife, the Devi turns the lichen into footholds and the ants make way. Chand Umma's husband died falling from it.

### 5.8 The Madrassa and the Ezhutthu Palli (the two old schools)

- **Madrassa**: where the mullah teaches Muslim children the Koran and the saga of Khasak; cacophonous; he sits on "a low stool, the seat of the chronicler"; children bring his breakfast by turns (vellayappams rolled in banana leaves). His cane hangs in sight.
- **Ezhutthu palli** ("house of writing"): run by the hereditary Hindu astrologer Gopalu Panikker in his house-yard; "the children wrote out the letters on **spreads of sand** and chanted them in a dirge. They wrote with their forefingers on which they wore a **dried gourd** for protection" — an eight-year regimen. The room inside smells "of decaying palm-leaf texts."

### 5.9 Kuttadan's Shrine

- The **mud-walled shrine of Nallamma, the Goddess of Smallpox** (also called Mariyamma in oaths), with her "grotesque image" / weird idol inside; "a little hole in which stood a weird idol."
- Kuttadan the oracle serves her: red sari, **curved sword** he smites his own scalp with, **bronze anklets** that clang, oracular cries ("Aaaaaaahhhh!" / "Haaaarchhhh!"), walks over beds of live cinders.
- It grows "out of dereliction into a place of trance and prophecy," gains hundi collection boxes and a handyman; festival apparatus: **masked mounted dancers in Kathakali costumes with enormous tinsel crowns carried atop bamboo platforms**, pipes and drums, fireworks, chicken slaughter at midday.
- Beside it, Kuttadan's house with freshly thatched palm fronds hiding the veranda, his blind old mother on the glazed mud floor, a **red-crested rooster** strutting in a trash-strewn yard, a pit behind the house.

### 5.10 Houses and Huts (residential texture)

- **Sivaraman Nair's house** (the landlord's, just outside the village): feudal home with veranda, corridors where anklets tinkle, "ancient peepholes" through which his spinster daughter watches the world. He goes bare-chested with "a bunch of keys hanging from his girdle as the landlord's insignia."
- **The mullah's house**: tiny strip of veranda where he mends his broken sandal by a kerosene wick; corridor where Maimoona spreads a mat and sets a wick lamp; backyard plantains; poverty everywhere — "the poignancy of its decay."
- **Neeli's hut**: "the hut that stood on a **patch of chalkstone and brittle grass**" near the ridge and graveyard; shared by five sisters and tree-feller husbands; after the family dissolves, "the rotted thatch caved in, and the mud walls gave way" — a ruin Appu-Kili keeps revisiting.
- **Chand Umma's hut**: widow's hut none will help re-thatch; "the rotting palmyra fronds of the thatch flapped in the monsoon winds, and **lightning filled the hut with cold blue fire**"; inside, children sleep on frayed durrees, homework done by "the little oil wick."
- **Kuppu-Acchan's hut** (former toddy-shop): narrow veranda with mats, a room with wide cracks in the door panels and a small wick lamp, big long-dried **earthen toddy urns** that still hold a spectral scent, the tapper's **chest-armour of buffalo hide and broad knife** hung on the wall with "big hairy spiders" living behind them, slippery old moss on the front yard.
- **Chathelan's distillery-hut**: bootlegger's home and still; "a pit of fire in the front yard over which bubbled a big vat of rancid wash"; chimney lamp in the veranda.
- Generic village texture: mud-and-thatch houses; **wells in almost every house** ("the more prosperous the family the deeper the well"); hayricks; bare yards swept clean; flower-petal designs (pookkalam) in yards during Onam; gourds ripening on thatches; pendent oil lamps; copper and bronze pitchers; betel baskets; palm-frond umbrellas.

### 5.11 Chetali Mountain (the dominant landmark)

- "Its **crown of rock jutting over the paddies below. Wild beehives, one waxed to the other, hung in immense formations underneath the rock, inaccessible to man.**" The beehives are forbidden, treated as the Sheikh's battlements; clouds darkening the beehives are read as omens.
- The Sheikh's **mazar/crypt** is at the summit: "the crypt guarded by **minarets the millennial winds had carved out of natural rock**." Mortal eyes have never found the exact crypt; the fakir lays a dead child "amid the minarets of rock."
- A **rocky pool** near the summit, where the schoolchildren swim on their picnic; in it lives a gentle "water demon" that "comes up for air… changes form and flies out like a water fowl" — or, the children argue, a **winged serpent**.
- Slopes: "deep dark thickets," sudden "**flashing scrub fire** which spewed down wisps of cloud-blue smoke over the slope" (read as a sign from the mountain); foothills of soft damp loam where butterflies wheel, dead leaves flurry, rats scrabble; "Chetali's valley" with a lone serene **Champaka tree** in flower; rare medicinal "leaves and roots" grow here.
- The wind "blew free" at the peak; "marvellous little beings rode past him in flimsy sky-canoes."
- At night by moonlight, Chetali's silhouette can seem to change shape — "like an old Muslim dervish in a gigantic balaclava" — and the clip-clop of the Sheikh's ghost cavalry is heard on the wind.
- Climbing route from the village: cross the big ridge, then climb "in the kindly sun" past "giant insects and plants with large leaves," big butterflies, "red spiders with silken coats," dragonflies.
- Beyond the mountain "lay untrodden tracks. Great unseen rains fell on those timeless springheads and the waters avalanched down muddy and turbulent."

### 5.12 The Arasu Grove

- "A patch of woodland, where a clump of **Arasu trees** [sacred fig/peepul kin] shed their flowers over the footpath" on the way to the madrassa. Some days "it looked as if the trees had **rained flowers**" — a floral carpet on which **foraging peafowl** swoop down, led by a crested king-fowl bold enough to peck a child's calf.
- A place of solace and minor miracles: under its trees Abida hears the Sheikh, "the brook turned a deeper blue, and there was a rain of flowers"; "the east wind blew in giant sighs through the grove of Arasus."

### 5.13 Beyond the Ridge — Rail Track, Owl Grove, Teak Forest, the Fugitive Village

- "They crossed the **rail track of the east-bound train**. Beyond the rail track was a **grove where, on aged mango branches, owls dreamed and nodded**; and further down were the **teak forests**. Monkeys, a whole clan, were crushing tender shoots of the teak into a red paste which they smeared on their faces."
- From an elevation past the teak: "A picturesque village nestled amid the foothills… '**This village has no name, Maash. It is a fugitive place.**'" A "painted valley."
- At the settlement's entrance "stood a **derelict shrine**" so termite-eaten that a door panel falls at a gentle push ("My poor dear god, the termites are upon you!").
- Kodacchi's hut: smoke from a fire-pit in the front yard, "a big vat of rancid wash" bubbling, little mats to sit on, arrack served in "two cracked china vases," roasted dried goat's gut as the snack. "No one moved or spoke in the other huts." The smallpox epidemic later kills Kodacchi; the village smells of "rotting chrysanthemums."

### 5.14 Kozhanasseri, Palghat Town, the Dam

- **Kozhanasseri**: small township nearby; has the temple of the Devi, a doctor/pharmacy (Ravi cycles there for medicines and chocolate), panchayat elections, communists.
- **Palghat town**: the district town. Known features in the book: the **maidan of the old Sultan's (Tipu Sultan's) fort** where red-flag meetings are held; behind the fort "the land was deserted," a grassy mound with a view of the distant mountain pass and the thunder of trains; the **big hospital** (ward with veranda and thin pillars where families squat in vigil, the canopy-smell of disinfectant); bazaars receiving convoys of bullock carts; the railway station with a platform whose ends have "trees and benches **scented with coal and steam**," and a railway restaurant; a photo studio that hires out coat, tie and fez.
- **The dam site** (10 miles away): quarries, rock-blasting, "the big machine with arms and mandibles which moved loads of earth and chewed serene rocks into jelly" (a bulldozer "timid like a temple elephant"); a government **guest-house** whose suite window "looked out on the **vast lake of the dam, sunny, scintillant and cool**. Over the lake a cloud bank darkened, clouds the lake sent up and took back as its own rain. A **catamaran** sailed heavily over the lake towards the mountain."

---

## 6. Flora & Fauna Catalogue

**Trees & plants:** palmyra palms everywhere (the signature silhouette — "black palms," fronds that "growl" in wind; Kallu fancied them "as big black giantesses tossing their locks in the wind"); banyan (square + Koomankavu); tamarind (school yard, tailor's shop, the goddess's great tree); Arasu trees; Champaka (fragrant flowers worn in earrings); screw pine (kaitha) flowering along the brook; Vaka tree in full bloom by the mountain pool; pipal; papaya; plantain; mango (aged, owl-bearing); teak forests; coffee bushes and pines (Ravi's childhood hills, flashback only); wild tulsi; Krishna Kanti blue-flowered grass; lotus (purple); paddy; pulses, gourds on thatches; thorn bushes on arid waste; moss, lichen, mildew on every old surface.

**Birds:** whistling pigeons; crows ("like pterodactyls"); the Maniyan rain-prophet; peafowl (Arasu grove); waterfowl in the lotus pond; parrots — "tides of homing parrots" at sunset; owls; Kalan Kozhis ("nocturnal birds whose eerie call was an omen of death"); roosters (a red-crested one at the shrine; demon-spirits disguise as roosters in mosque legend); sarus crane (simile for a man fishing); quail and partridge in the wastes; a lone crested vulture "navigating the precipices of space"; night birds that catch city glow "like dim meteors."

**Insects & small creatures:** **dragonflies** — the soul of Khasak ("a million dragonflies sallied forth into the bland sun"; big green ones by the screw pines; eyes "of a thousand crystals" that hold "the chronicles of the dead" — *dragonflies are the memories of the dead*); spiders (brown house spiders "as big as an outspread palm"; black hairy spiders; the forest spiders "born to power and splendour"); fireflies ("Leaving their skies the stars descended on the screw pines to become the fireflies of Khasak"); moths burning on lamps; lice (given karmic significance); venomous violet-magenta ants on the tamarind; termites; scorpions (legend); centipedes (hunted for moonshine brewing); cicadas drumming the night; giant insects and great butterflies on Chetali; wild bees in the immense hives.

**Reptiles & fish:** the **hedge lizard** ("garden lizard… looked around in ancient derision") — believed to suck children's blood from afar, its head turning crimson "the sign of the vampire"; exorcised spirits ride into exile on hedge lizards; old lizards become salamanders in village lore; green bush snakes that spit venom; hooded cobras ("the reptile princes"); a blue-black infant cobra in wet clods (the novel's final image); migrant fish that crawl over mire to the tank; the crested messenger-fish of the Sheikh; "old fish with the fat old head" of Chukkru's lullaby.

**Mammals:** water buffalo; bullocks (Sivaraman Nair's "best bullocks," cart-convoys); grey buffalo calves in stables; performing monkeys (the Thottiya clan trains them); wild monkey clans in the teak; goats (the sweet-tempered eunuch feast-goat that drinks tea "in delicate sips"); dogs (chase the festival dancers); cattle herds (simile for cloud shadows and lice); hare and porcupine (Tambaram campus flashback); leeches (on the diver); tigers (ancestral trade of Kuttappu's mountain clan — not present in Khasak itself).

---

## 7. Atmosphere — Light, Weather, Seasons, Time of Day

### 7.1 The Noontide (signature light)

Noon is Khasak's mythic hour: "It was noon and the wind lay spent over the swooning earth." The **mirage** swells "in tides over the banyans"; the horizon shimmers ("the lucid mirage," "the golden surf of the mirage"). In the sky drift the **Kalpaka husks** — "transparent apparitions" the Devas throw down, sliding "over glistening cloud-hems"; and in the mirage ride "**the winged and diademed serpents**." Noon is "desolate," secretly noisy: "the noises of children at play, the strange warbling of a migrant bird, the tired creaking of an ungreased cart-wheel."

### 7.2 Sunset & Twilight

- "The rocks were warm with sunset"; "the dusk silted on the palms of Khasak"; "the sunset filled the seedling house with the warmth of a sensuous fever."
- "All twilight is sadness" — the gods of Khasak appear in twilight: "He saw them in the cavernous interior of the mosque, in the luminous breath of the mouldering dead, on the great tamarind tree, inside the serpent statuettes, beside desolate tracks." (Note: **serpent statuettes** — small naga stones to be anointed with oil — exist as wayside objects.)
- Homing parrots cross the horizon; "the cretin stood in the twilight of births and deaths."

### 7.3 Night

- Village "starlit with kerosene wicks"; magic-lantern effect of the mullah's wandering lantern.
- "Beyond the reaches of the village late wayfarers waved their **fibre torches**, pulses of flame and ember. Like stricken spaceships signalling distress with their incandescent antennae." (Palm-fibre torches, bought in bundles, lit with a wave in the wind, breaking "into a brilliant flame.")
- "The night lay inebriated with its vastness"; moonlit mists eddy "down the mountain pass"; "the wind had cleared the mist and the stars shone as in a luminous nightmare"; a "dull moon lit the mist, the last of the ferries were torching through the night."
- Gravestone fields glow "luminous blue"; the tank water phosphorescent; fireflies on the screw pines.
- Pre-dawn: "the hour of the Morning Star," shining "in cool brilliance."

### 7.4 Seasons & Weather Cycle

- **Summer**: heat radiating from distant monsoon clouds; parched fields; "the summer wind… blew cleansed and free through Khasak"; palm-fronds noisy.
- **Monsoon**: "Having spent itself in the first blinding onrush, the monsoon lay over Khasak, indrawn, in samadhi." Children come to school "like moving huts, sharing the shelter of large handleless **palm-frond umbrellas**," playing in rain streams. "June was the month of rain and lightning." Steam rises from earth and "curtained off the seedling house." The climactic monsoon: "the rain fell… first in a mere patter, then drummed on the taut taffeta [umbrella]… a low dome of white opacity," rain "without thunder and lightning."
- **The great wind** (pre-monsoon storm): heralded by the crested fish; "For two nights and two days it blew without mercy, it blew the thatches away… Black palms were uprooted, sturdy tamarind branches torn away." After: "Khasak lay wrapped in the sunset, cleansed, dry. The sky hung low, holding back its colossal power."
- **Post-rain**: "the skies shone"; "dew glistened again on the morning grass of Khasak."
- **Onam** (harvest festival, after rains): children gather flowers on the hills at sunrise for ten days of petal designs; hillside songs.
- **The smallpox epidemic** (a dark season): the goddess Nallamma walks; the disease is "the flowering" — pustules are chrysanthemums; "the wind bore their heavy scent… rotting chrysanthemums"; "the village was one vast flower-bed"; ritual drums and the cry "Deviye, Ammae!" float on the wind; pariahs carry away the dead. (For a game, this could be a referenced memory rather than playable horror.)

### 7.5 Sound Map

| Sound | Source / when |
|---|---|
| Muezzin's call (Allaho Akbar…) | Five namazes daily from the mosque balcony; echoes "through Khasak"; one famous untimely cry of sorrow between fajir and zohar |
| Madrassa cacophony | Children chanting, mornings |
| Wind in palmyra fronds | Constant; "deep growl of palm fronds" at night; wild east wind afternoons |
| Maniyan bird call | High above the wind, before rain |
| Whistling pigeons, crows, parrots | Day ambient |
| Kalan Kozhi croon | Night, near graveyard — death omen |
| Cicadas, insect drum | Night |
| Brook water, bubbling fish | Water edges |
| Silver anklets chiming | Schoolgirls (Kunhamina); bronze anklets clanging = the oracle |
| Drum tattoo + oracle cries | Kuttadan's shrine days; exorcisms |
| Singer sewing machine | Tailor's shop, daytime |
| Samovar, clink of tea glasses | Aliyar's teashop |
| Bullock cart creak, ungreased cart-wheel | Tracks and square |
| Distant train rush/whistle, "soft beat of the rails" | From the ridge, dusk and night |
| Phonograph (rusted) | Koomankavu sherbet shack |
| Lullabies, the mullah's Badr-war ballad ("I have sung the Bismi…") | Sung in wilderness at night; by children on the picnic |
| Funeral chant "La Ilaha Illallah" with lantern processions | Death nights |
| Cock crow | Dawn — "the hour of enchantment ended" |

### 7.6 Smells

Mould and mildew (school); wild tulsi (footpath); Champaka flowers; sandalwood paste; surma and scented hair-oils; toddy in aappam dough; spectral toddy in dried urns; beedi and cigarette smoke; incense at gravestones and shrines; kerosene; coal-and-steam (railway); disinfectant (hospital); sweat-and-lac; rotting chrysanthemums (epidemic); "the gentle incense of the traveller" — dust on long-unmoved objects.

---

## 8. The Mythic Layer (entities & beliefs that should haunt the world)

These should be *felt* rather than shown — Khasak's supernatural is ambient, never confirmed:

1. **Sayed Mian Sheikh** — protecting deity of all Khasak, asleep in the rock crypt on Chetali; his presence is signalled by wind in thickets, scrub fire, a "scarf of blue cloud across the magic mountain."
2. **The Sheikh's horse** — died at the founding, buried in the palm grove; "he rises from his unmarked grave, rises with the wind, and those who listen in grace can still hear his unsteady footfalls" — it canters to rescue the lost in the mountain pass. (Audio ghost: faint hoofbeats in wind.)
3. **Dragonflies = memories of the dead.** "If dragonflies were memories of the dead, as they believed in Khasak, whose then was this memory?" Swarms over the ridge are "memories of the dead, the dead pining for miraculous reprieves."
4. **Kabandhas** — dismembered war-dead who bathe their unhealed wounds in the Araby tank at dense night and desolate noon.
5. **Djinns and poothams** — familiar demons, "at times comical"; they haunt marsh paths ("That was no path for men but for djinns and iffriths"); the Khazi converses with them. Children call any stranger with an umbrella a pootham.
6. **The tamarind Devi** — guardian of the chaste; tests climbers.
7. **Nallamma / Mariyamma** — Goddess of Smallpox, "queen of the viral hosts," appeased with toddy and obscene song; possesses her oracle.
8. **Snake-gods** — naga statuettes by the wayside, anointed with oil; "the goddess on the tamarind branch, the snake-gods" are sworn by.
9. **The winged, diademed serpents** — ride the golden mirage at noon; one may live in Chetali's pool as a gentle water demon.
10. **Spirits ride hedge lizards into exile** when exorcised — Khasak's secret.
11. **The crested fish** — the Sheikh's messenger, swims down from Chetali's crevices before elemental catastrophes.
12. **Reincarnation everywhere** — dead children return as lice, as fair babies, as champaka trees ("My little sister, you have forgotten me!"); the Devaki/Kunjuvella rebirth tale; ancestors return at the **Feast of the Ancestors** held "in the arid waste behind the mullah's mosque," where Muslims and Hindus eat together every three-four years and the Sheikh "walked along the pathways of Khasak communing with the ancestors."
13. **Folk cosmology of comedy**: old hedge lizards become salamanders; old schoolmasters become School Inspectors; the spectre haunting Europe is just one more pootham — "There are even more spectres in Khasak."

---

## 9. People of Khasak (ambient NPCs)

| Character | Role / visual | Where found |
|---|---|---|
| **Ravi** | The young schoolmaster (player analogue/POV); saffron ashrama dhoti at arrival, box and bedroll | The seedling house |
| **Allah-Pitcha, the mullah** | Frail 60-ish priest; threadbare patchwork shirt, frazzled silver-brown beard, broken sandal, lantern, walking stick; a lesion on his big toe | Mosque, madrassa, evening rounds past the school |
| **Nizam Ali, the Khazi** | Tall, strangely elegant; long feminine dark locks parted to his shoulders; sonorous bass; "a dappled apparition" | Mosque of the King, the square, the marshes |
| **Madhavan Nair** | The tailor, Ravi's best friend; wise, gentle, ex-Vedanta student, Communist sympathies | Tailor shop, evening walks |
| **Sivaraman Nair** | Impoverished feudal landlord; bare chest, bunch of keys at the girdle; brittle angers | His house, occasional school visits |
| **Appu-Kili** | The cretin "Parrot": dwarf limbs, full torso, huge head, horsey jaws, timeless smile, motley toga (with a Gandhi and a sickle-and-hammer stitched on), leashed dragonfly on a yarn thread; later fez cap | Screw pines by the brook, school veranda, everywhere |
| **Maimoona** | "The houri of Khasak," devastating beauty; thattan scarf always slipping; rolled-up sleeves, blue-vein filigree skin | Her veranda shop, the tank |
| **Kunhamina** | Ten-year-old pupil; silver anklets, surma-darkened lashes | School front row |
| **Abida** | Chukkru's sad daughter; "an orphan glaze" of undried tears | School (sweeping), the Arasu grove |
| **Kuppu-Acchan** | The village gossip, once a magnificent toddy-tapper; toothless, knotted on the load-rest; later blinded by smallpox | The load-rest |
| **Aliyar** | Teashop keeper, behind the samovar; kind under gruffness | Teashop |
| **Kuttadan** | Oracle of Nallamma; red sari, curved sword, bronze anklets, scarred scalp | Shrine |
| **Gopalu Panikker** | Astrologer-teacher; sand-writing pedagogy; later itinerant sorcerer in the Tamil country | Ezhutthu palli |
| **Chand Umma** | Widowed servant, "marks of the underfed," cursed by the tamarind Devi; children Kunhu Nooru & Chandu Mutthu | Her hut, the school well |
| **Chukkru "the Diving Fowl"** | Well-diver, 50; retrieves pots and ornaments from wells; long sad droning cry of his trade; returns at midnight covered with leeches and moss | Wandering, village to village |
| **The Pandarams** | Saffron-clad mendicant nomads (Mutthu Pandaram etc.); bird-trappers; spin tales of the Tamil country in the liquor den | Square, wastes, the den |
| **Kelu Menon** | The old postman; weekly Sunday visits, shoulder-bag, fantasies of being the royal mail-runner with spear and bells | The big ridge, the school |
| **Thithi Bi** | The mullah's wife; quiet endurance | Mullah's house |
| **Kelan** | Untouchable-born owner of the rival school two miles away | Adjoining village |
| **Children of the school** | "Caliphs and queens, indigent dynasties… marooned in Khasak": Kunhamina, Kholusu, Noorjehan, Alam Khan, Adam, Madhavi, Sohra, Karuvu (monkey-trainer's son), Ramankutty, Chatthan & Perakkadan (basket-weaver boys in surplice-shirts), Mangustan, Khadija, Kunhu Nooru | School, lanes, hillsides |

Daily-life vignettes for ambience: women carrying pitchers from wells; Thanka the jaggery-seller carrying baskets to Koomankavu; tappers' palms (the trade killed by the Temperance Law — note empty toddy shop); bootleg liquor dens; cattle-broker leaving for the Pollachi fair; basket-weavers from the mountains; pariah children hiding behind hayricks when officials come; women suckling babies in crowds; panchayat under the banyan; men with red-dyed beards (orthodox elders).

---

## 10. Game-Design Translation Notes

### 10.1 Zones (suggested streaming regions)

1. **Koomankavu & the footpath** (intro/tutorial walk — recreate Ravi's arrival: sherbet shack, embankment lane, tulsi valley, climb, first reveal of red tiles + Chetali).
2. **Village core** (square, banyan, teashop/load-rest, tailor, Maimoona's shop, madrassa, lanes, houses).
3. **School & lotus pond** (player home; outskirts).
4. **The brook & paddies** (screw pines, ridge, dragonfly meadows).
5. **Mosque ring & marshes** (living mosque + graveyard; the twelve ruins as a desolate circuit; Mosque of the King + Araby tank — the "haunted" zone).
6. **Chetali** (foothills → thicket slopes → beehive cliff (inaccessible, view only) → summit: rock minarets, crypt, pool).
7. **Beyond the ridge** (rail track, owl grove, teak forest, fugitive village).
8. Optional far zones as vistas or cut-scenes: Kozhanasseri, Palghat town, the dam lake.

### 10.2 Systems that express the book

- **Day/night cycle with mythic hours**: noon (mirage shimmer, Kalpaka-husk apparitions drifting if the player gazes up long enough, kabandha hour at the tank), sunset (homing parrots, god-glimpses in twilight), night (kerosene wicks, fibre torches as the player's light source, fireflies, phosphorescent tank, hoofbeats in the wind on the pass), Morning Star pre-dawn, cock-crow ending "the hour of enchantment."
- **Weather states**: dry summer heat-haze → pre-monsoon storm (the great wind, thatches flying) → monsoon "dome of white opacity" → post-rain dew and shine. The Maniyan's call as rain herald.
- **The muezzin's call** as the world clock (five calls structure the day).
- **Dragonfly mechanic**: dragonflies as collectible/contemplative "memories of the dead" — approach one and hear a whispered fragment of a Khasak story (the novel's tales: the spore-sisters and the Champaka, Devaki's rebirth, the tamarind Devi, the founding cavalcade, the mosque-building deities and the false roosters…).
- **Storyteller NPCs**: the mullah (saga of Khasak in the madrassa), Madhavan Nair (walks), the Pandarams (tales of the Tamil country), Aliyar's teashop gossip, children's lore (hedge lizard, water demon, spiders' karma).
- **Light sources**: kerosene wick lamps, lanterns, pendent shop lamp, palm-fibre torches, oil lamps at rituals — no electric light anywhere.
- **Forbidden/awe spaces**: the beehive cliff (never climbable), the exact crypt (never findable), the Araby tank at noon/night (dread aura), the tamarind canopy (lichen + ants).

### 10.3 Palette & art direction (from the text)

- Greens of paddy and "dense greenery," **red roof-tiles**, black palmyra silhouettes, yellow-grass slopes, blue-flowered Krishna Kanti carpets, purple lotus, scarlet screw-pine flame along water, chalkstone white patches, laterite/loam reds, "fading vermilion" horizons, "luminous blue" gravestone nights, gold mirage at noon, cloud-blue smoke of scrub fires, turmeric-and-charcoal wall slogans, tinsel crowns, the red flag and red berets as rare bright accents.
- Texture keywords: moss-softened brick, riven bark, mildew, thatch (fresh gold vs. rotting grey), glazed mud floors, stucco warm in sunset, sodden marsh banks, sharp quartz and slippery rock, dust on long-untouched objects.

### 10.4 Fidelity rules

- Khasak is **fictional** (modelled on Thasarak village). Keep the place mythic, not documentary.
- Nothing modern intrudes except: the rural bus at Koomankavu, the distant train, a borrowed bicycle, the dam machinery far away, the Inspector's peon with his brass medallion. These should feel like intrusions from another world — exactly as the book frames them.
- The supernatural is **never confirmed on screen**: hoofbeats in wind, a flower-rain that might be a gust, a shape at the tank that might be mist. Khasak's truth is plural — "Many truths make the big truth."

---

## 11. One-Paragraph Pitch (mood anchor)

*You arrive on the last bus to a dozen shacks on stilts, and walk six miles through tulsi-scented valleys as the east wind rises in the palms. Red tiles gleam through green; behind the village a rock-crowned mountain hangs its forbidden beehives over the paddies. By day you wander a square shaded by a great banyan — tea steam, a sewing machine, a gossip folded on a granite load-rest — past a lotus pond framed purple in a schoolroom window, along a brook aflame with screw-pine, over a ridge where a million dragonflies carry the memories of the dead. Twelve ruined mosques ring the village, stagnant with infinite time; a haunted tank glows at night; a cretin walks a green dragonfly on a leash of yarn. At dusk the parrots stream home, kerosene wicks star the dark, fibre torches pulse across the fields like stricken spaceships — and on the wind off the pass, if you listen in grace, the unsteady hoofbeats of a dead horse still canter to the rescue of the lost.*
