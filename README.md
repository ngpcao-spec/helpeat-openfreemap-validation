# Helpeat OpenFreeMap V1 · Validation isolée

L’aperçu de Hôm nay utilise une sélection simulée de dix plats et lit leurs coordonnées dans le catalogue HOME Reviews, en lecture seule. Après « Gợi ý món khác », deux autres plats permettent de vérifier le remplacement des repères et le rendu sans illustration.

Se connecter à Helpeat dans le même navigateur, puis ouvrir l’aperçu et choisir « Bản đồ » / « Carte ». Le test utilise la session Helpeat existante pour la lecture du catalogue. L’aperçu affiche la liste si la session est absente ou expirée. Le bouton de géolocalisation demande l’autorisation du navigateur.

- [Ouvrir l’aperçu GitHub Pages](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/)
- [Tester dix restaurants distincts à partir du catalogue autorisé](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/?scenario=distinct)
- [Branche source Helpeat](https://github.com/ngpcao-spec/helpeat/tree/codex/helpeat-openfreemap-integration)
- [Révision source du build publié](site-v1/source-revision.txt)
- [Licence MapLibre GL JS](site-v1/licenses/MapLibre-GL-JS.txt)

## V2 dans « Đi ăn cùng nhau »

[Ouvrir la version de test V2](https://ngpcao-spec.github.io/helpeat-openfreemap-validation/v2/#outing). Ouvrir ce lien dans le navigateur où une session Helpeat est déjà active pour autoriser la lecture du catalogue. L’aperçu utilise une sélection simulée et affiche les coordonnées et photos présentes dans le catalogue HOME Reviews pour les restaurants concernés. Les requêtes de recherche de l’aperçu sont servies dans le navigateur.

Le mode Liste est sélectionné au départ. Utiliser « Tìm quán ăn », puis « Bản đồ ». « Xem chi tiết » amène à la fiche existante. « Tìm quán khác » ajoute une série à la recherche en cours. Pour obtenir une sélection simulée différente, renseigner le champ des envies et lancer une nouvelle recherche.

- [Source V2 dans Helpeat](https://github.com/ngpcao-spec/helpeat/tree/codex/helpeat-openfreemap-v2)
- [SHA source de l’aperçu V2](site-v1/v2/source-revision.txt)
- [Audit V1 de provenance et de droits de réutilisation](https://github.com/ngpcao-spec/helpeat-openfreemap-validation/blob/2193fc1adf65daee780416807f767b55d9f1bdbe/evidence/v1-catalogue/rapport.md)
