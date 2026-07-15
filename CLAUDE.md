# Projet Signatures — Règles permanentes

## Pages FIGÉES (ne jamais modifier structure / design / styles / espacements / composants sans demande explicite de refonte)
- `Accueil - Signatures.dc.html`
- `Réservation - Signatures.dc.html`
- `Osmose - Signatures.dc.html`
- `Design System - Signatures.dc.html`
- `Identité - Monogramme & Palette.dc.html`
- `Identité - Pistes de nom.dc.html`
- **`Logement - Modèle.dc.html` — MODÈLE OFFICIEL FIGÉ.** Ne plus toucher sa structure ni son design.

## Créer un nouveau logement
Toujours partir de `Logement - Modèle.dc.html` et ne changer QUE les `data-props`
(le bloc `data-props` JSON). Ne pas modifier le template ni la logique du modèle.
### RÈGLE THÈMES (à partir de cette version) — deux thèmes uniquement
- **Signature Dark** = OSMOSE UNIQUEMENT (ambiance `sombre`, fond noir + accents champagne). Osmose figé.
- **Signature Light** = TOUS les autres logements (ambiance `claire` : fond ivoire/crème, surfaces claires, texte anthracite). Même navbar/footer/composants/espacements/animations.
- Seul l'**accent** change par logement : Le Clos de Saint Jo → pierre/bronze `#8C7A66` · Into the Wine → bordeaux profond `#6B2D38` · Mid Century → vert sauge.
- Ne plus créer de nouvelles ambiances. (historique/familiale/professionnelle restent dans le modèle mais ne sont plus utilisées.)

Props disponibles : nom, sousTitre, categorie, ville, quartier, prixNuit, note, nbAvis,
accent, ambiance (sombre = Osmose | claire = tous les autres), accentText,
rentalId, icalId, bookingUrlBase, descTitre, phraseSensorielle, quartierTexte,
equipementsPrincipaux[], galerie[], descriptionLongue[], sejours[], equipementsDetail[], avis[].

## SuperHote (prod, à brancher plus tard)
Voir `Note technique - Calendrier SuperHote.md`. Proxy iCal même-origine (CORS).
iCal connus : Osmose U3LzTuaYGs · Le Clos de Saint Jo NpJGoWU1f6 · Into the Wine vCmXfzwTOH · Mid Century MQ24MuoReR.
