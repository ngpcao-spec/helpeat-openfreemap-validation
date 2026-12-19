# Helpeat · Validation OpenFreeMap dans Hôm nay

Le sélecteur Danh sách / Bản đồ est placé au-dessus des suggestions. La liste est sélectionnée au démarrage. La carte Dark affiche les restaurants de la sélection courante à partir du résultat déjà hydraté par le client. Deux plats ou plus à la même adresse partagent un repère. La fiche reprend la photo autorisée, le score, le prix du plat, la distance déjà calculée quand elle est disponible, le détail du plat et le lien externe Google Maps.

- [Aperçu GitHub Pages](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/)
- [Révision source publiée](https://github.com/ngpcao-spec/helpeat/commit/409e336b56102f45029ae44aaa0bb55ae65a5f1a)
- [Révision GitHub Pages](https://github.com/ngpcao-spec/helpeat-openfreemap-validation/commit/a630c58b5246b2652d8627be33a668e93529b901)
- [Publication GitHub Actions](https://github.com/ngpcao-spec/helpeat-openfreemap-validation/actions/runs/50486662441)
- [Capture WebKit iPhone en vietnamien](iphone-carte-vi.png) · [Capture WebKit iPad en français](ipad-carte-fr.png)
- [Résultats automatisés sur la page publiée](verification-pages.json)

## Périmètre de l’aperçu

La session est simulée. Les dix résultats initiaux reprennent des offres documentées de Nha Trang, ordonnées pour tester cinq repères et deux restaurants à plusieurs plats. Les cinq illustrations réutilisées proviennent du prototype validé. Après actualisation avec exclusions, la liste affiche deux nouveaux plats. La carte affiche le seul restaurant de cette nouvelle sélection qui dispose d’une position vérifiée. Le scénario d’échec total de couverture conserve les dix plats dans la liste.

Le code cartographique est désactivé par défaut dans le build de production. Le commit b40f05eb898de409e651c118b06811b01ac22a68 a été relevé sur la branche de production avant et après la publication de l’aperçu. Le déploiement a ciblé un dépôt Pages séparé.

## Contrôles

| Contrôle | Résultat | Observation |
| --- | --- | --- |
| Suite du dépôt Helpeat et hydratation Daily simulée | OK | 90 tests réussis. Contrôle du rang, du restaurant, du lien vers le détail et de la distance héritée. |
| Démarrage, liste et PWA | OK | Dix suggestions, manifeste standalone, service worker actif dans le périmètre de la page d’essai. Zéro ressource cartographique demandée au démarrage. |
| Liste / Carte, style Dark, zoom et déplacement | OK | Style, tuiles vectorielles, polices, sprites et worker chargés via HTTPS. Instance et canevas réutilisés au retour de la liste. Message de chargement retiré à l’état prêt. |
| Correspondance carte et liste | OK | Dix plats retrouvés sous cinq repères. Sélection des cinq adresses, illustrations chargées, choix des plats par adresse. |
| Fiche, prix, score et itinéraire | OK | Prix de 40 000 ₫ contrôlé sur le plat correspondant. Fiche existante ouverte. L’itinéraire a ouvert le lien du bon établissement dans un nouvel onglet. |
| Position de l’utilisateur | OK | Autorisation et refus simulés dans le navigateur. Point bleu et recentrage vérifiés. La carte fonctionne après refus. |
| Exclusions et positions indisponibles | OK | Rendu actualisé sur la nouvelle sélection. Repère numéroté en l’absence de photo. En l’absence de position autorisée, retour à la liste. |
| Coupure OpenFreeMap | OK | Coupure du style et coupure des tuiles simulées séparément. Message explicite et retour à la liste dans les deux cas. |
| WebKit aux formats iPhone et iPad | OK | Dimensions 390 × 844 en VI et 820 × 1180 en FR, interaction tactile émulée et zéro défilement horizontal. |
| Installation native sur iPhone et iPad physiques | Non vérifié | Le service worker et le manifeste ont été contrôlés en navigateur. |

## Performances et coûts

Le build activé ajoute environ 1,6 ko compressé au JavaScript nécessaire au démarrage par rapport au même build avec l’option carte désactivée. Le code, le worker et les styles MapLibre représentent environ 424 ko compressés ensemble, hors tuiles. Le parcours Liste charge zéro octet de ces ressources, y compris lors de l’installation du service worker.

Sur une exécution Chromium via GitHub Pages, la liste est apparue en 1,38 s après la navigation. Le premier rendu cartographique a pris 1,96 s après le clic et le rebasculement sur la même carte 1008 ms. Les mesures WebKit ont donné 5,06 s au format iPhone et 2,82 s au format iPad pour le premier rendu. Ces mesures ponctuelles incluent le navigateur et le réseau du test.

Le coût supplémentaire de la validation est de 0 USD. Les dix plats, les exclusions et les autorisations sont simulés. Zéro appel IA, zéro appel d’API Google Maps Cloud, zéro relance Apify et zéro écriture en base. Le bouton d’itinéraire ouvre une URL standard Google Maps. [Documentation OpenFreeMap](https://openfreemap.org/quick_start/)

## Provenance et droits des positions

La lecture de HOME Reviews a confirmé 201 établissements actifs et 201 couples GPS numériques dans les champs profile.identity.coordinates.latitude et profile.identity.coordinates.longitude de private.google_place_profiles. Les identifiants d’établissement et de fiche Maps concordent dans les 201 enregistrements.

- **124** positions proviennent de l’import initial Google Maps. La provenance du champ coordinates figure dans profile.binding.apify_sources.
- **20** positions proviennent des archives d’avis Google Maps, avec la même traçabilité par champ.
- **57** positions proviennent de fiches Google Maps Place Details. Le profil cite location comme champ source et référence le travail de collecte.

L’autorisation d’utiliser ces 201 positions sur OpenFreeMap reste à établir. Le passage par Apify laisse les droits de la donnée source à vérifier. L’audit nominatif est livré sous forme de CSV local avec les identifiants, les adresses et la traçabilité. [Conditions Google Maps Platform](https://cloud.google.com/maps-platform/terms) · [Conditions par service](https://cloud.google.com/maps-platform/terms/maps-service-terms) · [Conditions Google Maps](https://www.google.com/intl/en_us/help/terms_maps/) · [Conditions Apify](https://docs.apify.com/legal/general-terms-and-conditions)

L’aperçu utilise les cinq positions déjà contrôlées dans Overture Maps, associées à l’identifiant stable et à l’adresse vérifiée. Un changement d’adresse empêche la réutilisation du repère. La position de Cảm Động est documentée à l’échelle du bâtiment. [Preuves des cinq positions](https://github.com/ngpcao-spec/helpeat-openfreemap-test/tree/0bb6cd81dd18b19741007c0153b1ef1af38191e3#positions-et-provenance) · [Attributions Overture](https://docs.overturemaps.org/attribution/) · [Licence CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/)

| Établissement | Latitude | Longitude | Précision |
| --- | ---: | ---: | --- |
| NHÀ HÀNG CẢM ĐỘNG | 12.24029 | 109.19355 | Bâtiment nº 09 |
| Nem Nướng Hồng Vũ | 12.2358148 | 109.18131147 | Point d’intérêt |
| Bánh xèo cô Xuyên | 12.24032634 | 109.18804223 | Point d’intérêt |
| Cơm Gà Xối Mắm B-Food | 12.24669226 | 109.18909771 | Point d’intérêt |
| Cơm Gà Phố Hội | 12.24013323 | 109.18884892 | Point d’intérêt |

Pour les 196 établissements sans position indépendante contrôlée, la suite proposée est de rapprocher les fiches d’Overture par nom et adresse. Chaque rapprochement conserverait l’identifiant source, la version, la licence, l’élément qui permet de distinguer l’établissement et le niveau de précision. Les cas ambigus resteraient dans la liste et pourraient être vérifiés manuellement à partir d’OpenStreetMap ou d’une source autorisée de l’établissement. La publication en production reste conditionnée à la confirmation des droits et aux contrôles sur les appareils.

## Fichiers source

- [Diff complet Helpeat](https://github.com/ngpcao-spec/helpeat/compare/b40f05eb898de409e651c118b06811b01ac22a68...409e336b56102f45029ae44aaa0bb55ae65a5f1a)
- Interface et textes dans public/app.mjs, public/copy.mjs, public/icons.mjs, public/index.html et public/styles.css.
- Carte, positions vérifiées et données de validation dans public/daily-map.mjs, public/daily-map.css, public/daily-map-positions.mjs et public/daily-map-validation.mjs.
- Transmission des positions dans l’adaptateur frontend public/supabase.mjs, après la sélection Daily.
- Dépendance, compilation à la demande et périmètre PWA dans package.json, package-lock.json et vite.config.mjs.
- Tests d’hydratation et de regroupement dans test/daily-map.test.mjs.
