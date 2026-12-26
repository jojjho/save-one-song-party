# Save One Song Party

Compagnon multijoueur léger pour jouer à plusieurs sur [saveonegame.com/music](https://saveonegame.com/music) avec vote sur téléphone (sans re-scanner le QR code à chaque année).

## Règles
- **Débat libre** : pas de chrono imposé ; l'hôte contrôle la révélation.
- **Jeton Coup de cœur (x2)** : 1 jeton par joueur et par partie, utilisable pendant le vote normal ou un barrage.
- **Égalité** : barrage ouvert à tous sur les choix ex-aequo.
- **Re-égalité** : tranchage manuel par l'hôte.

## Écrans
- **Hôte** : `host.html` (à afficher en partage d'écran / TV à côté de `saveonegame.com/music`).
- **Joueur** : `vote.html?room=CODE` (1 seul scan au début de la soirée).

## Prérequis
- Projet **Firebase** (Realtime Database activée).
- Hébergement statique (**GitHub Pages** ou **Firebase Hosting**).
