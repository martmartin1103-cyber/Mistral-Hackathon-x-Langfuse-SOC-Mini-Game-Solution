# Astreinte de nuit

Mini-jeu mobile du projet **Six hours ahead** : un agent d'astreinte SOC qui prévoit l'escalade des attaques SSH 6 h à l'avance (Mistral Large 4, Timestral, ClickHouse, Langfuse).

Tu es d'astreinte de 23:00 à 06:00. Coupe les bots qui vont grossir, laisse passer le bruit, ne touche jamais un humain. Trois niveaux éclair, puis le botnet du Baron Brute-Force.

**Jouer :** https://martmartin1103-cyber.github.io/Mistral-Hackathon-x-Langfuse-SOC-Mini-Game-Solution/

**Play in English:** https://martmartin1103-cyber.github.io/Mistral-Hackathon-x-Langfuse-SOC-Mini-Game-Solution/?lang=en

**Dashboard live (présentation) :** https://martmartin1103-cyber.github.io/Mistral-Hackathon-x-Langfuse-SOC-Mini-Game-Solution/live.html : joueurs en train de jouer, classement en direct, derniers scores. Le bouton « Démarrer la session jury » ne compte que les parties lancées à partir de ce moment.

Le jeu existe en français et en anglais (bouton FR / EN en haut de l'intro, ou `?lang=en` dans l'adresse).

- Un seul fichier `index.html`, sans dépendance : canvas 2D, pixel art généré, sons synthétisés en WebAudio.
- Jouable au doigt sur téléphone et à la souris.
- Les 4 briques de la solution sont des bonus en jeu, et le bouton « Six hours ahead » active le pilote auto.
- Deux personnages : le Baron Brute-Force commente ta partie pour te faire perdre, Sixtine (l'agent Six hours ahead) te donne les bons réflexes.
- Fin de partie : classement en ligne par pseudo (Supabase), dashboard façon Langfuse / ClickHouse, succès débloqués en direct, post LinkedIn pré-rédigé.

Pour le lancer en local, ouvre `index.html` dans un navigateur.

## Crédits

Conception et game design : [Martin Alquier](https://www.linkedin.com/in/martin-alquier).
Équipe Six hours ahead : Aroua Biri, Julien Nicolas, Gabriel Concordel, Stephan Lagerwaard, Martin Alquier, Alexis Gaucher.

Projet du hackathon : https://github.com/nicolaj0/ahead-of-time-hack

## Licence

GPL v3, voir [LICENSE](LICENSE).
