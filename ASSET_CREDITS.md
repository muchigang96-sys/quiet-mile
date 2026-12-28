# Источники ассетов

Все перечисленные ниже файлы скачаны в проект. Для работы игры не требуется обращаться к внешним CDN. Масштаб и положение моделей изменены при размещении в сцене.

| Файл | Автор / источник | Лицензия | Изменения |
|---|---|---|---|
| `assets/models/walter.glb` | [Walter White 3D model by Ko6i — ko6i3models](https://sketchfab.com/3d-models/walter-white-3d-model-by-ko6i-2cc1a41600c84ea38c8018d04e9e3451), получено из [открытого каталога Objaverse](https://huggingface.co/datasets/allenai/objaverse/blob/main/glbs/000-120/2cc1a41600c84ea38c8018d04e9e3451.glb) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Из бюста выделена голова с сохранением UV и текстур; она подогнана к шее и прикреплена к кости головы полного скелетного тела. Метаданные источника сохранены в `walter-source.json`. |
| `assets/characters/m-old-caucasian.*` | [MakeHuman team / MPFB](https://github.com/makehumancommunity/mpfb2), подготовленная модель и атласы из [Revline](https://github.com/afraprg/revline/blob/main/docs/ASSETS.md) | CC0 1.0 | Тело с 53 костями, одеждой и обувью; исходная голова удалена, материалы одежды перекрашены в оливковый и цвет хаки. Используется ближний LOD. |
| `assets/characters/anims.glb` | [Quaternius Universal Animation Library](https://quaternius.itch.io/universal-animation-library) и [Library 2](https://quaternius.itch.io/universal-animation-library-2), открытая копия из Revline | CC0 1.0 | Циклы формальной ходьбы и бега перенесены на MakeHuman; добавлены плавное смешивание и коррекция контакта подошв. Спокойная стойка с дыханием создана для игры. |
| `assets/models/house.glb` | [Gray Suburban House — Mint](https://mint.gg/free-3d-models/gray-suburban-house) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Масштаб и размещение. Три текстуры встроены в GLB. |
| `assets/models/bungalow.glb` | [Brick Bungalow House — Mint](https://mint.gg/free-3d-models/brick-bungalow-house) | CC0 1.0 | Масштаб и размещение. Три текстуры встроены в GLB. |
| `assets/models/apartment.glb` | [Brick Apartment Building — Mint](https://mint.gg/free-3d-models/brick-apartment-building) | CC0 1.0 | Масштаб и размещение. Три текстуры встроены в GLB. |
| `assets/models/car.glb` | [Hot Hatch — 3DAssets.dev](https://3dassets.dev/assets/car-park-and-road-vehicle-fleet-hot-hatch-6b2d198f) | CC0 1.0 | Масштаб и ориентация. Модель использует PBR-материалы без растровых карт. |
| `assets/models/suv.glb` | [Mid-size SUV — 3DAssets.dev](https://3dassets.dev/assets/car-park-and-road-vehicle-fleet-mid-size-suv-949ce491) | CC0 1.0 | Масштаб и ориентация. Это универсальный внедорожник, не точная модель Pontiac Aztek. |
| `assets/textures/road-*.jpg` | [Aerial Asphalt 01 — Poly Haven](https://polyhaven.com/a/aerial_asphalt_01) | CC0 1.0 | Карты цвета, нормалей OpenGL и шероховатости, 1K. Масштаб UV настроен в сцене. |
| `assets/textures/concrete-*.jpg` | [Rough Concrete — Poly Haven](https://polyhaven.com/a/rough_concrete) | CC0 1.0 | Карты цвета, нормалей OpenGL и шероховатости, 1K. |
| `assets/textures/ground-*.jpg` | [Aerial Grass Rock — Rob Tuytel / Poly Haven](https://polyhaven.com/a/aerial_grass_rock) | CC0 1.0 | Карты цвета, нормалей OpenGL и шероховатости грунта, 1K. |
| `assets/environment/daylight.hdr` | [Kloofendal 48d Partly Cloudy (Pure Sky) — Greg Zaal, Jarod Guest / Poly Haven](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) | CC0 1.0 | 1K HDR-окружение для освещения, отражений и фона. |
| `vendor/` | [three.js r170](https://github.com/mrdoob/three.js/tree/r170) | MIT, полный текст в `vendor/LICENSE` | Локальные копии движка, GLTFLoader, RGBELoader, SkeletonUtils, DRACOLoader и официального декодера Draco из пакета three@0.170.0. |

Модели Mint созданы их системой генерации моделей; это не фотограмметрические сканы. Геометрия, UV и карты материалов загружаются из реальных файлов GLB.

## Персонаж Уолтера

В проект включена модель Walter White от Ko6i из публичного выпуска Objaverse. Лицензия CC BY подтверждена метаданными и страницей автора. Вход в Sketchfab не требуется.

Голова Ko6i соединена с полным телом MakeHuman на 53 костях, с текстурами кожи, одежды и обуви. Конечности деформируются с весами вершин; ходьба и бег используют перенесённые анимационные клипы Quaternius. Трейлер и NPC пока остаются процедурными.

Пользователь также может импортировать собственный GLB через паузу; такой файл сохраняется в IndexedDB на устройстве.

## Городские районы по фотореференсам

Городская жизнь: модели жителей, три типа фоновых автомобилей и автомобили у домов созданы из собственных примитивов. Одежда, окраска и маршруты задаются в проекте. Дополнительных внешних моделей или фотографических текстур для этого этапа нет.

11 авторских городских моделей, региональная жилая и промышленная архитектура: собственная геометрия и процедурные текстуры. Фотографии использованы только как референсы. Источники — Wikimedia Commons, UNM Albuquerque Modernism, Visit Albuquerque, The Guide to New Mexico Architecture, Albuquerque Museum и городской Rail Yards Master Plan. [Полный перечень и ограничения реконструкции](docs/references/city-architecture.md).

## География Альбукерке

- Улицы и железная дорога: [Bernalillo County — ABQ CAD RoadCenterline](https://services7.arcgis.com/uFAr0LUPy14bDaLg/ArcGIS/rest/services/ABQ_CAD_WFL1/FeatureServer/1), GIS Technology Section / Planning & Development Services. Снимок: `assets/map/real-city/source.json`; 40 547 исходных объектов, WGS84. [Каталог открытых данных CABQ](https://www.cabq.gov/gis/geographic-information-systems-data).
- Река: [NOAA NOHRSC / Rio Grande Watershed, Rivers](https://services.arcgis.com/ue9rwulIoeLEI9bj/ArcGIS/rest/services/Rio_Grande_Watershed_WFL1/FeatureServer/11), сохранено в `river-nohrsc.json`.
- GPS-ориентиры зданий: [городская выгрузка съёмочных мест](https://github.com/ABQOpenData/ABQGeoJSON/blob/master/filmlocations_fromesrijson.geojson), [Visit Albuquerque](https://www.visitalbuquerque.org/abq365/blog/post/breaking-bad-filming-locations-you-can-visit/) и источники в `docs/references/photo-reconstructions.md`.
- `scripts/build-real-city.py` создаёт автономные данные в масштабе 1 единица = 1 метр. Процедурная застройка, ширина дорог и рельеф стилизованы. [Метод, ограничения и воспроизведение](docs/references/real-city.md). Архивные ABQ RIDE-трассы сохранены только для истории; текущая карта их не использует.
- Для двери водителя используются штатные вращения `door-front-left` из CC0-моделей автомобилей; движения тела при посадке и IK рук созданы для этого прототипа. Трейлер получил отдельную дверь и интерьер кабины.

## Три здания из сериала

`landmarks.mjs` содержит отдельные игровые реконструкции дома Уолтера, A1A Car Wash и Los Pollos Hermanos. Геометрия, орнамент, текстуры штукатурки, кровли, кирпича, дерева и гравия, а также рисунки вывесок созданы для проекта. Для дорожного покрытия используются прежние CC0-материалы Poly Haven. Фотографии служили визуальными референсами; чужие фотографии не встроены в фасады или текстуры.

- Дом: [фотографии дома — NME](https://www.nme.com/news/tv/the-breaking-bad-house-is-up-for-sale-3826029), [вид фасада — Vanity Fair](https://www.vanityfair.it/gallery/breaking-bad-casa-serie-tv).
- A1A: [архивный вид автомойки времён сериала — TwistedSifter / Nancy Bymers](https://twistedsifter.com/2012/09/breaking-bad-locations-in-real-life/).
- Los Pollos: [кадр ресторана из сериала — MovieTravel](https://movietravel.org/blog/2018/1/21/breaking-bad-location). Рисунок с двумя цыплятами выполнен заново для игровой вывески, это не оригинальный файл логотипа.
- Положение Twisters сверено с городской выгрузкой съёмочных мест: `4257 Isleta Boulevard SW`, координаты −106.6854554, 35.0149365. На игровой карте участок расширен под масштаб персонажа и развёрнут к Isleta; географический центр здания сохранён.

Это моделированные приближения экстерьеров, а не фотограмметрия, строительные чертежи или точные цифровые двойники. Названия и образы из Breaking Bad принадлежат правообладателям сериала; проект неофициальный.

## Новые реконструкции экстерьеров

`src/filming-models.js`: дом Джесси, офис Сола и Lavandería Brillante — оригинальная геометрия и процедурные материалы по просмотренным фотографиям. Фото и кадры сериала в ассеты не включены и текстурами не являются. Источники визуальных референсов, географии и описание адаптации: [photo-reconstructions.md](docs/references/photo-reconstructions.md).

Дом Уолтера, A1A и Los Pollos переработаны по просмотренным фотографиям и кадрам периода сериала: [подробные источники и границы реконструкции](docs/references/photo-reconstructions.md). Геометрия и текстуры оригинальные; фото не включены в игровые ассеты. Стиль миниатюры и игровой масштаб сохраняются.

Дом Хэнка и Мари и дом Гуса: оригинальная геометрия, процедурные материалы, визуальная реконструкция по публичным фото. [Источники и описание приближений](docs/references/photo-reconstructions.md). Фотографии используются только как референсы и не распространяются с игрой.

Дом Майка и дуплекс Джесси/Джейн: собственные модели и процедурные материалы; [визуальные источники и допущения](docs/references/photo-reconstructions.md). Фотографии просмотрены как референсы и не включены в дистрибутив.

Crossroads Motel и Dog House Drive In: оригинальные модели, процедурные PBR-поверхности и общий атлас вывесок. Неоновая такса — собственный силуэт и трубчатая геометрия. [Просмотренные фотографии, географические источники и допущения](docs/references/photo-reconstructions.md). Референсные фотографии не включены в дистрибутив; Dog House добавлен как отдельная запись Visit Albuquerque, исходный каталог Fandom не изменён.

Штаб Туко и авторазборка Джо: оригинальная геометрия, процедурная интерпретация росписи Java Joe’s, собственные модели повреждённых машин и оборудования. [Просмотренные фотографии, привязка и допущения](docs/references/photo-reconstructions.md). Фотографии и исходная настенная роспись не копируются в игровые текстуры.

## Активная диорама: импортированные GLB-модели

Текущая версия Vite использует три здания Mint из таблицы выше (`house.glb`, `bungalow.glb`, `apartment.glb`) и следующие текстурированные автомобили. У каждой из шести моделей встроены карты цвета, нормалей и metallic/roughness. Исходные GLB сохранены без изменений.

| Файл | Автор / источник | Лицензия | Подготовка |
|---|---|---|---|
| `assets/models/sedan-textured.glb` | Mint, [White Car](https://mint.gg/free-3d-models/white-car) | CC0 1.0 | Масштаб, положение; из исходной геометрии получены средний и дальний LOD. |
| `assets/models/traffic-suv-textured.glb` | Mint, [Silver Luxury SUV](https://mint.gg/free-3d-models/silver-luxury-suv) | CC0 1.0 | Масштаб, положение; LOD с сохранением UV. |
| `assets/models/pickup-textured.glb` | Mint, [Blue Pickup Truck](https://mint.gg/free-3d-models/blue-pickup-truck) | CC0 1.0 | Масштаб и LOD; у автомобиля героя часть текстурированной сетки выделена в открывающуюся водительскую дверь. |

Файлы `*.lod.json` созданы из этих шести исходников скриптом `scripts/prepare-model-lods.mjs` с официальным Three.js SimplifyModifier (MIT). Сохраняются UV и исходные текстуры. Ночные окна определяются маской по цветовой карте; поверхности крыш исключаются по нормали. HDR Kloofendal из таблицы выше используется для освещения и отражений, фон диорамы остаётся управляемым суточным циклом.

Эти модели созданы Mint Modeler и опубликованы Mint под CC0; это готовые текстурированные игровые ассеты, а не фотограмметрия реальных домов Альбукерке. Участки, дороги и отдельные авторские модели узнаваемых мест сериала сохранены. Старая таблица с процедурным транспортом описывает предыдущий этап; в текущей диораме трафик и парковки используют GLB.

### Текстурированные деревья и кусты (декабрь 2026)

| Каталог `assets/vegetation/` | Источник | Лицензия |
|---|---|---|
| `tree_small_02` | Rico Cilliers / Poly Haven, [Small Tree 02](https://polyhaven.com/a/tree_small_02) | [CC0](https://polyhaven.com/license) |
| `island_tree_02` | Rob Tuytel, Rico Cilliers / Poly Haven, [Island Tree 02](https://polyhaven.com/a/island_tree_02) | CC0 |
| `shrub_02` | Rico Cilliers / Poly Haven, [Shrub 02](https://polyhaven.com/a/shrub_02) | CC0 |
| `wild_rooibos_bush` | James Ray Cock, Jenelle van Heerden / Poly Haven, [Wild Rooibos Bush](https://polyhaven.com/a/wild_rooibos_bush) | CC0 |

Скачаны glTF и PBR-текстуры 1K: цвет, нормали, roughness/metallic/AO, отдельная маска прозрачности листьев. JPG из glTF не содержит альфа-канала, поэтому маска PNG подключается явно. Для листьев используется alpha-test и двустороннее отображение с корректными тенями. Из наборов кустов выбрано по одному экземпляру; варианты поворота и размеров создаются при размещении.

`scripts/prepare-vegetation.mjs` создаёт три уровня детализации: стволы и ветви упрощаются через meshoptimizer (MIT), каждый отдельный лист дерева преобразуется в карточку по исходным UV и положению. На расстоянии листья равномерно прореживаются и увеличиваются для сохранения площади кроны. Сохраняются текстуры, нормали и раздельные материалы. В игру загружаются только `vegetation.gltf`, компактный `vegetation.bin` и текстуры; тяжёлые `source.gltf` и исходные BIN не входят в сборку. Для повторной подготовки нужны исходники, доступные по ссылкам выше через API `https://api.polyhaven.com/files/<id>`.

Это художественный подбор растительности для пустынного города, а не точная ботаническая реконструкция Альбукерке. В частности, rooibos — растение Южной Африки, здесь оно используется как визуальный вариант сухого кустарника. Авторские кактусы и юкки сохранены.

### Персонажи текущей диорамы (декабрь 2026)

В текущем Three.js/Vite-проекте используются полный скелетный Уолтер и шесть текстурированных прохожих. Тело Уолтера — `m-old-caucasian`, голова Ko6i — из таблицы в начале документа. Все атласы загружаются локально. Ссылка «АВТОРЫ ПЕРСОНАЖЕЙ» в игре ведёт на `public/character-credits.html` с обязательной атрибуцией CC BY 4.0, ссылками на модель, автора, лицензию и описанием изменений.

Дополнительные файлы `assets/characters/{m-young-caucasian,m-middle-african,m-middle-asian,f-young-caucasian,f-middle-african,f-old-asian}.{glb,webp}` и соответствующие `_n.webp`: MakeHuman team / MPFB (Data Collection AB, Joel Palmius, Jonas Hauquier), **CC0 1.0**. Подготовленные пропорции, одежда, атласы, три LOD и скелет получены из [Revline — Characters](https://github.com/afraprg/revline/tree/main/client/assets/characters); [описание лицензий и подготовки](https://github.com/afraprg/revline/blob/main/docs/ASSETS.md). Исходные материалы и модели не перекрашены у прохожих; у Уолтера одежда оливковая/хаки.

`src/character-rig.js` адаптирует существующий код проекта к метрам и Three.js из npm: перенос CC0-анимаций Quaternius на пропорции тела, контакт стоп, ожидание/ходьба/бег, сгибание суставов при посадке и удержание посылки. `src/crowd-renderer.js` запекает матрицы костей в текстуру (32 кадра для ожидания и 32 для ходьбы на модель) и анимирует прохожих на GPU, включая нормали и теневую геометрию. Фаза шага зависит от пройденного расстояния; при остановке персонажи плавно переходят к ожиданию. На близком плане не более 24 детальных прохожих, на среднем — 80, остальные используют исходный дальний LOD с теми же текстурами и скелетной деформацией. При скрытии от дождя модель убирается вместе с персонажем симуляции.

### Сюжетные персонажи: 11 скелетных моделей

| Файл | Источник | Лицензия / подготовка |
|---|---|---|
| `assets/characters/cast/gus.glb` | [Gus Fring 2.0 — ko6i3models](https://sketchfab.com/3d-models/gus-fring-20-ac526656f0494dada3cbfe55e57691e1); [публичный файл Objaverse](https://huggingface.co/datasets/allenai/objaverse/blob/main/glbs/000-136/ac526656f0494dada3cbfe55e57691e1.glb) | CC BY 4.0. Голова выделена из исходной сетки, подогнана и прикреплена к кости головы. |
| `assets/characters/cast/saul.glb` | [Saul Goodman — César da Mata / Zearth](https://sketchfab.com/3d-models/saul-goodman-531a84899eb44401a1ff5d8f735aa6ad); [публичный файл Objaverse](https://huggingface.co/datasets/allenai/objaverse/blob/main/glbs/000-146/531a84899eb44401a1ff5d8f735aa6ad.glb) | CC BY 4.0. Голова выделена, масштабирована, установлена на скелетное тело. |
| `assets/characters/cast/portraits.png` | Создано для проекта через imagegen, 3×3 портретных текстуры | Сгенерированная художественная интерпретация лиц; не сканы актёров и не фотографии из сериала. |

Атлас содержит Джесси, Майка, Хэнка, Скайлер, Туко, Богдана, Мари, Джейн и Джо, слева направо и сверху вниз. Первоначально для этих девяти героев использовались существующие CC0-тела MakeHuman с изменёнными пропорциями головы/тела, одеждой и фронтальной проекцией портретной текстуры на объёмную скелетную голову. Задняя и боковая поверхности сохраняют исходный материал. Это авторские версии с ограниченным портретным сходством, а не девять скачанных моделей актёров. Пять готовых портретных ассетов и шесть авторских вариантов отмечены отдельно в `storyProfile.likeness`.

`src/story-cast-profiles.js` задаёт рост, телосложение, одежду, темп и амплитуду жестов. `src/story-character-model.js` сохраняет UV, веса костей и нормали, добавляет материал одежды и галстуки. `src/story-cast.js` размещает героев у сюжетных локаций, выбирает свободное место вне зданий и заборов, проверяет короткие прогулки на препятствия и останавливает персонажа рядом с Уолтером для разговора. Базовые анимации — Quaternius CC0 с прежней адаптацией; жесты и повороты головы добавлены в проекте. Обязательная атрибуция также доступна в игре на странице «АВТОРЫ ПЕРСОНАЖЕЙ».

Дополнительная подготовка сюжетных героев: для Джесси создана объёмная вязаная шапка, для Скайлер, Мари, Джейн и Богдана — слои текстурированных прядей и поверхность волос. Геометрия и мелкие текстуры волос/вязки созданы кодом проекта, закреплены на кости головы. У портретных моделей подогнаны обрезка и переход к шее. Приглушены исходные рисунки на одежде, галстуки закреплены на верхней части скелета. В `WalterMotion` сохраняется чистая поза анимации перед жестами и IK: это предотвращает накопление поворотов из-за кеширования неизменившихся треков в Three.js PropertyMixer.

### Установленные портреты Джесси, Майка и Хэнка

- `assets/characters/cast/jesse.glb`: [Jesse Pinkman 3D model by Ko6i](https://sketchfab.com/3d-models/jesse-pinkman-3d-model-by-ko6i-de1c423c492544e0a8b5d78bea7b0202) — ko6i3models, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). GLB с текстурой 4K скачан через штатную кнопку Sketchfab после входа пользователя. Голова выделена из бюста, подогнана к шее и закреплена на анимированном теле MakeHuman.
- `assets/characters/cast/mike.glb`: [Mike Ehrmantraut](https://sketchfab.com/3d-models/mike-ehrmantraut-54de41367dc74b758f1e63ae54254c3b) — ko6i3models, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). GLB с текстурой 4K скачан через штатную кнопку Sketchfab после входа пользователя. Голова выделена из бюста, подогнана к шее и закреплена на анимированном теле MakeHuman.
- `assets/characters/cast/hank.glb`: [Hank 3D model](https://sketchfab.com/3d-models/hank-3d-model-8ac266972fb84cd4a96ab87e13ff3c85) — ko6i3models, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). GLB с текстурой 4K скачан через штатную кнопку Sketchfab после входа пользователя. Голова выделена из бюста, подогнана к шее и закреплена на анимированном теле MakeHuman.

Эти три модели заменяют прежние художественные головы и больше не используют атлас лиц или процедурные волосы. Скайлер, Мари, Джейн, Туко, Богдан и Джо пока сохраняют художественные версии. Портрет Скайлер на Sketchfab недоступен для скачивания и не включён в игру.

### Архитектурная отделка, версия 2

`src/architecture-surfaces.js`: собственные бесшовные текстуры, карты нормалей и шероховатости, развёртки в метрах. Фото используются как визуальные референсы, в ассеты не включены. Переработка форм и список источников: [location-rework-v2.md](docs/references/location-rework-v2.md). Для кузовов на разборке используются деформированные копии уже включённых локальных моделей транспорта с исходными текстурами; их авторы и лицензии перечислены выше.

### Окружение съёмочных кварталов

`src/neighborhood-context.js`, `src/neighborhood-houses.js`, `src/neighborhood-streets.js`, `src/neighborhood-street-renderer.js`, `src/street-junctions.js`: собственные правила застройки, геометрия, атлас уличных табличек и детали окружения. Фотореференсы и ограничения: [neighborhoods.md](docs/references/neighborhoods.md). Изображения источников не включались в ассеты. Используются уже включённые GIS-данные и CC0-растения; их атрибуция приведена выше.

### Карта города

[City Neighborhood Associations](https://www.arcgis.com/home/item.html?id=c99e0ddd2ede4c57bf7f4a9bfd3ea82e) — контуры 144 ассоциаций. [© OpenStreetMap contributors, ODbL](https://www.openstreetmap.org/copyright) — дополнительные границы, кварталы и ориентиры. Дорожная сеть Bernalillo County.
