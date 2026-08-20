# Kombinacija Stylov

## IDEJA

Sprva naj bo to aplikacija/web program, ki ti naredi tvojo novo garderobo. 

Na začetku moraš ugotovit sploh kakšna je primerna garderoba za posameznega človeka:
(en bankir definitivno ne bo imel iste garderobe kot delavec v fabrki)... to bi recimo bil en flow aplikacije... in potem mu na koncu predlaga garderobo.
kako bi ta kviz potekal morem pa še razmislit


Torej sem si zamislil da imaš znotraj kviza ti različne manjše kvize glede na Kategorijo oblačenja (ko se bo delal kviz za vsakega človeka ob kategorijo oblačenja čim bolj realno napisat za katere priložnosti je ta kategorija najbolj primerna):


- Elegant - problem pri vseh teh je da je to res preveč razčlenjeno. 
    - summer (nerabiš vseh teh stylov ampak vzamem recimo 4-5 najbolj značilnih)
        - Italian Riviera
        - French Riviera
        - Mediterranean Resort
        - Quiet Luxury
        - British Summer
        - Ivy Summer
        - Safari
        - Coastal Grandfather
    - winter (nerabiš vseh teh stylov ampak vzamem recimo 4-5 najbolj značilnih)
        - British Gentleman
        - Italian Sartorial
        - Scandinavian Minimal
        - Quiet Luxury
        - Ivy
        - American Heritage
        - Alpine Luxury
        - Parisian
- Casual (malce težje ker je nekoliko drugačen problem, ni tako ločljivih šol oblačenja - tuki bo problem ziher) 
    - summer
        - Minimal
        - Smart Casual
        - Mediterranean Casual
        - Coastal Casual
        - Preppy
        - Streetwear
        - Athleisure
        - Gorpcore
    - winter
        - Minimal
        - Smart Casual
        - Scandinavian
        - Heritage / Workwear
        - Ivy
        - Streetwear
        - Luxury Casual
        - Gorpcore



Kako potem potekajo kvizi za vsako katerogijo. Imaš kviz za summer elegant recimo..
In ti da 15 primerjav in v vsaki je ena od unih gor navedenih. In potem ugotoviš kater style je posamezniku najbolj všeč. 


Potem na koncu te recimo še vpraša, če imaš kaj svojih oblačil in daš notri. In potem ti naredi nek json tvoje garderobe. 




Oblačila potem se nekako tako kategorizirajo: Naredi se json

In potem imaš input in vpišeš notri: poletje 30stopinj , delovni dan na banki, potem na bus in domov... In on ti vrže izglede ven in ob vsakem izkledu ti napiše ketera oblačila in ti tudi poimenuje slog (tuscany, portofino, smart summer - poimenuje ti tako da je podmnožica unega stila ki si ti najbolj.)    

```json
{
  "wardrobe": {
    "home": {
      "summer": [
        "3x T-shirt",
        "2x Shorts",
        "1x Tank top"
      ],
      "winter": [
        "3x T-shirt",
        "2x Sweatpants",
        "2x Hoodie",
        "1x Fleece"
      ]
    },
    "sport": {
      "summer": [
        "Gym T-shirts",
        "Gym Shorts",
        "Running outfit",
        "Running shoes"
      ],
      "winter": [
        "Long sleeve compression",
        "Training joggers",
        "Running jacket",
        "Training shoes"
      ]
    },
    "casual": {
      "summer": [
        "3x T-shirt",
        "2x Polo",
        "2x Chino Shorts",
        "1x Light Jeans",
        "White Sneakers"
      ],
      "winter": [
        "3x T-shirt",
        "2x Knit Polo",
        "2x Jeans",
        "2x Chinos",
        "2x Sweaters",
        "White Sneakers"
      ]
    },
    "elegant": {
      "summer": {
        "shirts": [
          "First White",
          "Second White",
          "Light Blue Strips",
          "Light Blue Thin Strips",
          "Olive"
        ],
        "polos": [
          "First White",
          "Second White",
          "Navy",
          "Beige",
          "Olive",
          "Light Blue"
        ],
        "blazers": [
          "Navy Hopsack",
          "Beige Linen",
          "Tobacco",
          "Light Grey Fresco"
        ],
        "waistcoats": [
          "Beige Linen",
          "Tobacco Linen"
        ],
        "dressTrousers": [
          "Cream",
          "Beige",
          "Stone",
          "Light Grey Fresco",
          "Navy Tropical Wool"
        ],
        "chinos": [
          "Beige",
          "Stone",
          "Olive",
          "First Navy",
          "Second Navy",
          "Light Grey"
        ],
        "jeans": [
          "Light Blue",
          "Medium Blue"
        ],
        "shoes": [
        "Dark Blue Canvas Shoes",
        "Stan Smith White",
        "All Stars White Leather"
      ],

      },
      "winter": {
        "plasci-bunde": [
        "Navy Wool Coat",
        "Camel Wool Coat",
        "Peacoat",
        "Trench Coat",
        "Leather Gloves"
      ],
        "shoes": [
        "Brown Derby",
        "Chelsea Boots",
        "Brown Boots"
      ]

      }
    },

    "business": {
      "suits": [
        "Navy Suit",
        "Mid Grey Suit",
        "Charcoal Suit",
        "Light Grey Suit"
      ],
      "shirts": [
        "2x White Poplin",
        "2x Light Blue Poplin",
        "1x Blue Stripe"
      ],
      "ties": [
        "Navy Grenadine",
        "Burgundy Grenadine",
        "Brown Silk",
        "Navy Knit"
      ],
      "pocketSquares": [
        "White Linen",
        "White Cotton"
      ],
      "shoes": [
        "Black Oxford",
        "Dark Brown Oxford",
        "Dark Brown Derby"
      ],
      "belts": [
        "Black Leather",
        "Dark Brown Leather"
      ],
    },


    "belts": [
      "Medium Brown Leather",
      "Dark Brown Leather",
      "Brown Suede",
      "Beige Woven"
    ],
    "watches": [
      "Dress Watch",
      "Everyday Watch",
      "Sports Watch"
    ],
    "accessories": {
      "pocketSquares": [
        "White Linen",
        "Light Blue",
        "Navy",
        "Brown",
        "Olive",
        "Burgundy"
      ],
      "sunglasses": [
      "Black",
      "Havana / Tortoise"
      ],
      "bandanas": [
        "White",
        "Navy",
        "Olive",
        "Brown"
      ],
      "scarves": [
        "Lightweight Linen",
        "Wool"
      ],
      "hats": [
        "Panama Hat",
        "Wool Cap"
      ]
    }
  }
}

```

## andros nasveti

App ti ponudi N moznosti za outfit style ki si carica zeli (sport, casual, fancy…) oziroma lahko nekaj opcij za kaksno priloznost rabi outfit. Potem generira N outfitov glede na sliko, ki jo carica poda od sebe.

Zraven imamo lahko se parametre: budget, stevilo oblacil…
Carica lahko izbere nek kos oblacila, ki je je vsec in ima opcijo “generate matching outfit”. Aplikacija na podlagi izbranega kosa oblacila generira N matching outfitov
Lahko so v aplikaciji tudi linki do posameznih priporocenih kosov oblacil
Lahko si shranis outfit ali kos oblacila kot favourite



# ai nasveti za sestavljanje garderobe

kategorije

| Stopnja | Predlagano ime         | Tipične situacije                                          | Primeri                                              |
| ------- | ---------------------- | ---------------------------------------------------------- | ---------------------------------------------------- |
| 1       | Relaxed / Home         | doma, sprehod, bližnja opravila, potovanje                 | trenirka, majica, pulover, udobne superge            |
| 2       | Everyday Casual        | trgovina, kava, vsakodnevna služba, opravki                | jeans, chino hlače, polo, overshirt, superge         |
| 3       | Smart Casual / Refined | pisarna, večerja, dogodki, zmenek, praznovanje             | elegantne hlače, srajca, pletenina, blazer, loaferji |
| 4       | Business Formal        | pomembni sestanki, predstavitve, formalni poslovni dogodki | obleka, formalna srajca, kravata, usnjeni čevlji     |

---

### Oblačilo naj ne pripada samo eni kategoriji
```json
{
  "name": "Navy chino hlače",
  "formality_min": 2,
  "formality_max": 3,
  "seasons": ["spring", "summer", "autumn"],
  "categories": ["bottom"],
  "colors": ["navy"],
  "fit": "slim",
  "materials": ["cotton"],
  "situations": ["everyday", "office", "dinner"],
  "compatible_styles": ["minimal", "italian", "classic"]
}
```

Tako lahko iste hlače uporabiš v casual outfitu:

navy chino + bela majica + bele superge

ali v bolj elegantnem:

navy chino + svetlo modra srajca + siv blazer + rjavi loaferji.

To uporabniku pomaga zgraditi bolj učinkovito garderobo in zmanjša število kosov, ki jih mora kupiti.

## 1. funkcionalnost Kako bi sestavil začetni kviz ki zgradi garderobo

#### Osnovne življenjske potrebe

Uporabnik naj gre skozi naslednji proces:
```
1. Osnovni podatki
2. Relaxed / Home kviz
3. Casual kviz
4. Smart Casual / Elegant kviz
5. Business Formal kviz
6. Vprašanja o življenjskem slogu
7. Izračun slogovnega profila
8. Generiranje priporočene garderobe
```
Napredek bi shranjeval po posameznih sklopih. Uporabniku tako ni treba vsega izpolniti naenkrat.
Napredek bi shranjeval po posameznih sklopih. Uporabniku tako ni treba vsega izpolniti naenkrat.


#### Štirje ločeni slogovni profili

```
Splošni slog:
Modern Italian Minimal

Relaxed / Home:
Minimal relaxed

Casual:
Italian casual z minimalističnim vplivom

Smart Casual:
Italian smart casual

Business:
Modern classic
```
### Vsak mini-kviz naj vsebuje deset primerjav
Morda bi kviz naredil še rahlo daljši ker recimo če daš ti v eni primerjavi samo potem če on tam označi enkrat je to konec.. In kako še shendlati za zimo? 
Relaxed home kviz:

| Primerjava       | Outfit A              | Outfit B             | Outfit C              |
| ---------------- | --------------------- | -------------------- | --------------------- |
| 1. Kroj          | slim                  | regular              | relaxed               |
| 2. Osnovni slog  | minimalističen lounge | athleisure           | casual rugged         |
| 3. Spodnji del   | slim joggers          | ravne bombažne hlače | relaxed sweatpants    |
| 4. Zgornji del   | basic majica          | pleten pulover       | hoodie                |
| 5. Barve         | nevtralne             | zemeljske            | izrazite              |
| 6. Vzorci        | brez vzorcev          | subtilen vzorec      | grafika oziroma napis |
| 7. Obutev        | čiste superge         | športne superge      | robustnejši čevlji    |
| 8. Slojenje      | brez slojev           | overshirt            | hoodie in jakna       |
| 9. Material      | lahek bombaž          | mehka pletenina      | tehnični material     |
| 10. Celoten vtis | urejeno sproščen      | športen              | zelo udoben           |



Casual kviz:

| Primerjava      | Outfit A               | Outfit B             | Outfit C                      |
| --------------- | ---------------------- | -------------------- | ----------------------------- |
| 1. Kroj         | slim                   | regular              | relaxed                       |
| 2. Slog         | minimalističen         | italijanski casual   | streetwear                    |
| 3. Hlače        | jeans                  | chino                | cargo oziroma relaxed hlače   |
| 4. Zgornji del  | majica                 | polo                 | casual srajca                 |
| 5. Zunanji sloj | bomber                 | overshirt            | casual blazer                 |
| 6. Obutev       | minimalistične superge | loaferji             | robustnejše superge ali boots |
| 7. Barve        | nevtralne              | zemeljske            | izrazite                      |
| 8. Vzorci       | brez vzorcev           | subtilni vzorci      | opaznejši vzorci              |
| 9. Slojenje     | zelo preprosto         | premišljeno slojenje | izrazitejše slojenje          |
| 10. Urejenost   | zelo sproščeno         | uravnoteženo         | bolj urejeno                  |

Tukaj lahko uporabnik pokaže, ali je njegov casual bolj:

jeans in superge;
chino hlače, polo in loaferji;
streetwear oziroma relaxed fit;
minimalistična capsule garderoba.


Smart Casual / Elegant kviz

Tu preverjaš predvsem sprezzaturo, tailoring, materiale in kombiniranje elegantnih kosov.

| Primerjava       | Outfit A           | Outfit B            | Outfit C                         |
| ---------------- | ------------------ | ------------------- | -------------------------------- |
| 1. Kroj          | slim tailoring     | regular tailoring   | relaxed tailoring                |
| 2. Slog          | minimal classic    | Italian sprezzatura | contemporary elegant             |
| 3. Blazer        | strukturiran       | rahlo strukturiran  | nestrukturiran                   |
| 4. Zgornji del   | formalna srajca    | pleten polo         | odprta lanena srajca             |
| 5. Hlače         | klasične volnene   | chino               | hlače z višjim pasom in gubicami |
| 6. Obutev        | derby ali oxford   | loaferji            | elegantne superge                |
| 7. Barve         | navy in siva       | bež in zemeljske    | izrazite kombinacije             |
| 8. Vzorci        | popolnoma čisto    | subtilni vzorci     | izrazite teksture in vzorci      |
| 9. Kontrast      | tonska kombinacija | srednji kontrast    | močan kontrast                   |
| 10. Celoten vtis | poslovno urejen    | sproščeno eleganten | modno izrazit                    |



Business Formal kviz

| Primerjava       | Outfit A            | Outfit B                  | Outfit C                   |
| ---------------- | ------------------- | ------------------------- | -------------------------- |
| 1. Kroj obleke   | slim                | regular                   | relaxed modern             |
| 2. Poslovni slog | konservativen       | modern classic            | italijanski business       |
| 3. Konstrukcija  | močno strukturirana | zmerno strukturirana      | mehkejša konstrukcija      |
| 4. Barva obleke  | navy                | charcoal                  | svetlejša oziroma sezonska |
| 5. Srajca        | bela                | svetlo modra              | subtilen vzorec            |
| 6. Kravata       | klasična            | teksturirana              | brez kravate               |
| 7. Čevlji        | oxford              | derby                     | loaferji                   |
| 8. Vzorci obleke | brez vzorca         | subtilne črte ali karo    | izrazitejši vzorec         |
| 9. Dodatki       | brez dodatkov       | žepni robček              | robček in drugi dodatki    |
| 10. Celoten vtis | avtoritativen       | dostopen in profesionalen | elegantno sproščen         |


---
največji problem je če so primerjave preveč različne

Recimo:

prvi ima slim kroj, navy barvo in superge;
drugi ima regular kroj, bež barvo in loaferje;
tretji ima relaxed kroj, zeleno barvo in boots.

Ko uporabnik izbere drugega, ne veš, ali je izbral:

regular kroj;
bež barvo;
loaferje;
ali celoten italijanski videz.

Zato naj ena primerjava primarno preverja eno lastnost, druge stvari pa naj bodo čim bolj podobne. Ali pa če osebi pač poveš pri tej primerjavi se osredotoči na fit. Ali pa pri tej primerjavi se osredotoči na hlače. 

#### sistem označevanja outfitov

Vsak outfit ima v ozadju vrednosti, seveda za vsak kviz posebej:

```
{
  "id": "smart_casual_outfit_17",
  "category": "smart_casual",
  "traits": {
    "fit_slim": 0.2,
    "fit_regular": 0.8,
    "fit_relaxed": 0.0,

    "style_minimal": 0.3,
    "style_italian": 0.9,
    "style_contemporary": 0.4,

    "palette_neutral": 0.6,
    "palette_earthy": 0.9,
    "palette_bold": 0.1,

    "structure_structured": 0.1,
    "structure_unstructured": 0.9,

    "patterns_clean": 0.7,
    "patterns_subtle": 0.6,
    "patterns_bold": 0.0
  }
}

```
Po desetih primerjavah dobiš recimo nekako to:

```
{
  "fit": {
    "slim": 32,
    "regular": 61,
    "relaxed": 7
  },
  "style": {
    "minimal": 30,
    "italian": 58,
    "contemporary": 12
  },
  "palette": {
    "neutral": 44,
    "earthy": 42,
    "bold": 14
  },
  "structure": {
    "structured": 18,
    "semi_structured": 27,
    "unstructured": 55
  }
}

```
iz tega dobiš če želiš ustvariš še:
Recimo casual stil tvoj je:
```
Prednostni kroj:
regular-slim

Primarni slog:
Italian

Sekundarni slog:
Minimal

Barvna usmeritev:
nevtralne in zemeljske barve

Konstrukcija:
pretežno nestrukturirana

```
####

vprašanja ki jih ne moreš dobiti iz kviza:

Življenjski slog

Namesto da uporabnika neposredno vprašaš po odstotkih, ga vprašaj po dejanskih navadah:

Koliko dni tedensko običajno delaš od doma?

Koliko dni tedensko hodiš v pisarno?

Kako pogosto imaš formalne poslovne sestanke?

Kako pogosto se udeležuješ večerij, praznovanj ali dogodkov?

Koliko prostega časa preživiš:
- doma,
- po mestu,
- v naravi oziroma zunaj?

Aplikacija nato sama oceni razmerje kategorij.

Dress code

Uporabniku lahko pokažeš konkretne možnosti:

Kakšen je običajen dress code v tvoji službi?

- Ni dress codea
- Casual
- Smart casual
- Business casual
- Business formal
- Uniforma oziroma predpisana oblačila

Dodaj še:

Ali želiš biti običajno oblečen bolj sproščeno, enako ali nekoliko bolj urejeno od sodelavcev?

To vprašanje je lahko zelo uporabno pri generiranju garderobe.

Vzdrževanje
Kako pogosto običajno pereš oblačila?

- Večkrat na teden
- Enkrat na teden
- Na 10–14 dni

Koliko časa želiš nameniti vzdrževanju?

- Čim manj
- Občasno likanje mi ne predstavlja težave
- Pripravljen sem skrbeti tudi za občutljive materiale

Iz tega lahko določiš, koliko smisla imajo:

lanene srajce;
volna;
oblačila za kemično čiščenje;
občutljive pletenine;
materiali, ki se močno mečkajo.
Proračun

Ne bi vprašal samo po skupnem proračunu. Bolj uporabna so tri vprašanja:

Koliko želiš trenutno nameniti izgradnji garderobe?

Koliko običajno želiš plačati za posamezen kos?

Ali želiš garderobo zgraditi:
- čim hitreje,
- v naslednjih 6 mesecih,
- postopoma v enem ali dveh letih?

To potem tudi pripomore da mu aplikacija pomaga garderobo graditi pocasi:
Da mu aplikacija rece: najbolj pomembno je da kupis to. Potem čez čas to, še čez čas to in opcijsko če boš kdaj hotel še to.

Tako lahko aplikacija pripravi vrstni red nakupov.


rezultat je:
15 % relaxed
35 % casual
40 % smart casual
10 % business formal




#### in potem končni slogovni profil

Splosni profil:

```
Primarni slog:
Italian modern classic

Sekundarni slog:
Minimal

Prednostni kroj:
Regular-slim

Barvna usmeritev:
Nevtralne in zemeljske barve

Stopnja izrazitosti:
Zadržana z občasnimi izrazitejšimi detajli

Vzdrževanje:
Srednje zahtevna garderoba
```


profil po vsaki od stirih kategorij:


```
RELAXED / HOME

Slog:
Minimal relaxed

Kroj:
Regular in udoben

Barve:
Siva, navy, bela, olivna

Prednostni kosi:
Čiste majice, ravne jogger hlače, crewneck puloverji
```



```
CASUAL

Slog:
Italian casual z minimalističnim vplivom

Kroj:
Regular-slim

Barve:
Navy, bež, bela, olivna

Prednostni kosi:
Chino hlače, polo majice, casual srajce, overshirts,
minimalistične superge

```




```
SMART CASUAL

Slog:
Italian sprezzatura

Kroj:
Regular-slim, nekoliko višji pas hlač

Konstrukcija:
Nestrukturirani blazerji

Materiali:
Lan, bombaž, teksturirana volna, pletenine

Obutev:
Loaferji in elegantne usnjene superge

```


```
BUSINESS

Slog:
Modern classic

Kroj:
Regular-slim

Barve:
Navy, charcoal, svetlo modra in bela

Konstrukcija:
Zmerno strukturirana

Obutev:
Temno rjavi derby ali oxford čevlje

```




#### kako potem nastane narderoba iz profila

```
Življenjske potrebe
×
slogovne preference
×
podnebje
×
pogostost pranja
×
proračun
×
želeno število outfitov
=
priporočena garderoba
```

```
20 % relaxed
35 % casual
40 % smart casual
5 % business
```

aplikacija ne sme preprosto ustvariti štirih ločenih seznamov. Najprej izbere večnamenske kose.


Na primer navy chino hlače lahko štejejo kot:

```
Casual: da
Smart casual: da
Business casual: pogojno
```





Najprej ugotoviš, kaj uporabnik dejansko potrebuje:

koliko dni na teden dela od doma;
kakšen dress code ima v službi;
kako pogosto ima poslovne sestanke;
koliko prostega časa preživi doma, v mestu ali zunaj;
kako pogosto hodi na večerje, dogodke in praznovanja;
koliko časa želi nameniti likanju in vzdrževanju oblačil;
kako pogosto pere oblačila;
kakšen proračun ima;
podnebje oziroma kraj bivanja.

Vprašanje o odstotkih je dobro, vendar uporabnik morda težko oceni:

25 % home, 35 % casual, 30 % elegant, 10 % business.

Lažje bi bilo vprašati po številu dni oziroma priložnosti:

Koliko dni na teden običajno potrebuješ casual outfit?

Kolikokrat mesečno imaš pomemben poslovni sestanek?

Aplikacija lahko potem sama izračuna približne odstotke.

#### Vizualni kviz za slog

Tvoja ideja s tremi outfiti je uporabna. Prikazal bi tri približno enako formalne outfite in vprašal:

Katerega bi najraje oblekel?

Pomembno je, da primerjava res preverja eno lastnost. Na primer:

slim proti regular proti relaxed fit;
minimalistično proti italijansko proti streetwear;
nevtralne proti zemeljskim proti bolj izrazitim barvam;
superge proti loaferjem proti robustnejšim čevljem;
strukturiran proti nestrukturiran blazer;
vzorci proti popolnoma čistim kosom.

Ne bi vedno primerjal popolnoma različnih outfitov, ker potem ne veš, kaj je bilo uporabniku dejansko všeč. Lahko mu je všeč barva prvega, kroj drugega in čevlji tretjega.

Za vsako stopnjo formalnosti verjetno ne potrebuješ popolnoma ločenega dolgega kviza. Boljša možnost bi bila:

splošni vizualni kviz;
nekaj dodatnih vprašanj za casual;
nekaj dodatnih vprašanj za smart casual;
business del samo za uporabnike, ki ga potrebujejo.

#### Praktične preference

Vizualni okus ni dovolj. Nekdo lahko izbere outfit z loaferji, vendar v resničnem življenju noče nositi ničesar drugega kot superge.

Zato vprašaj tudi:

katerih kosov nikoli ne bi nosil;
katere kose že rad nosi;
ali ima raje oprijeta ali udobnejša oblačila;
ali želi izstopati ali biti nevpadljiv;
koliko različnih barv želi;
koliko časa želi porabiti za izbiro outfita;
ali želi manjšo capsule wardrobe ali večjo garderobo.

### Rezultat kviza naj bo slogovni profil

```
Primarni slog: Italian smart casual
Sekundarni slog: Minimal classic

Kroji:
- regular-slim
- nestrukturirani blazerji
- nekoliko višji pas hlač

Barve:
- navy
- bež
- siva
- olivna
- bela

Materiali:
- volna
- bombaž
- lan
- suede

Formalnost:
- 15 % relaxed
- 35 % casual
- 40 % smart casual
- 10 % business formal
```

Uporabnik naj lahko posamezne dele ročno spremeni. AI lahko okus dobro približa, ne more pa vedno vedeti, ali se bo človek v določenem kosu res počutil udobno.


### Kako generirati priporočeno garderobo

Priporočena količina oblačil ne sme biti odvisna samo od odstotka časa. Upoštevati mora tudi:

pogostost pranja;
menjavanje letnih časov;
koliko outfitov želi ponavljati;
službeni dress code;
proračun;
ali že ima oblačila;
kako minimalistično garderobo želi.

Na primer, dva uporabnika lahko oba nosita casual oblačila 50 % časa. Prvi pere enkrat tedensko in želi capsule wardrobe. Drugi pere na dva tedna in ne želi ponavljati outfitov. Potrebujeta različno količino oblačil.

Rezultat bi lahko bil razdeljen na tri ravni:

#### Osnovni kosi

Kosi, ki jih uporabnik potrebuje najprej:

5–7 majic;
2 chino hlač;
1 jeans;
2 pletenin;
1 prehodna jakna;
2 para čevljev.

#### Dopolnilni kosi
Kosi, ki povečajo število kombinacij:

overshirt;
polo majice;
dodatne hlače;
loaferji;
blazer.

#### Opcijski kosi
Kosi za manj pogoste situacije:

obleka;
kravata;
formalni plašč;
večerni ali izrazitejši kos.

Tako uporabnik ne dobi seznama 45 izdelkov in občutka, da mora vse kupiti takoj.
to je dejansko pomembno ja... to morem naredit tako!



### Wardrobe builder
fajn bi bilo upoštevati tudi kaj uporabnik že ima. 
In uporabnik to lahko tudi napiše in potem ai nekako prilagodi garderobo če se le da in mu da povratno infomacijo..



## 2. funkcionalnost

Ta del je zelo smiseln in je lahko glavna funkcija, zaradi katere se uporabnik vrača v aplikacijo.

Uporabnik lahko zjutraj napiše: Danes grem v službo, kjer nimam sestankov. Po službi grem na pijačo v center. Veliko bom hodil in zvečer bo hladneje.

```
Priložnost: služba + pijača
Formalnost: casual / smart casual
Udobje: visoka prioriteta
Aktivnost: veliko hoje
Trajanje: cel dan
Večer: hladneje
```


Nato mora upoštevati še:

vreme;
temperaturo zjutraj in popoldne;
dež in veter;
oblačila v uporabnikovi garderobi;
kaj je trenutno čisto;
kaj je uporabnik nosil zadnje dni;
barvno kompatibilnost;
stopnjo formalnosti;
njegove slogovne preference.

Rezultat naj ne bo samo en outfit. Prikazal bi tri:

Najvarnejša izbira – najbolj praktičen outfit.
Bolj urejena izbira – nekoliko bolj eleganten.
Bolj sproščena izbira – poudarek na udobju.

```

Outfit 1 – ai mu da tudi ime ki je zanimivo

Navy chino hlače
Bela bombažna majica
Bež overshirt
Bele usnjene superge
Navy prehodna jakna

Zakaj deluje:
Dovolj urejeno za službo, vendar udobno za hojo. Overshirt lahko
zvečer uporabiš kot dodaten sloj.

in prikaže sliko

```


AI naj ne izbira vsega sam!
Najboljša rešitev bi bila kombinacija pravil in AI-ja.

Najprej običajna programska logika filtrira:

samo oblačila, ki jih uporabnik ima;
samo primerna za vreme;
samo čista oziroma razpoložljiva;
primerno formalnost;
kompatibilne barve;
ustrezne vrste kosov.

Šele nato AI iz najboljših kombinacij izbere in razloži tri outfite.

To je bolj zanesljivo, kot da AI-ju samo podaš seznam garderobe in rečeš, naj nekaj sestavi. Jezikovni model bi sicer lahko priporočil kos, ki ga uporabnik nima, ali kombinacijo, ki ni primerna za temperaturo.

```
Uporabnikov opis dneva
        ↓
AI razume situacijo
        ↓
Pravila filtrirajo garderobo
        ↓
Algoritem sestavi možne kombinacije
        ↓
AI razvrsti in pojasni najboljše tri
        ↓
Uporabnik izbere in poda povratno informacijo


```
to že razumem ampak če daš programsko logiko potem moraš tudi pri oblačilih dati v json dosti parametrov.

## Najpomembnejša vrednost aplikacije


Tvoj produkt bi moral odgovarjati na tri konkretna vprašanja:

Kaj sploh potrebujem v svoji garderobi?

Kaj mi manjka in kaj že imam dovolj?

Kaj naj danes oblečem iz oblačil, ki jih že imam?

Prva funkcija uporabniku zgradi sistem. Druga mu prepreči nepotrebne nakupe. Tretja pa ustvari vsakodnevno uporabnost.

Najboljša končna struktura aplikacije bi bila:
```
Moj slog
Moja garderoba
Zgradi garderobo
Današnji outfit
Manjkajoči kosi
Zgodovina outfitov

```

## competition
https://whering.co.uk/

https://www.myindyx.com/


## 30.7.2026
zakaj sem json tako naredil kot sem -> ker tezko razvrstis na letni cas in na nivo elegance. Ker neba oblacila spadajo v vec kategorij, tako da en nested array karkoli ni ravno dobro. Sem probal in tisto res ni kul in je tole boljse

Zdej to kar je je za moske, se za zenske je treba


Poleg tega pa se pac naredi neka tabela oblacil ki je bolj pregledna. 

Morda bi le nme id color bilo smiselno nekako posodobit. Recimo da je description 

Tukaj je pomembno da dobro nardim ker to so temelji. In iz teh temeljev bom potem gradil naprej app..

In tudi kvizi in to bodo potem pripomogli da zgradijo garderobo... Iz kviza se bo potem naredil en velik prompt ki bo sel aiju in bo ai potem zgradil tak waredrobe.json za osebo


in potem ko bo oseba dala prompt bo ai po temu waredrobe.json naredil 


## 1. avgust 2026

Ce imas ti kviz recimo leasure summer in uporabnik samo klika kater mu je vsec, potem bos predvsem dobil ven en style in to ni v redu.. Ti mores to se razclenit da dobis celovito podobo kaj je uporabniku vsec..

Recimo Casual Summer.
  - Osnovni slog
    - minimalisticni 
    - preppy
    - sporty
    - relaxed mediteranian
    Tukaj uporabnik zbira le slog ne pa avtomaticno barve
    Torej vsi stili imajo navy bel ali bez barvo. Vsi imajo priblizno regular fit

  - Barvna paleta
    - nevtralne: bela, siva, navy,
    - zemeljske: olivna, rjava, bež,
    - hladne: modra, svetlo modra, siva,
    - bolj izrazite: zelena, bordo, pastelne barve.

    Tukej ugotavljaš le barvo

  - fit in silhueta
    - slim,
    - regular,
    - relaxed,
    - oversized.

  - detajli in izraznost
    - enobarvno proti vzorcem,
    - nizki proti visokemu kontrastu,
    - zelo čist outfit proti dodatkom,
    - klasični proti bolj trendovskim kosom.

    Na primer:

    - popolnoma nevtralen outfit,
    - outfit z vzorčasto srajco,
    - outfit z izrazitejšimi supergami,
    - outfit z dodatki, uro, sončnimi očali ali torbo.

  - Končen kviz kjer mu pokažeš kaj si ugotovil
  
      Tukaj se mora on težko odločit ker je vse to kar je izbral pač tukaj

  REZULTAT:

  Tvoj Casual Summer profil:

    45 % minimalističen
    30 % Mediterranean
    20 % preppy
    5 % streetwear


        | Lastnost   | Rezultat                         |
    | ---------- | -------------------------------- |
    | Fit        | regular z rahlo relaxed silhueto |
    | Barve      | navy, bela, bež in olivna        |
    | Kontrast   | nizek do srednji                 |
    | Vzorci     | predvsem enobarvni kosi          |
    | Obutev     | čiste superge in lahki loaferji  |
    | Formalnost | sproščeno, vendar urejeno        |


    Ali pa celo tako:
    {
  "category": "leisure",
  "season": "summer",
  "styleProfile": {
    "mediterranean": 0.45,
    "minimalist": 0.30,
    "preppy": 0.20,
    "streetwear": 0.05
  },
  "colorProfile": {
    "navy": 0.92,
    "white": 0.88,
    "beige": 0.83,
    "olive": 0.71,
    "lightBlue": 0.65,
    "brown": 0.52,
    "black": 0.31,
    "brightRed": 0.08
  },
  "fitProfile": {
    "slim": 0.25,
    "regular": 0.91,
    "relaxed": 0.68,
    "oversized": 0.12
  },
  "patternProfile": {
    "plain": 0.90,
    "striped": 0.58,
    "checked": 0.22,
    "graphic": 0.09
  },
  "formality": {
    "veryRelaxed": 0.35,
    "refinedLeisure": 0.88,
    "smartCasual": 0.61
  },
  "preferredItems": {
    "polo": 0.86,
    "linenShirt": 0.81,
    "plainTshirt": 0.73,
    "tailoredShorts": 0.79,
    "drawstringTrousers": 0.65,
    "cargoShorts": 0.16
  },
  "preferredShoes": {
    "minimalSneakers": 0.88,
    "loafers": 0.69,
    "sportSneakers": 0.37,
    "sandals": 0.21
  }
}


Algoritem:

1. ugotovi okus za vsako kategorijo in sezono
2. ugotovi pogostost uporabe
3. dobiš profil za summer leasure 
4. globalne preference
5. poišči kose, ki pokrivajo več kategorij
6. dodaj specifične kose za manjkajoče potrebe
7. iz teh kosov sestavi čim več uporabnih outfitov


## andro chat 
1- poberes paramatre od posameznika -> ai -> json garderoba (izdelava garderobe)
2- prompt -> ai -> outfiti (izdelava outfita za ta dan)
