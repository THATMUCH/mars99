# HANDOFF — Erreurs Google (avis + carte de l'annuaire)

Date : 2026-11-30 · Branche : `idyt`

## Objectif

Faire disparaître deux erreurs Google sur idyt.com :

1. **Avis Google** (blocs témoignages) : « Erreur lors de la récupération des avis Google : You must enable Billing on the Google Cloud Project… ».
2. **Carte de l'annuaire** (plugin Agile Store Locator, `asl_locator`) : console `Google Maps JavaScript API error: ApiTargetBlockedMapError`, suivie de `TypeError … 'getMap'`.

Les deux erreurs viennent de la configuration Google Cloud (facturation, restrictions de clé), pas d'un bug du thème.

## Décisions prises et pourquoi

| Décision | Raison |
|---|---|
| **Aucun code modifié pour l'instant.** | Le thème fonctionne comme prévu. Les causes sont côté Google Cloud. |
| **Séparer en deux clés API** : une pour la carte (navigateur), une pour les avis (serveur). | Les restrictions utiles pour chacune sont incompatibles. Les référents HTTP ne s'appliquent qu'aux appels navigateur. Un appel PHP n'envoie pas de `Referer`, donc Google le rejette avec `REQUEST_DENIED`. |
| **Clé « carte »** : restriction d'application = Sites Web (`https://www.idyt.com/*`, + `https://idyt.com/*` et l'URL locale si besoin). Restriction d'API = **Maps JavaScript API** + celles que le plugin utilise (Geocoding, Places, Directions ou Routes, à confirmer). | `ApiTargetBlockedMapError` = la restriction d'API de la clé actuelle n'inclut pas Maps JavaScript API. Elle avait été limitée à Places pour les avis. |
| **Clé « avis »** : restriction d'API = **Places API** uniquement (l'entrée sans « (New) »). Restriction d'application = adresses IP du serveur OVH, ou Aucune si l'IP n'est pas stable. | Le code appelle l'endpoint legacy `maps.googleapis.com/maps/api/place/details/json`. |
| Si l'IP sortante OVH n'est pas stable (mutualisé) : application = Aucune, avec quota journalier et alerte de budget sur Places API. | Le quota limite le coût en cas de fuite de la clé. Le cache de 24 h limite déjà le nombre d'appels. |
| **Ne pas migrer vers Places API (New) tant que ce n'est pas nécessaire.** | À faire seulement si Places API (legacy) n'est pas activable sur le projet. Google ne permet plus de l'activer sur les projets créés après mars 2025. |

Hébergement : **OVH** (pas Hostinger, malgré les outils MCP Hostinger disponibles dans la session).

## État actuel

**Établi**
- Cause de l'erreur d'avis : le projet Cloud de la clé n'a pas de facturation activée.
- Cause de l'erreur de carte : restriction d'API de la clé qui exclut Maps JavaScript API.
- Les `ERR_BLOCKED_BY_CONTENT_BLOCKER` de la console viennent d'un bloqueur de publicités, sans rapport.
- Les avertissements de dépréciation `DirectionsService` / `DirectionsRenderer` et `loading=async` viennent du plugin. Ils ne bloquent pas la carte.

**Pas encore vérifié** (actions côté Google Cloud / WordPress, hors dépôt)
- Facturation réellement activée sur le projet.
- « Places API » activée dans la bibliothèque du projet (la capture montrait « Places API » cochée dans la liste de restrictions de la clé, ce qui ne prouve pas l'état du projet).
- Quelles API appelle le plugin Agile Store Locator (son code n'a pas été lu).
- IP sortante réelle du serveur OVH.

**Limites connues du code, non corrigées**
- Les erreurs de l'API ne sont pas mises en cache dans `mars_get_google_reviews()`. Tant que l'erreur dure, chaque page vue refait un appel Google (timeout 5 s).
- Le message d'erreur brut de Google est affiché tel quel, sans test de droits, dans les trois blocs.

## Fichiers clés

- [inc/google-reviews-api.php](inc/google-reviews-api.php) : `mars_get_google_reviews()`, appel Places legacy, cache par transient `mars_google_reviews_*`, cron de rafraîchissement quotidien.
- [blocks/testimonials/block-testimonials.php](blocks/testimonials/block-testimonials.php) (affichage de l'erreur ~l.254)
- [blocks/testimonials-slider/block-testimonials-slider.php](blocks/testimonials-slider/block-testimonials-slider.php) (~l.200)
- [blocks/google-reviews/block-google-reviews.php](blocks/google-reviews/block-google-reviews.php) (~l.231)
- `blocks/*/…-init.php` : champs ACF `google_place_id` / `place_id` et clé API.
- Plugin Agile Store Locator (hors thème, `wp-content/plugins/`) : fournit la carte de l'annuaire. Sa clé se règle dans ses propres réglages.

## Prochaines étapes

1. Google Cloud : activer la facturation sur le projet, vérifier que Places API est activée.
2. Créer la clé « avis » (Places API uniquement, restriction IP ou Aucune + quota), la saisir dans le champ API des blocs avis.
3. Sur la clé de l'annuaire, cocher Maps JavaScript API et les API réellement utilisées par le plugin (lire son code pour confirmer), garder les référents HTTP.
4. Attendre quelques minutes, vider les caches, supprimer les transients `mars_google_reviews_*`, recharger idyt.com et l'annuaire.
5. Si Places API (legacy) est inactivable : migrer `mars_get_google_reviews()` vers `GET https://places.googleapis.com/v1/places/{id}` avec les en-têtes `X-Goog-Api-Key` et `X-Goog-FieldMask` (`displayName,rating,userRatingCount,reviews,googleMapsUri`), en gardant le même format de retour pour ne pas toucher aux blocs. Cocher alors Places API (New).
6. Optionnel : mettre l'erreur en cache 10 à 15 min dans `mars_get_google_reviews()` et afficher le message d'erreur seulement si `current_user_can('manage_options')`.
7. Si l'IP OVH doit être restreinte : mesurer l'IP sortante avec un appel PHP temporaire à un service d'écho d'IP (`wp_remote_get`), puis supprimer ce test.
