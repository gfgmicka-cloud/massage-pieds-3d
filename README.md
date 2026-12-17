# Spa Massage Pieds 3D

Jeu solo de massage de pieds en 3D, dans un spa lumineux en marbre clair
(roses blanches, bougies, lumière dorée), inspiré de la référence de Mickael :
pieds féminins élégants, **vernis rouge vif** et **fine chaîne de cheville dorée**.

Léa, 28 ans (personnage fictif), vient se détendre : malaxe ses pieds directement
au doigt ou à la souris, suis ses demandes et remplis sa jauge de détente.

## Comment jouer

- **Malaxer** : 1 doigt / clic gauche appuyé et glissé sur les pieds.
  La peau s'enfonce sous le doigt, renfle autour et rebondit en « jelly » à la relâche.
  Gestes en cercles pour masser, pétrissage pour malaxer, longs gestes pour caresser.
- **Caméra** : 2 doigts / clic droit pour tourner autour des pieds, pincement / molette pour zoomer.
  Boutons **Dessus / Plante / Profil** pour les vues rapides.
- **Séance guidée** : demandes successives (voûte plantaire, orteils, talon, dessus du pied,
  coussinets, cheville), combos quand on masse la bonne zone au bon rythme,
  score, étoiles et séances de plus en plus exigeantes.
- **Mode libre** : sans chrono, juste le plaisir de malaxer.
- **Style** : couleur de vernis (rouge par défaut), teinte de peau,
  chaîne de cheville dorée on/off, sons doux on/off.

Les orteils se recroquevillent quand on les masse, le pied frémit si on chatouille
la voûte, des cœurs et étincelles accompagnent les combos.

## Technique

- `index.html` + `pieds.glb`, aucun build. Interface en français, mobile/tablette/desktop.
- Three.js 0.170 (modules ES, importmap jsDelivr épinglé), bloom doux, FXAA, ACES,
  environnement PMREM, ombres douces, qualité adaptative selon les performances.
- Modèle des pieds v3 : vrai modèle 3D sculpté « Pair of Human Feet »
  (mint.gg, licence **CC0 1.0**, `pieds.glb`, 18 870 triangles, textures PBR),
  séparé en deux pieds puis resculpté par transformation des sommets au chargement :
  affinement global, avant-pied resserré, chevilles et mollets effilés en fondu,
  orteils allongés et affinés, voûte plantaire creusée côté interne, jambes
  inclinées en diagonale comme la référence. Texture peau retravaillée en canvas
  (désaturation douce, ombres relevées) pour une peau lumineuse légèrement dorée,
  brillance d'huile de massage en clearcoat. Ongles en amande de taille normale
  posés sur chaque orteil après clustering des extrémités, vernis glossy
  (rouge vif par défaut), fine chaîne de cheville dorée ajustée sur la cheville
  mesurée. Les pieds présentent leurs plantes quand on masse la voûte ou les coussinets.
- Déformation élastique du malaxage calculée sur le maillage (enfoncement + renflement
  + rebond), zones sensibles, reconnaissance de gestes (circulaire / pétrir / caresse).
- Sons synthétisés WebAudio (ambiance spa, frottements, tintements de combo, soupirs).
- Aucun backend : score et record en `localStorage`.
- Marqueur de version : `DESIGN_VERSION = "spa-pieds-v3"`.
