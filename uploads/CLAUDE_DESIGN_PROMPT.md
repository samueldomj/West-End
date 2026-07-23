# Dallas West End Historic District — Claude Design Brief

## INSTRUCCIÓN PRINCIPAL

Diseña un sitio web **completo y producción-ready** para el **Dallas West End Historic District** usando el contenido, estructura y sistema de diseño definidos abajo.

El sitio debe ser una **experiencia editorial premium** — no un template genérico de turismo. Inspírate en revistas como Modern Huntsman y en la estética de destinos premium (Airbnb, destination websites de ciudades como Copenhagen, New York Times Travel).

**El West End Historic District es siempre el protagonista.** Los restaurantes, hoteles y atracciones enriquecen la experiencia del visitante pero no son el foco principal.

---

## ARQUITECTURA DE INFORMACIÓN

7 páginas derivadas del contenido de la revista impresa:

| Página | Archivo | Descripción |
|--------|---------|-------------|
| Home | `index.html` | Hero inmersivo, stats, journey grid, preview de eventos/dining/attractions, World Cup, CTA |
| Historia | `history.html` | Editorial con drop-cap, timeline alternada, identity cards |
| Eventos | `events.html` | 4 eventos principales full-width + occasions grid + calendario anual |
| Dining | `dining.html` | 6 restaurantes completos con datos, horarios, happy hour, catering |
| Atracciones | `attractions.html` | 7 POIs + Wild Bill's Western Store |
| Stay | `stay.html` | SpringHill featured + 12 hoteles + Triplex Conference Center |
| Plan Your Visit | `visit.html` | Mapa, transportación, WorldCup schedule completo, contacto/publicidad |

---

## SISTEMA DE DISEÑO

### Paleta de colores (derivada del arco de ladrillo rojo del distrito)

```
--dark:    #1A1410   /* casi negro cálido — fondo hero y secciones oscuras */
--dark2:   #2C1F16   /* marrón profundo — hover states y elementos secundarios */
--red:     #C8391A   /* West End Brick Red — protagonista, CTAs, acentos */
--brass:   #8B7355   /* latón envejecido — acento editorial */
--brass-l: #C4A97E   /* latón claro — italics y detalles */
--ivory:   #F5F0E8   /* marfil cálido — texto sobre oscuro */
--cream:   #EDE6D6   /* crema — fondos de secciones light */
--bg:      #FAF8F4   /* fondo general de página */
--mid:     #5C4A3A   /* texto cuerpo */
--light:   #9E8775   /* texto secundario/labels */
```

### Tipografía

- **Display:** `Playfair Display` — serif elegante para títulos, quotes y números grandes
- **Body:** `Inter` — limpio y legible para párrafos, labels y UI
- **Pairing:** contraste entre historia (serif) y modernidad (sans-serif)

### Principios visuales

- Hero = tesis visual — 100vh, fondo oscuro con gradiente cálido, tipografía masiva
- Secciones oscuras y secciones claras alternan para crear ritmo editorial
- El rojo `#C8391A` es el único color de acento — no competir con otros colores brillantes
- Gradientes inspirados en ladrillo rojo → latón → oscuro profundo
- Cero imágenes de stock — usar gradientes CSS + SVG del arco icónico
- Nav: fija, fondo oscuro semitransparente con blur
- Mobile-first, totalmente responsive

### Elemento signature

El **arco de ladrillo rojo** del West End como motivo SVG — aparece en hero, arch-card y como watermark sutil en secciones oscuras.

```svg
<!-- Arco icónico del West End -->
<svg viewBox="0 0 600 700" fill="none">
  <path d="M60 680 L60 280 Q60 60 300 60 Q540 60 540 280 L540 680" stroke="white" stroke-width="8" fill="none"/>
  <path d="M100 680 L100 295 Q100 110 300 110 Q500 110 500 295 L500 680" stroke="white" stroke-width="4" fill="none" opacity=".5"/>
  <path d="M140 680 L140 310 Q140 160 300 160 Q460 160 460 310 L460 680" stroke="white" stroke-width="2" fill="none" opacity=".25"/>
  <rect x="200" y="500" width="200" height="180" stroke="white" stroke-width="3" fill="none" opacity=".3"/>
</svg>
```

---

## CONTENIDO COMPLETO POR PÁGINA

### HOME PAGE (`index.html`)

#### Hero
- Eyebrow: `Dallas · Texas · Est. 1800s`
- Título H1: `Where Dallas Began` (con "Began" en italic latón)
- Subtítulo: "Red-brick streets. Preserved 19th-century architecture. A district that blends rich history with the most energetic dining, events, and culture in downtown Dallas."
- CTAs: `Plan Your Visit` (rojo) + `Discover the History` (outline dark)
- Scroll indicator derecho

#### Stats Strip (fondo rojo)
| Número | Label |
|--------|-------|
| 1800s | Founded as Dallas's first hub |
| 6+ | Award-winning restaurants |
| 7+ | World-class attractions nearby |
| Year | Round signature events |
| FIFA | 2026 World Cup host city |

#### Intro Editorial (2 columnas)
**Texto:**
"In the heart of downtown Dallas, the West End Historic District stands as one of the city's most iconic and vibrant destinations. With its red-brick streets, preserved 19th-century architecture, and energetic atmosphere, the West End blends rich history with modern experiences."

"Originally developed in the late 1800s as a trading hub fueled by the arrival of the railroad, those same historic warehouses have been transformed into restaurants, bars, and entertainment venues — giving the area a character that feels both nostalgic and alive."

**Visual:** Arch card (gradiente oscuro con SVG del arco, opacity .18)
- Caption (rojo): `Downtown Dallas, TX`

#### Journey Grid (fondo oscuro, 4 columnas)
Título: "One District, *Endless Experiences*"
Sub: "From the first step through the iconic brick arch to planning your return — every moment in the West End tells a story."

| # | Título | Descripción | Link |
|---|--------|-------------|------|
| 01 | Discover | Walk streets where Dallas began. 19th-century warehouses turned into living landmarks. | history.html |
| 02 | Celebrate | Margarita Fest, Zombie Crawl, Texas-OU Weekend — a district that knows how to celebrate. | events.html |
| 03 | Taste | Award-winning steakhouse, Mexican cuisine, authentic Texas BBQ — all on N Market St. | dining.html |
| 04 | Plan | Hotels minutes away. World-class attractions at your doorstep. Your Dallas trip starts here. | visit.html |

#### Events Preview (3 columnas)
Header: "A District That Knows How to *Celebrate*"

| Temporada | Evento | Descripción |
|-----------|--------|-------------|
| Labor Day Weekend | Margarita Fest | Live music, dance performances, tastings, and a vibrant social atmosphere that turns the streets of the West End into a full-scale party. |
| Halloween Season | Zombie Crawl | Costumes, live DJs, pub crawls, and themed entertainment across multiple venues. One of the most anticipated events of the year. |
| Annual Culinary Festival | Taste of West End | A culinary showcase where visitors explore dishes from local restaurants, paired with live entertainment and a festival atmosphere. |

#### Dining Preview (mosaic 2 columnas)
Header: "Six Must-Visit Restaurants"

Featured (grande, izquierda): **The Liam's Steakhouse**
- Badge: `★ Best Steakhouse Dallas 2025`
- Tagline: Where Elegance Meets Flavor
- "Premium cuts, fresh seafood, and expertly crafted cocktails."
- HH note: `Happy Hour Mon–Fri · 11am–4pm`

Grid pequeño (4 cards):
- RJ Mexican Cuisine (Mexican Cuisine)
- 3Eleven Kitchen & Cocktails (Modern American)
- Moak's Family Texas BBQ (Texas BBQ)
- Chet's Dallas (Irish-American)

#### Attractions Strip (5 columnas, fondo claro)
Header: "World-Class Destinations at Your Doorstep"
Sub: "The West End's location makes it unmatched — steps from Dallas's most iconic landmarks."

| Emoji | Distancia | Nombre |
|-------|-----------|--------|
| 🌊 | 5 min walk | Dallas World Aquarium |
| 🏛️ | 2 min walk | Holocaust & Human Rights Museum |
| 🔭 | 3 min walk | Sixth Floor Museum at Dealey Plaza |
| 🌆 | 15 min walk | Reunion Tower |
| 🦕 | 9 min walk | Perot Museum of Nature & Science |

#### World Cup Section (fondo oscuro)
Título: "Soccer Fever Takes Over Dallas"
"Dallas is one of the host cities for the 2026 FIFA World Cup — 9 matches from June 14 through July 14. The West End Historic District is the perfect base: walk to games, celebrate wins, and experience the energy of a city alive with the world's greatest sporting event."
CTA: `Plan Your World Cup Visit`

**Dallas Games Schedule (grid 3x2):**

| Fecha | Día | Hora CT |
|-------|-----|---------|
| Jun 14 | Sunday | 3:00 PM |
| Jun 17 | Wednesday | 3:00 PM |
| Jun 22 | Monday | 12:00 PM |
| Jun 25 | Thursday | 6:00 PM |
| Jun 27 | Saturday | 9:00 PM |
| Jul 14 | Tuesday | 2:00 PM |

#### CTA Band (fondo rojo)
"Your Visit to *Dallas* Starts Here"
"Hotels within walking distance. Maps, directions, parking, and everything you need for an unforgettable West End experience."
CTA: `Plan Your Visit`

---

### HISTORY PAGE (`history.html`)

#### Page Hero (fondo oscuro)
Label: `History & Identity`
H1: "Where *Dallas Began*"
Sub: "Red-brick streets, preserved 19th-century warehouses, and a character that is both nostalgic and alive. This is where the city's story started."

#### Editorial Lead (2 columnas: sidebar sticky + cuerpo)

**Sidebar (sticky):**
Quote: "Those same historic warehouses have been transformed into restaurants, bars, and entertainment venues — giving the area a unique character that feels both nostalgic and alive."
Source: Dallas West End Historic District

**Cuerpo editorial:**
H2: "Where History Meets Culture, Flavor, and Unforgettable Experiences"

*Párrafo 1 (con drop-cap rojo en la P):*
"In the heart of downtown Dallas, the West End Historic District stands as one of the city's most iconic and vibrant destinations. With its red-brick streets, preserved 19th-century architecture, and energetic atmosphere, the West End blends rich history with modern experiences — making it a must-visit for locals and visitors alike."

*Párrafo 2:*
"Originally developed in the late 1800s as a trading hub fueled by the arrival of the railroad, the district quickly became a center for commerce and industry. Warehouses, depots, and industrial buildings rose along what would become N Market Street and the surrounding grid — a testament to Dallas's early ambition as a growing railroad crossroads in Texas."

H2: "From Warehouses to Cultural Landmark"

"Today, those same historic warehouses have been transformed into restaurants, bars, and entertainment venues, giving the area a unique character that feels both nostalgic and alive. The preserved brick exteriors and cast-iron facades tell a story that no new construction can replicate — they are the physical memory of a city that built itself from the ground up."

"Walking through the West End is to walk through layers of time. The iconic brick arch at the entrance to the district — illuminated with neon at night — has become one of the most photographed landmarks in Dallas, a symbol of a neighborhood that honors its past while embracing what's next."

H2: "A District with Character"

"What makes the West End unique isn't just its architecture — it's the energy. A district where a morning walk past 19th-century facades leads to an afternoon at a world-class aquarium, a history museum using holographic technology to connect visitors with Holocaust survivors, and an evening at one of Dallas's most celebrated steakhouses."

"The West End is not a museum. It is a living, breathing neighborhood — one that has reinvented itself not by erasing the past, but by building on top of it, respecting it, and inviting visitors to be part of its ongoing story."

#### Timeline (fondo oscuro, alternada izquierda-derecha)
Header: "The West End Through the Years"

| Año | Evento | Descripción |
|-----|--------|-------------|
| 1840s | Dallas is Founded | John Neely Bryan establishes a trading post at the Trinity River bend. The area that will become the West End starts as the city's commercial center. |
| 1872 | The Railroad Arrives | The Houston & Texas Central Railroad reaches Dallas, transforming the western edge of downtown into a major industrial and trading hub. Warehouses multiply rapidly. |
| Late 1800s | Industrial Boom | The West End becomes the commercial heart of Dallas — wholesale distributors, cotton merchants, and industrial businesses fill the brick warehouses lining N Market Street. |
| 1963 | Kennedy Assassination | President John F. Kennedy is assassinated at Dealey Plaza, steps from the West End. The Sixth Floor Museum would later preserve this pivotal history. |
| 1980s | Revitalization Begins | The West End undergoes a major transformation — historic warehouses converted into restaurants, shops, and entertainment venues. The district is designated a historic area. |
| 2001 | American Airlines Center Opens | Home of the Mavericks and Stars, opening minutes from the West End — cementing the district's role as a premier sports and entertainment destination. |
| Today | A Living Historic District | Award-winning restaurants, world-class museums, signature events, and 19th-century architecture — the West End is more alive than ever, ready to welcome the world for FIFA 2026. |

#### Identity Cards (fondo crema, 3 columnas)
Header: "Three Things That Make This District Unlike Any Other"

| # | Título | Descripción |
|---|--------|-------------|
| 01 | Preserved Architecture | The red-brick warehouses, cast-iron facades, and tree-lined streets are irreplaceable. No other neighborhood in Dallas carries this visual identity — a direct, unbroken line to the city's industrial origins. |
| 02 | Cultural Density | Within walking distance: the Holocaust Museum, Sixth Floor Museum, Dallas World Aquarium, JFK Memorial, and Perot Museum. Nowhere in Dallas concentrates so much cultural significance in so few blocks. |
| 03 | Living Community | The West End isn't a preserved relic — it's a neighborhood residents and visitors choose every day. Award-winning restaurants, year-round events, and an energy that draws people back again and again. |

---

### EVENTS PAGE (`events.html`)

#### Page Hero
Label: `Signature Events`
H1: "A District That Knows How to *Celebrate*"
Sub: "Throughout the year, the West End Historic District transforms into a hub of energy with large-scale events that bring together food, music, and community."

#### Eventos principales (full-width, layout alternado izquierda-derecha)

**1. Margarita Fest**
Temporada: Labor Day Weekend
Gradiente visual: `#C8391A → #2C1F16 → #8B7355`
"One of the most vibrant events the West End puts on — a full-scale street party that takes over the historic district with energy, flavor, and live performances. Guests enjoy live music, dance performances, tastings, and a vibrant social atmosphere that turns the streets into an unforgettable party."
"Local restaurants and bars open their doors to offer samplings, specialty margaritas, and the kind of spirit that only the West End can deliver."
Tags: Live Music · Dance Performances · Tastings · Street Party

**2. Taste of West End**
Temporada: Annual Culinary Festival
Gradiente: `#8B7355 → #2C1F16 → #1A1410`
"A culinary showcase where visitors can explore a variety of dishes from local restaurants, paired with live entertainment and a festival-style experience. It's one of the best ways to discover the flavors that define the district — all in one place, one afternoon."
Tags: Culinary Tastings · Live Entertainment · Local Restaurants

**3. Zombie Crawl**
Temporada: Halloween Season
Gradiente: `#0a0808 → #1A1410 → #C8391A`
"One of the most anticipated events of the year — where the streets fill with costumes, live DJs, pub crawls, and themed entertainment. This Halloween-inspired event blends nightlife with immersive fun across multiple venues in the district."
Tags: Costumes · Live DJs · Pub Crawl · Multiple Venues

**4. Texas-OU Weekend**
Temporada: October · Cotton Bowl Weekend
Gradiente: `#BF5700 → #2C1F16 → #841617`
"The historic Red River Showdown between the Texas Longhorns and the Oklahoma Sooners — one of college football's greatest rivalries — draws thousands of fans in burnt orange and crimson to Dallas every October."
"The West End becomes the city's premier pre- and post-game destination, with bars and restaurants packed with fans from both sides celebrating in the heart of the historic district."
Tags: College Football · Game Watch Parties · Fan Celebrations

#### Occasions Grid (fondo oscuro, 3x2)
Header: "Celebrate Every Moment in the West End"

| Emoji | Nombre | Descripción |
|-------|--------|-------------|
| 🌮 | Cinco de Mayo | Delicious bites, talent performances, family-friendly fun, and live music. Dallas is the perfect setting for vibrant Cinco de Mayo celebrations. |
| 🌹 | Mother's Day | The West End is blessed with countless restaurants for the perfect Mother's Day brunch, lunch, or dinner. Specially curated menus across the district. |
| 🥩 | Father's Day | Specialized dining and nearby attractions. Curated Father's Day weekend menus at local favorites — from premium steakhouses to authentic Texas BBQ. |
| 🎆 | New Year's Eve | At Chet's Dallas — Champagne & Pearls: a night of great music, dressed-up vibes, and a prime view of Reunion Tower's iconic fireworks show. |
| 🏈 | Cowboys Game Days | SpringHill Suites offers a Cowboys Gameday Shuttle at $100/person roundtrip. The West End is the perfect base camp before and after every home game. |
| ⚽ | FIFA World Cup 2026 | Dallas hosts 9 World Cup matches. The West End is the heartbeat of the fan experience — celebrate every goal and every win in the historic district. |

#### Calendar Timeline (fondo crema)
Header: "Annual Events Calendar"

| Mes | Evento | Detalle |
|-----|--------|---------|
| May | Cinco de Mayo | Festivities, live music, talent performances, and culinary celebrations throughout the district. |
| May | Mother's Day | Curated brunch, lunch, and dinner menus across all West End restaurants. |
| June | Father's Day | Specialized dining menus and curated experiences at local favorites. |
| Jun–Jul | FIFA World Cup 2026 | 9 games hosted in Dallas from June 14 through July 14. The West End is the city's fan hub. |
| Summer | Taste of West End | Annual culinary showcase featuring tastings from all West End restaurants and live entertainment. |
| September | Margarita Fest | Labor Day Weekend street festival with live music, dance performances, and tastings. |
| October | Texas-OU Weekend | The Red River Showdown weekend — game watches, pep rallies, and fan celebrations district-wide. |
| October | Zombie Crawl | Halloween-inspired pub crawl across multiple venues with costumes, DJs, and themed entertainment. |
| Dec 31 | New Year's Eve — Champagne & Pearls | Chet's Dallas hosts the premier NYE celebration with Reunion Tower fireworks views. |

---

### DINING PAGE (`dining.html`)

#### Page Hero
Label: `The Ultimate Food Guide`
H1: "Six Must-Visit Restaurants in the *West End*"
Sub: "From award-winning steakhouses to authentic street tacos — every flavor of downtown Dallas lives here, on N Market Street."

#### Stats (fondo crema, 3 columnas)
| Número | Label |
|--------|-------|
| 6 | Award-winning restaurants all on N Market Street |
| 2 | Dallas Observer Best of Dallas 2025 winners |
| 5 | Restaurants offering happy hour daily |

#### Restaurantes (layout alternado izquierda-derecha por sección)

**1. The Liam's Steakhouse**
- Cuisine: Modern Steakhouse
- Tagline: Where Elegance Meets Flavor
- Award Badge: `Readers' Choice — Best Steakhouse Dallas 2025 ★`
- Gradiente visual: `#1A1410 → #2C1F16 → #8B7355`
- Descripción: "Located in the vibrant West End Historic District, The Liam's Steakhouse delivers a refined dining experience that blends classic steakhouse tradition with a modern, elevated touch. Known for its premium cuts, fresh seafood, and expertly crafted cocktails, it has quickly positioned itself as a standout destination for both locals and visitors seeking quality and atmosphere in one place."
- "From signature dishes like tender steaks and seafood selections to indulgent desserts, every plate is designed with attention to detail and bold flavor. The elegant yet welcoming ambiance makes it ideal for date nights, business dinners, and special celebrations."
- Happy Hour: Monday – Friday · 11am – 4pm
- Private Events: Private dining spaces · Custom menu options · Corporate & social events · Off-site catering available
- Dirección: 1713 N Market St · Dallas, TX 75202
- Teléfono: 214-468-4729
- Website: theliamssteakhouse.com
- Social: @theliamssteakhouse

**2. RJ Mexican Cuisine**
- Cuisine: Mexican Cuisine · Scratch Kitchen
- Tagline: A True Taste of Mexico in the West End
- Gradiente: `#2C1F16 → #C8391A → #8B7355`
- Reconocimientos: Top 10 Mexican Restaurants Downtown Dallas — TripAdvisor · Top 14 Tex-Mex Restaurants — Dallas Observer
- Descripción: "RJ Mexican Cuisine brings authentic Mexican flavors to downtown Dallas with a vibrant and welcoming atmosphere. Known for its bold dishes, handcrafted margaritas, and lively setting, RJ offers a dining experience that captures the essence of Mexican culture."
- "From sizzling fajitas and tacos to enchiladas and house specialties, every dish is made with fresh ingredients and traditional inspiration."
- Happy Hour: Monday – Friday · 11am – 6pm
- Private Events: Private and semi-private spaces · Custom food & drink packages · Ideal for celebrations and corporate events · Group reservations available
- Dirección: 1701 N Market St #102 · Dallas, TX 75202
- Teléfono: 214-744-1420
- Website: rjmexicancuisine.com
- Social: @rjmexicancuisine

**3. 3Eleven Kitchen & Cocktails**
- Cuisine: Modern American · Cocktails
- Tagline: Where Flavor, Music, and Ambiance Meet
- Gradiente: `#1a2a1a → #2d5a2d → #1A1410`
- Experiencias signature: **Beats & Brunch** (Every Sunday) — Live DJ sets, high-energy vibes, and a curated brunch menu. One of the most popular weekly events in the West End. · **Christmas in July** — Themed décor, specialty drinks, and a vibrant atmosphere.
- Descripción: "3Eleven offers a modern American dining experience elevated by a vibrant social atmosphere. Known for its stylish interior, curated menu, and craft cocktails, it has become a go-to destination for those looking to enjoy exceptional food and an unforgettable vibe."
- Happy Hour: Monday – Friday · 4pm – 7pm
- Private Events: Private dining spaces · Custom food & cocktail menus · Corporate & social events
- Dirección: 311 N Market St #100 · Dallas, TX 75202
- Teléfono: 214-744-1423
- Website: 3elevendallas.com
- Social: @3elevendallas

**4. Moak's Family Texas BBQ**
- Cuisine: Authentic Texas BBQ
- Tagline: Where Smoke, Tradition, and Bold Flavor Come Together
- Gradiente: `#C8391A → #8B7355 → #2C1F16`
- Descripción: "Moak's Family Texas BBQ delivers a true Texas barbecue experience rooted in tradition and bold flavor. Known for its slow-smoked meats and authentic preparation techniques, Moaks brings the essence of Texas BBQ to downtown Dallas."
- "From perfectly smoked brisket and tender ribs to classic sides and hearty plates, every dish reflects time, craft, and dedication. The rustic yet welcoming atmosphere makes it the perfect spot for casual dining and group gatherings."
- Catering: Group dining options · Custom catering packages · Corporate & social events · Off-site catering available
- Dirección: 302 N Market St · Dallas, TX 75202
- Teléfono: 214-758-0255
- Website: moakstexasbbq.com
- Social: @moakstexasbbq

**5. Chet's Dallas**
- Cuisine: Irish-American · Social Dining
- Tagline: Where Food, Drinks, and Vibes Come Together
- Award Badge: `Readers' Choice — Best Mac & Cheese Dallas 2025 ★`
- Gradiente: `#1a1a2a → #2d2d5a → #1A1410`
- Descripción: "Chet's Dallas offers a dynamic Irish-American dining experience that blends comfort food, craft cocktails, and a lively social atmosphere. From classics like Fish & Chips and Shepherd's Pie to elevated comfort favorites, the menu is designed to satisfy both casual diners and those seeking a curated experience."
- "At New Year's Eve, Chet's becomes the premier spot for the Champagne & Pearls celebration — with a prime view of Reunion Tower's iconic fireworks show."
- Happy Hour: Monday – Friday · 11am – 6pm
- Private Events: Private and semi-private spaces · Custom food & drink packages · Ideal for celebrations and corporate events · Group reservations available
- Dirección: 208 N Market St · Dallas, TX 75202
- Teléfono: 214-613-6500
- Website: chetsdallas.com
- Social: @chetsdallas

**6. Más Street Tacos**
- Cuisine: Street Tacos · Modern Edge
- Tagline: Tacos That Bring the Energy of the Streets to the West End
- Gradiente: `#C8391A → #2C1F16 → #8B7355`
- Descripción: "Más Street Tacos delivers a fresh, bold take on street-style Mexican food right in the West End. With a concept built around flavor, speed, and authenticity, it's a spot where casual dining meets crave-worthy quality."
- "From birria tacos to loaded creations, every option is designed to be satisfying, shareable, and full of character."
- Destacado: **TACO TUESDAY** — All Day · $2.99 Trompo Loco
- Catering: Custom taco catering options · Ideal for corporate & social events · Off-site catering available
- Dirección: 1722 N Market St · Dallas, TX 75202
- Teléfono: 214-468-4735
- Website: getmastacos.com
- Social: @getmastacos

---

### ATTRACTIONS PAGE (`attractions.html`)

#### Page Hero
Label: `Nearby Attractions`
H1: "World-Class Destinations at *Your Doorstep*"
Sub: "The West End's location makes it unmatched — steps away from Dallas's most iconic cultural, historical, and natural landmarks."

#### Atracciones (layout alternado, secciones tipo entry)

**1. Dallas World Aquarium**
- Distancia: 🚶 5 min walk · 0.2 miles
- Tipo: Immersive Indoor Aquarium & Rainforest
- Gradiente: `#0d3349 → #1a5a6b`
- "More than an aquarium — it features immersive rainforest environments with exotic animals, birds, and marine life from around the world. Walk through lush jungle habitats, see sharks and rays up close, and explore ecosystems that combine education with an unforgettable visual experience."
- Dirección: 1801 N Griffin St, Dallas, TX 75202
- Teléfono: 214-720-2224

**2. Dallas Holocaust and Human Rights Museum**
- Distancia: 🚶 2 min walk · 0.09 miles
- Tipo: History & Human Rights Museum
- Gradiente: `#1A1410 → #2C1F16 → #3d3d3d`
- "Situated in the historic West End, this museum offers a moving journey through the history of the Holocaust and the advancement of global human rights. Don't miss the groundbreaking Dimensions in Testimony theater — interact with lifelike holograms of Holocaust survivors."
- Dirección: 300 N Houston St, Dallas, TX 75202
- Teléfono: 214-741-7500

**3. The Sixth Floor Museum at Dealey Plaza**
- Distancia: 🚶 3 min walk · 0.1 miles
- Tipo: Presidential History Museum
- Gradiente: `#2C1F16 → #8B7355 → #1A1410`
- "The Sixth Floor Museum chronicles the life, death, and legacy of President John F. Kennedy. The museum occupies the former Texas School Book Depository — the building from which the fatal shots were fired on November 22, 1963. A deeply moving and historically significant site."
- Dirección: 411 Elm St, Dallas, TX 75202
- Teléfono: 214-747-6660

**4. John F. Kennedy Memorial Plaza**
- Distancia: 🚶 5 min walk · 0.2 miles
- Tipo: Memorial · Philip Johnson Architecture
- Gradiente: `#c8c8c8 → #8f8f8f → #1A1410`
- "Designed by the renowned architect Philip Johnson, this striking roofless 'cenotaph' features white concrete walls that appear to float above the ground. It serves as a quiet, enclosed sanctuary designed to capture Kennedy's free spirit."
- Dirección: 646 Main St, Dallas, TX 75202

**5. Perot Museum of Nature and Science**
- Distancia: 🚶 9 min walk · 0.4 miles
- Tipo: Nature, Science & Interactive Museum
- Gradiente: `#1a3a5c → #2d6a9f → #1A1410`
- "A striking architectural masterpiece with five floors packed with wonders — towering dinosaur skeletons, dazzling gems, and hands-on engineering challenges. An unforgettable, interactive adventure designed to inspire explorers of all ages."
- Dirección: 2201 N Field St, Dallas, TX 75201
- Teléfono: 214-428-5555

**6. Reunion Tower**
- Distancia: 🚶 15 min walk · 0.6 miles
- Tipo: Iconic Landmark · Observation Deck
- Gradiente: `#1a1a3a → #2d2d5a → #C8391A`
- "One of Dallas's most iconic landmarks — the glowing geodesic dome that lights up the skyline. Standing at 561 feet (171 m), it offers breathtaking panoramic views from its GeO-Deck observation level. At New Year's Eve, the Reunion Tower fireworks display is one of the most spectacular in Texas."
- Dirección: 300 Reunion Blvd E, Dallas, TX 75207
- Teléfono: 214-665-4299

**7. American Airlines Center**
- Distancia: 🚗 Minutes away
- Tipo: Sports & Entertainment Arena
- Gradiente: `#003DA5 → #00538C → #1A1410`
- "Home of the Dallas Stars (NHL) and Dallas Mavericks (NBA) — one of Dallas's premier sports and entertainment venues. With a capacity of over 20,000 people, it hosts major concerts, sporting events, and international shows."

#### Wild Bill's Western Store (fondo oscuro)
Header: "Take Home a Piece of Texas"
"Wild Bill's Western Store — right in the West End at 311 N Market St — is the premier destination for authentic western wear, accessories, and Texas souvenirs."

**Marcas:** Outback Trading Co. · Tony Lama · Justin Belts · Bailey · AndWest · MYRA Bag

**Categorías:** 👢 Boots · 🤠 Hats · 👜 Bags · 🪢 Belts · 🧥 Outerwear · 💎 Accessories

- Teléfono: 214-954-1050
- Website: wildbillswestern.com
- Dirección: 311 N Market St #101 · Dallas, TX 75202

---

### STAY PAGE (`stay.html`)

#### Page Hero
Label: `Hotels & Stay`
H1: "Sleep Steps Away from *Everything*"
Sub: "From the hotel on-site to landmark properties within walking distance — the West End puts you right in the middle of the best Dallas has to offer."

#### Featured Hotel (fondo crema)
Badge: `⭐ Closest to West End · 4 min walk`
**SpringHill Suites by Marriott Dallas Downtown / West End**
Dirección: 1907 N Lamar St, Dallas, TX 75202

"The closest hotel to the West End Historic District — just a 4-minute walk from the heart of the action. Newly renovated suites, full amenities, and the best access to everything the West End has to offer, from restaurants to the FIFA World Cup 2026 venues."

Amenidades: Newly renovated suites · Complimentary Hot Breakfast Buffet · In/Outdoor Meeting space · Secured Valet Parking · Business Center · Shuttle Services Available

**Shuttle Services:**
- Cowboys Gameday Shuttle: $100/person (RT)
- World Cup Match Shuttle: $150/person (RT)
- Contact: Lee.Clayton@aimbridge.com

Teléfono: 214-999-0500

#### Hotels Grid (3 columnas, 12 hoteles)

| Nombre | Distancia | Dirección | Teléfono |
|--------|-----------|-----------|----------|
| Fairmont Dallas | 🚶 12 min · 0.5 mi | 1717 N Akard St · Dallas, TX 75201 | 214-720-2020 |
| Omni Dallas | 🚶 12 min · 0.5 mi | 555 S Lamar St · Dallas, TX 75202 | 214-744-6664 |
| Hyatt Regency Dallas | 🚶 13 min · 0.6 mi | 300 Reunion Blvd · Dallas, TX 75207 | 214-651-1234 |
| Magnolia Dallas Downtown | 🚶 15 min · 0.6 mi | 1401 Commerce St · Dallas, TX 75201 | 214-915-6500 |
| Crowne Plaza Dallas | 🚶 7 min · 0.3 mi | 1015 Elm St · Dallas, TX 75202 | 214-742-5678 |
| The Westin Dallas Downtown | 🚶 9 min · 0.4 mi | 1201 Main Street · Dallas, TX 75202 | 972-584-6650 |
| Mint House Dallas Downtown | 🚶 15 min · 0.6 mi | 1601 Elm St · Dallas, TX 75201 | 972-992-5666 |
| The Adolphus, Autograph Collection | 🚶 14 min · 0.6 mi | 1321 Commerce St · Dallas, TX 75202 | 214-742-8200 |
| The Joule | 🚶 15 min · 0.6 mi | 1530 Main St STE 100 · Dallas, TX 75201 | 214-748-1300 |
| Hilton Anatole | 🚗 2.2 miles | 2201 N Stemmons Fwy · Dallas, TX 75207 | 214-748-1200 |
| Renaissance Dallas Hotel | 🚗 2.5 miles | 2222 N Stemmons Fwy · Dallas, TX 75207 | 214-631-2222 |
| JW Marriott Dallas Arts District | 🚶 16 min · 0.7 mi | 800 N Harwood St · Dallas, TX 75201 | 214-347-9499 |

#### Triplex Conference Center (fondo oscuro)
**NOW OPEN**

Stats: 2,500 sq ft · 142 capacity

"A brand new 2,500 sq ft conference and event space with capacity for 142 people. Full food & beverage packages and AV packages available."

Ideal for: Corporate Events · Trainings · Weddings · Anniversaries · Private Gatherings

- Dirección: 200 S Ervay Street, Dallas, TX 75201
- Teléfono: 214-999-0500
- Email: Lee.Clayton@aimbridge.com
- Nota: Ask about our 2026 Promo!

---

### PLAN YOUR VISIT PAGE (`visit.html`)

#### Page Hero
Label: `Plan Your Visit`
H1: "Everything You Need to *Get Here*"
Sub: "Maps, directions, parking, transportation, and your complete guide to the West End Historic District — including the FIFA World Cup 2026 Dallas schedule."

#### Getting Here (grid 2x2)

**By Car / Driving**
"The West End is located in downtown Dallas, easily accessible from I-35E, US-75, and the Woodall Rodgers Freeway."
- Main intersection: N Market St & Ross Ave, Dallas, TX 75202
- Parking: Multiple surface lots and garages available throughout the district. Look for lots on N Record St and Pacific Ave.

**By Transit / DART Light Rail**
"The West End Station is on the Green and Orange Lines of the DART Light Rail system — directly serving the district."
- Station: West End Station, N Market St
- DART connects to Dallas Fort Worth International Airport.

**Closest Hotel — SpringHill Suites**
- Address: 1907 N Lamar St, Dallas, TX 75202
- Phone: 214-999-0500
- Just 4 minutes walk from the heart of the West End.
- Offers World Cup Shuttle at $150/person roundtrip.

**Contact & Advertising**
"For visitor information, event inquiries, or advertising opportunities:"
- **469-349-5646**
- "Make your brand leave a mark where everyone can see it."

#### Interactive Map
Embed Google Maps iframe centrado en: Dallas West End Historic District, N Market St, Dallas, TX 75202

#### FIFA World Cup 2026 — Full Schedule (grid 3 columnas)

| Fecha | Día | Hora CT |
|-------|-----|---------|
| June 14 | Sunday | 3:00 PM |
| June 17 | Wednesday | 3:00 PM |
| June 22 | Monday | 12:00 PM |
| June 25 | Thursday | 6:00 PM |
| June 27 | Saturday | 9:00 PM |
| June 30 | Tuesday | 12:00 PM |
| July 3 | Friday | 1:00 PM |
| July 6 | Monday | 2:00 PM |
| July 14 | Tuesday | 2:00 PM |

Nota especial: "World Cup Shuttle: SpringHill Suites (the West End's closest hotel) offers a dedicated World Cup shuttle at $150/person roundtrip. Call 214-999-0500 or email Lee.Clayton@aimbridge.com to book."

#### Advertise Section (fondo oscuro)
"Make Your Brand **Leave a Mark**"
"Where everyone can see it"
**469-349-5646**
"Flexible options to fit your goals · Let's Talk"

---

## FOOTER (aparece en todas las páginas)

**Columna 1 — Brand:**
- Logo: West End Historic District
- Tagline: *Where Dallas Began*
- Dirección: Downtown Dallas, Texas

**Columna 2 — Explore:**
- History & Identity
- Signature Events
- Dining Guide
- Attractions

**Columna 3 — Visit:**
- Hotels & Stay
- Plan Your Visit
- Interactive Map

**Columna 4 — Contact:**
- 469-349-5646
- Visitor Information

**Footer bottom:** © DWEE, LLC. Dallas West End Historic District. All rights reserved.

---

## NOTAS TÉCNICAS PARA IMPLEMENTACIÓN

### Comportamiento de la navegación
- Nav fija en top con background oscuro semitransparente y `backdrop-filter: blur`
- En desktop: links de texto + CTA en rojo
- En mobile: hamburger → drawer vertical

### Animaciones recomendadas (si el tool lo soporta)
- Hero: fade-in y slide-up del contenido al cargar
- Journey cards: scale en hover
- Timeline: elementos se revelan al hacer scroll (scroll-triggered)
- Section labels: split-text animation
- Gradientes en los cards: leve movimiento en hover

### Gradientes de los journey cards
```
Card 1: linear-gradient(150deg, #1A1410, #2C1F16 50%, #C8391A)
Card 2: linear-gradient(150deg, #2C1F16, #8B7355 55%, #C8391A)
Card 3: linear-gradient(150deg, #C8391A, #8B7355 50%, #1A1410)
Card 4: linear-gradient(150deg, #8B7355, #2C1F16 50%, #1A1410)
```

### Reglas de espaciado
- Secciones: `padding: 96px clamp(20px, 5vw, 80px)`
- Max-width container: `1280px`
- Nav padding: `18px`
- Grid gaps: `2px` (mosaics), `22px` (cards), `72px` (2-col editorial)

### Estado de las páginas
El sitio funciona como SPA: una sola página HTML con navegación JS que muestra/oculta secciones.

```javascript
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}
```

---

## FUENTE DE VERDAD

Todo el contenido proviene exclusivamente de la revista impresa **"Discover Dallas West End Historic District"** publicada por DWEE, LLC.

**No inventar** hechos, restaurantes, hoteles, eventos o atracciones que no estén listados en este documento.

**No usar templates genéricos** — cada decisión de diseño debe responder a la pregunta: *¿Por qué alguien debería visitar el West End Historic District?*
