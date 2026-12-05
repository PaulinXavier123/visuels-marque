# Avancement du calendrier (mis à jour le 5 décembre 2026, 0 h 45 GMT)

Rythme : 2 publications par jour et par réseau, à 8 h et 14 h GMT, 7 jours sur 7, sans décalage. Ordre des créneaux : J2 à J9, J11 à J16, J10 (Black Friday, le 27/11 à 8 h), puis J17 à J30.

| Jours | État |
|---|---|
| J1 | Publié le 19/11 (LinkedIn publié deux fois : 10 h 13 et 21 h 55 ; Facebook et Instagram à 22 h 05) |
| J2 à J9 | Publiés (J2, J3 version sobre ; J4 à J9 visuels v2) |
| J11 | Publié le 24/11 à 8 h (texte Facebook adapté : « Question du jour ») |
| J12 | Publié le 24/11 à 14 h (le Reel Instagram est remplacé par un carrousel de 5 slides) |
| J13 | Publié le 25/11 à 8 h |
| J14 | Publié le 25/11 à 14 h |
| J15 | Publié le 26/11 à 8 h (LinkedIn en texte seul) |
| J16 | Publié le 26/11 à 14 h |
| J10 | Black Friday : le 27/11 à 8 h. Visuels v2 prêts dans j10v2 |
| J17 | Publié le 27/11 à 14 h |
| J18 | Publié le 28/11 à 8 h |
| J19 | Publié le 28/11 à 14 h (texte Facebook adapté : « Depuis une dizaine de jours… Une question pour faire le point ») |
| J20 | Publié le 29/11 à 8 h |
| J21 | Publié le 29/11 à 14 h |
| J22 | Programmé le 30/11 à 8 h |
| J23 | Programmé le 30/11 à 14 h |
| J24 | Programmé le 01/12 à 8 h (le texte Facebook promet de répondre à des questions : prévoir une publication de réponse) |
| J25 à J30 | Textes dans posts.json : J25 le 01/12 à 14 h, J26 le 02/12 à 8 h, J27 le 02/12 à 14 h, J28 le 03/12 à 8 h, J29 le 03/12 à 14 h, J30 le 04/12 à 8 h. Fin du calendrier le 04/12 : écrire la suite | ; visuels à produire avec outils/ (design.py : scene, icon_list, icon_list_compact, cover_icon ; render.py : typo, avant_apres). Éviter les glyphes ≠ → ✓ dans les visuels |

## Textes à adapter selon le jour réel de publication
- J19 Facebook : « Une question dominicale » (à reformuler si le jour n'est pas un dimanche).
- J10 (Black Friday) : le texte dit « aujourd'hui » ; à publier uniquement le 27/11.

## Reprise
- Textes finaux : `calendrier/posts.json` (clé `texte_final`, hashtags inclus). Les textes de J11 Facebook et J12 Instagram publiés sont ceux de la version adaptée ci-dessus.
- Identifiants Buffer : organisation 670c0b83daa6d3430dc5eced · LinkedIn 6afdad98ece6dfde5f0b437c · Facebook 6afda1dbece6dfde5f0aad45 · Instagram 6afdae87ece6dfde5f0b4b73.
- Buffer : 10 publications programmées au plus ; créer avec `customScheduled` et `dueAt` en UTC (= GMT). Images par adresse raw.githubusercontent.com du dépôt, avec texte alternatif. Ne jamais publier à d'autres heures que 8 h et 14 h.
- Visuels : voir `outils/SKILL.md`. Vérifier d'abord l'état de la file avec list_posts avant de publier, pour éviter les doublons.


## Phase 2 (à partir du 5 décembre 2026) : stratégie « parcours client »
Voir `calendrier/STRATEGIE_CLIENTS.md` : parcours (attirer, faire réfléchir, convaincre, inviter), façon de penser et expériences réelles, AUCUNE histoire fictive, AUCUN chiffre non vérifiable, poser la question si une expérience manque.

Fin de l'ancien calendrier : J28 et J29 publiés le 04/12 ; J30 (LinkedIn, Facebook) et J29 (Instagram) le 05/12 à 8 h ; J30 Instagram le 05/12 à 14 h.

| Série 1 (visuels dans p1 à p5) | Créneau (GMT) | Place dans le parcours |
|---|---|---|
| LinkedIn : « la visibilité n'est probablement pas votre problème » (trajet du client) | 05/12 à 14 h | Attirer |
| Facebook : « où vos clients s'arrêtent-ils ? » (trois situations) | 05/12 à 14 h | Faire réfléchir |
| LinkedIn : « publier davantage ne corrige pas un message flou » | 06/12 à 8 h | Faire réfléchir et convaincre |
| Facebook : « sans réponse claire, le prix devient le seul repère » | 06/12 à 8 h | Convaincre |
| Instagram : carrousel « un contenu isolé ne vend pas » (le parcours lui-même) | 06/12 à 8 h | Inviter |

Prochains créneaux à remplir : 06/12 à 14 h, puis chaque jour à 8 h et 14 h. Les contenus qui parlent d'expériences vécues attendent les réponses de la personne (erreur longtemps commise, cas client réel anonymisé, façon réelle de démarrer un accompagnement).
