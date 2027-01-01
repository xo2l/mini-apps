# Mini Apps

Small single-page web tools. Each app is one self-contained `index.html` in its own folder: open it in a browser, nothing to install or build.

| App | What it does |
|---|---|
| [Spin Stencil](spin-stencil/) | Turns a picture into a rotating colouring stencil: a disk with numbered windows and a base sheet with marks. Exports PDF (A4, 1:1) and SVG for hand cutting or a laser/plotter. |
| [Shadow Lamp](shadow-lamp/) | Turns a picture into a stencil for a shadow lamp that casts the picture on the wall: a flat panel, a cylinder shade or a wall-mounted box with an LED. Exports STL for 3D printing and SVG/DXF for a laser. |
| [Zodiac to the Minute](zodiac/) | Sun sign from date, time and place of birth, to the minute: the exact moment the Sun changed sign that year, whether you were born on a cusp, an animated chart of the sky with the Moon, planets and ascendant, the Chinese year, and the same day and hour across 1950–2030, plus a forecast and three tips for the coming year. |
| [Cadastre Map KZ](cadastre-map/) | Kazakhstan land cadastre (EGKN) layers over a base map of your choice. Draw a plot to get its area, perimeter, coordinate list and a printable plan. |

Every app has an English interface by default with a switch to Russian, except Shadow Lamp, which is in Russian for now, and Zodiac to the Minute, which opens in the browser's language (Russian, Kazakh or English) with a switch.

## Spin Stencil

You put the stencil disk on the base sheet with a pin through the centre, turn it to mark 1, colour every window labelled 1, turn to mark 2, and so on. Each window is a piece of the picture rotated by its own angle, so the stencil looks like random shapes and the picture only appears once all positions are done.

How the generator works:

1. The picture is reduced to a few colours (k-means) and cleaned up.
2. In **Outline** mode each area becomes a band along its inner edge; in **Fill** mode areas are used whole.
3. The painted area is cut into fragments (jittered Voronoi cells).
4. Each fragment gets a turn position so that its window, rotated back onto the stencil, does not touch any other window closer than the bridge width. Fragments that do not fit are split by polar angle and retried.
5. Window outlines are traced, simplified and smoothed; labels are placed next to their windows and rotated to read upright at their own mark.

Limitation: at any given radius the windows cannot cover the whole circle, or the stencil falls apart. Solid fills of large shapes therefore only partly fit; use Outline mode for those.

Modes:

- **Craft knife** — larger windows, 2.5 mm bridges, printable PDF on two A4 pages (stencil and base). Print at 100 %, without fit-to-page.
- **Laser / plotter** — finer windows, 1.2 mm bridges. In the SVG red strokes are cuts and blue text is engraving; convert text to paths in your laser software.

## Shadow Lamp

A point light behind a cut-out panel throws the picture onto the wall, enlarged. The app turns any picture into such a panel and checks that it will hold together.

How the generator works:

1. The picture is converted to black and white by a threshold (Otsu by default) and lightly blurred.
2. Thin lines, slits and specks below the minimum feature size are removed.
3. Islands that would fall out are tied to the frame with bridges; diagonal pixel joins are fixed so every part is printable.
4. Outlines are traced, simplified and smoothed, then written as STL (earcut triangulation), SVG and DXF R12.

Shapes:

- **Flat panel**: one plate with a frame.
- **Cylinder shade**: the panel is bent around a light source; the picture can repeat around the circle.
- **Wall box**: the box hangs open side to the wall with an LED inside, and its four side walls cast the picture onto the wall around it. For each point of the side wall the app traces the ray from the LED to the wall, so the picture on the wall is the one you loaded, at the width you set. The box has:
  - a back tray that hangs on two screws through keyhole slots, with an exit for the cable;
  - a front plate with a hole for a 16 mm latching switch and a hollow post that holds a 1 W star LED facing the wall;
  - four removable side walls in one of two versions: **magnets** (12 pairs of 10×2 mm neodymium discs, walls come off by hand) or **screws** (12 self-tapping screws 2.2×9.5 mm, cheaper);
  - STL as a ZIP of six flat parts that print without supports, or an SVG/DXF layout for 3 mm plywood: front plate, side walls, tray floor, rim strips and post rings.

The page also works out the electrics and cost: USB 5 V, a resistor for the chosen LED current (22 Ω for about 90 mA), how sharp the shadow edge will be, plastic weight, plywood and laser cut length, a parts list with editable prices and a wiring diagram.

Limitations: the middle of the picture is covered by the box itself, and the light gets weaker towards the edge of the picture. A frosted bulb blurs the shadow; use a small single LED.

## Zodiac to the Minute

The border between two signs moves by several hours from year to year, so people born on the 19th–23rd of a month often are not sure of their sign. The app takes the date, time and city of birth and works it out.

- Local time is turned into UTC with the time zone rules of that place and year (summer time and old offsets included, from the browser's time zone database).
- City list: all 89 cities of Kazakhstan, each tied to its region's time zone history (western regions on UTC+4/+5, Kyzylorda's 2018 change, summer time until 2004, one zone for the whole country since March 2024), plus nearby cities in Russia, Central Asia and a few world capitals. Any other place can be set by coordinates and time zone.
- The Sun's apparent longitude of date comes from Astronomy Engine (MIT, inlined), accurate to better than an arc minute. The app then searches the exact moment the Sun entered and left the sign that year.
- Born within 3 days of a border counts as a cusp; the page shows how many hours were left to the next sign.
- The chart shows the signs, the Sun, Moon, planets (retrograde marked), and the ascendant and midheaven when the time is known.
- Cards: Moon sign and phase, ascendant, Chinese zodiac year with the exact Chinese New Year date (computed from new moons and solar terms), planets table, elements, next year's solar return.
- A strip of 1950–2030 shows, for the same day and hour, which years would have given the other sign.
- "Your year" (the coming year, from October on): Jupiter and Saturn signs and their aspect to your sign, the year's eclipses, Mercury and Mars retrograde periods, your best periods (Venus, Mars and the Sun in your sign, solar return), the Chinese year and its relation to your animal, a timeline of the year, and three tips for each sign, the third about cybersecurity.
- Film mode hides the form for screen recording. The result lives in the link (#b…), nothing is sent anywhere.

Limitation: the astronomy is real; what a sign means is tradition, not science.

## Cadastre Map KZ

The public cadastre map of Kazakhstan ([map.gov4c.kz/egkn](https://map.gov4c.kz/egkn/)) only offers its own base maps. This app puts the same cadastre layers over any base map: Garysh Sapary (national satellite), Google satellite or hybrid, Esri, Bing, Yandex satellite or map, 2GIS, OpenStreetMap, the EGKN scheme or Kazgeodesy aerial photos.

Layers tab:

- Cadastre layers: registered and requested plots, land auctions, plot parts, arrests, buildings, cadastral blocks, valuation zones, farmland, soil and vegetation surveys, master plan and detailed plan zoning and red lines, utility supply zones, Emergencies Ministry flood extent. Each has its own opacity slider and legend.
- Districts: the cadastre serves plot layers one district at a time, so pick the districts you need. A city and the district around it are separate.
- Click the map for coordinates (WGS 84 and UTM) and a link to the cadastre record of the plot under the point: cadastral number, address, intended use.

Draw & measure tab:

- Draw a plot by points or place a rectangle of a set size (presets from 0.10 to 1 ha); move, rotate, add or delete corners.
- Area in m², ha and sotka; perimeter; side lengths; bearings; a coordinate list numbered clockwise from the north-west corner, in WGS 84 and UTM.
- Printable plan with numbered corners, side lengths, north arrow, scale bar and the coordinate list. Print it or save as PDF.
- Export to KML, GeoJSON and CSV; import KML or GeoJSON. Plots are kept in the browser.

How it works: the cadastre's district layers only render in the district's own UTM zone and come back empty in Web Mercator. The app requests each tile in UTM and warps it onto the map tile, so the layers line up with any base map. Area is computed on the WGS 84 ellipsoid through UTM with the zone scale correction.

Sentinel-2 satellite (Layers tab): find scenes by date and cloud cover and show water (NDWI), an NDWI colour ramp, NDVI or true colour at 10 m. Scenes come from the open Sentinel-2 L2A archive on AWS through the Earth Search catalogue, so no account is needed; the index is computed in the browser. Useful for checking flood extent on a given day, for example the April 2024 floods. A Sentinel-2 base map on a chosen date is also available. Sentinel-1 radar (through clouds and at night) shows colour VV/VH, VV in dB or a water mask; scenes come from Microsoft Planetary Computer. A JRC layer shows how often each spot was under water in 1984–2021, and a viewshed tool shows where an object of a given height can be seen from a chosen point (Copernicus DEM).

Limitations: the official plan for an application is made in the local coordinate system (MSK) by a licensed land surveyor; this app gives WGS 84 and UTM. The cadastre does not allow its records inside other pages, so they open in a new tab. The maps need the internet.

---

## По-русски

Набор небольших веб-инструментов. Каждое приложение — один `index.html` в своей папке, открывается в браузере, ничего ставить не нужно. По умолчанию интерфейс на английском, переключатель EN/RU в правом верхнем углу.

**Поворотный трафарет** превращает картинку в диск с пронумерованными окнами и основу с метками. Ставишь диск на метку, закрашиваешь окна с этим номером, поворачиваешь дальше. Рисунок проявляется только в конце. Для сплошных крупных форм используй режим «Контур»: на одном радиусе окна не могут занимать весь круг, иначе трафарет развалится.

**Теневой фонарь** превращает картинку в трафарет для фонаря, который рисует её тенью на стене. Три формы: плоская панель, абажур-цилиндр и короб на стену. У короба есть основание с подвесами, отверстие под кнопку, стойка под светодиод 1 Вт и съёмные боковины в двух версиях: на неодимовых магнитах или на саморезах, дешевле. Выгрузка: STL для 3D-печати (архив из шести деталей) и SVG/DXF для лазерной резки фанеры 3 мм. На странице расчёт резистора, резкости тени, пластика и фанеры, список деталей с ценами и схема подключения.

**Знак до минуты** считает знак по Солнцу по дате, времени и городу рождения и точный момент, когда Солнце в тот год перешло в соседний знак (часовые пояса и летнее время того года учитываются). Показывает, родился ли ты на стыке знаков, анимированную схему неба с Луной, планетами и асцендентом, восточный год и те же день и час в 1950–2030 годах. Открывается на языке браузера: русский, казахский или английский.

**Кадастровая карта РК** показывает слои ЕГКН (зарегистрированные и испрашиваемые участки, аукционы, учётные кварталы, генплан, обследование земель и др.) поверх любой подложки: «Гарыш Сапары», Google, Яндекс, Bing, Esri, 2ГИС, OSM. Клик по карте даёт координаты и ссылку на сведения ЕГКН об участке. На вкладке «Рисование и площадь» можно нарисовать участок или поставить прямоугольник нужного размера и получить площадь (м², га, сотки), периметр, длины сторон, дирекционные углы, каталог координат и схему для печати. Есть экспорт в KML, GeoJSON и CSV. Координаты даются в WGS 84 и UTM; официальную схему в МСК делает землеустроитель.
