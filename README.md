# Kombinacija Stylov

## IDEJA

Sprva naj bo to aplikacija/web program, ki ti naredi tvojo novo garderobo. 

Na začetku moraš ugotovit sploh kakšna je primerna garderoba za posameznega človeka:
(en bankir definitivno ne bo imel iste garderobe kot delavec v fabrki)...


Zato moraš človeka spraševat da vidiš kakšen style mu je sploh všeč...

Torej sem si zamislil da imaš ti različne kvize glede na Kategorijo oblačenja (ko se bo delal kviz za vsakega človeka ob kategorijo oblačenja čim bolj realno napisat za katere priložnosti je ta kategorija najbolj primerna):


- Elegant 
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
In ti da 15 primerjav in v vsaki je ena od unih gor navedenih. In potem ugotoviš kater style je posamezniku najbolj všeč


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
          "Navy",
          "Light Grey"
        ],
        "jeans": [
          "Light Blue",
          "Medium Blue"
        ],
        "shoes": [
        "Brown Suede Loafers",
        "Dark Brown Loafers",
        "Dark Blue Canvas Shoes",
        "White Leather Sneakers",
        "All Stars White Leather"
      ],

      },
      "winter": {
        "shoes": [
        "Brown Derby",
        "Chelsea Boots",
        "Brown Boots"
      ]

      }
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