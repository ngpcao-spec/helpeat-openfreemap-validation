# Helpeat · Finalisation OpenFreeMap V1

La version de validation existante affiche dans Hôm nay les restaurants associés aux suggestions du moment. La liste est sélectionnée au démarrage. La carte Dark reprend les photos disponibles, les fiches des plats, les notes HOME Reviews, les prix, les distances et les liens existants vers Google Maps.

- [Ouvrir la version de test](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/)
- [Recette de dix adresses distinctes](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/?scenario=distinct)
- [Commit source b80cc3d](https://github.com/ngpcao-spec/helpeat/commit/b80cc3d1e2bb3e94e5d374ed19047611047f95db)
- [Commit Pages fc28be1](https://github.com/ngpcao-spec/helpeat-openfreemap-validation/commit/fc28be1aca834df4858d7590981fb36bc83670c7)
- [Publication GitHub Actions](https://github.com/ngpcao-spec/helpeat-openfreemap-validation/actions/runs/50489673507)
- [Capture iPhone VI en WebKit](iphone-carte-vi.png) · [Capture iPad FR en WebKit](ipad-carte-fr.png)
- [Résultats détaillés du navigateur](verification-pages.json) · [Relevé du catalogue](audit-catalogue-gps.json)

Pour la recette sur iPhone ou iPad, ouvrir l’aperçu dans le même navigateur qu’une session Helpeat valide, puis sélectionner « Bản đồ » / « Carte ». La version d’essai affiche une sélection simulée. Elle utilise la session existante pour lire le catalogue, avec une seule requête de lecture par chargement réussi. Le catalogue privé reste accessible par son RPC authentifié. Les coordonnées des restaurants de test viennent de ce RPC et les tests automatisés rejouent un extrait réel de la projection.

## Couverture et transmission

Les vérifications en lecture seule du projet HOME Reviews ont relevé **201 établissements actifs**, **201 couples GPS numériques et valides** et **201 correspondances d’identité** entre l’établissement et son profil Google Maps. Les champs source sont profile.identity.coordinates.latitude et profile.identity.coordinates.longitude dans private.google_place_profiles.

La projection commune Daily active publie **117 établissements street food**, tous associés au bon établissement et aux coordonnées exactes de leur profil source. Ce nombre décrit la couverture de Daily. La carte limite ses repères aux restaurants des plats présents dans la sélection courante.

L’adaptateur navigateur rattache l’objet mapPosition au restaurant principal après la sélection, à partir de l’identifiant de l’établissement et du catalogue que Daily a déjà chargé. Les rangs, prix, notes et distances continuent de provenir de leurs parcours habituels. Un repère présente tous les plats recommandés à la même adresse.

## Contrôles

| Contrôle | Résultat | Preuve et périmètre |
| --- | --- | --- |
| Coordonnées et identifiants | OK | Requêtes SQL en lecture seule. 201/201 actifs et 117/117 dans Daily. |
| Sélection, classement, scores et distances | OK | Tests du dépôt sur les résultats du moteur rejoués, avec projection des coordonnées après la sélection. |
| Carte et liste | OK | Dix plats répartis sur cinq repères et dix plats sur dix repères lors du scénario distinct. |
| Style et carte interactive | OK | Style Dark, vraies tuiles, sprites, polices et worker en HTTPS. Zoom, déplacement et sélection contrôlés. |
| Photos, fiches et itinéraires | OK | Photos de plats, repères numérotés, fiches existantes, prix et score. Ouverture du lien externe Google Maps en navigateur. |
| Position utilisateur | OK | GPS autorisé et refusé simulés. Point bleu, recentrage, absence de distance sans position dans les parcours couverts. |
| Exclusions et positions manquantes | OK | Marques et fiches remplacées après actualisation. Les résultats sans position valide restent dans la liste. |
| Coupures réseau | OK | Pannes du style et des tuiles simulées séparément. Message explicite et accès immédiat à la liste. |
| Démarrage et mode PWA navigateur | OK | Liste par défaut, aucun téléchargement cartographique au démarrage, manifeste et service worker de l’aperçu vérifiés. |
| Chrome et Android émulé | OK | Chrome de bureau et repères contrôlés au format Android émulé. |
| iPhone et iPad émulés | OK | WebKit aux formats 390 × 844 en vietnamien et 820 × 1180 en français, interaction tactile émulée. |
| Non-régression | OK | 91 tests du dépôt. Deux rejeux du frontend avec des réponses simulées ont contrôlé le bandeau, le journal, la confirmation d’un repas et le formulaire de recherche entre amis. |
| Connexion Google réelle et notifications sur un compte réel | Non vérifié | Les tests couvrent le parcours OAuth, les autorisations, les paramètres et les notifications avec des données simulées. |
| Lecture de la page de test avec une session Google réelle | Non vérifié | Les captures et les scénarios de recette rejouent un extrait réel de la projection. Le RPC exige une session autorisée. |
| Safari et PWA sur appareils physiques | Non vérifié | La recette de cette version reste à faire sur iPhone, iPad et Android physiques. |

Le rejeu de l’URL publiée a réussi **13 contrôles** avec le catalogue de test et les ressources cartographiques publiques. Zéro erreur JavaScript pendant ce rejeu. La vérification de production confirme que le rôle anonyme n’a pas le droit d’exécuter le RPC et que celui-ci contrôle l’identité Google. La requête HTTP anonyme lancée depuis l’environnement de test a dépassé son délai de réponse.

## Performances et coûts

Le module cartographique, son worker et ses styles représentent environ **424 ko compressés** hors tuiles. Le navigateur les charge au premier passage en mode Carte. La carte conserve son instance lors du retour depuis la liste ou la fiche du plat. Le cache PWA démarre sans ces ressources.

L’ajout des coordonnées augmente de **506 octets bruts** la taille de dix suggestions dans l’objet local hydraté. La requête et la réponse du moteur IA conservent leur format et les coordonnées sont reprises du catalogue habituel, sans lecture Supabase par établissement.

Sur l’URL publiée, le rejeu a mesuré 2040 ms pour la liste, 1978 ms pour le premier rendu de la carte et 739 ms pour le retour sur la carte déjà chargée. Ces mesures incluent le réseau du test et une réponse du catalogue rejouée en navigateur. Elles ne mesurent pas la latence de la base sur un appareil réel.

Le coût supplémentaire constaté est de **0 USD**. Aucun appel IA, Apify, Overture Maps, Google Maps Cloud ou géocodage. GitHub Pages, Supabase et l’instance publique OpenFreeMap sont les services existants utilisés. La carte consomme de la bande passante sur l’appareil et dépend de la disponibilité de l’instance publique. [Présentation OpenFreeMap](https://openfreemap.org/) · [Attributions OpenFreeMap](https://openfreemap.org/quick_start/)

## Provenance et restrictions de licence

L’audit attribue **124 positions à l’import initial Google Maps**, **20 aux archives d’avis Google Maps** et **57 aux fiches Google Maps Place Details**, avec le champ location documenté pour ces 57 fiches. Les 144 premières positions portent une provenance du champ coordinates dans la liaison d’import Apify. L’autorisation interne permet le travail de validation, tandis que les droits de réutilisation de la source restent à confirmer.

Les conditions de Google Maps prévoient des restrictions de copie et de redistribution. Les conditions générales non EEE de Places API comportent aussi une restriction d’utilisation de son contenu avec une carte tierce. L’applicabilité précise dépend de la source et du contrat qui couvrent les données collectées. Les conditions d’Apify renvoient aux conditions applicables aux services tiers. [Conditions Google Maps](https://www.google.com/intl/en_us/help/terms_maps/) · [Conditions Google Maps Platform](https://cloud.google.com/maps-platform/terms) · [Conditions propres à Places API](https://cloud.google.com/maps-platform/terms/maps-service-terms) · [Conditions Apify](https://docs.apify.com/legal/general-terms-and-conditions)

La recette sur appareils physiques et la clarification des droits restent les deux points ouverts avant la validation de production. Les contrôles distants situent le site Helpeat de production au commit b40f05e et le prototype indépendant au commit 0bb6cd8.

## Fichiers modifiés

- public/app.mjs et public/copy.mjs pour le rendu de l’aperçu et les messages d’accès et de coordonnées indisponibles.
- public/daily-map-positions.mjs et public/daily-map.mjs pour la transmission et le rendu des coordonnées du catalogue.
- public/daily-map-validation.mjs pour la lecture authentifiée de l’aperçu et ses scénarios.
- public/supabase.mjs pour rattacher les positions aux résultats de Daily après la sélection.
- test/daily-map.test.mjs et vite.config.mjs pour les tests et la configuration du build de validation.

[Diff des huit fichiers source](https://github.com/ngpcao-spec/helpeat/compare/409e336b56102f45029ae44aaa0bb55ae65a5f1a...b80cc3d1e2bb3e94e5d374ed19047611047f95db)
