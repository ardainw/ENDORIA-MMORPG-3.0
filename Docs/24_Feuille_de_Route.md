# Chapitre 24 — Feuille de route de développement

## Qui fait quoi

| Responsable | Travail | Livrable |
| --- | --- | --- |
| **Claude** | Code en Luau, intègre les assets et les interfaces dans Roblox Studio, prépare les tests et corrige les bugs. | Scripts, modules et scènes testables, avec les scénarios à vérifier. |
| **Codex** | Crée les textures 2D, icônes, concepts de personnages et d’environnements, maquettes d’interface et références pour les animations et effets. Tient aussi à jour les tâches et la documentation sur GitHub. | Images et fiches visuelles prêtes à transmettre, avec noms, dimensions et usage. |
| **Créateur 3D** · à désigner | Modélise, texture et prépare les éléments 3D lorsque le projet en a besoin. Prépare aussi les rigs et animations qui seront importés dans Studio. | Modèles, matériaux et animations importables, à partir des références approuvées. |
| **Porteur du projet** | Valide les règles et le style, teste le résultat en jeu et décide quand passer au jalon suivant. | Retours de test et décisions consignées dans GitHub. |

### Premier lot de production

| Étape | Claude · code et intégration | Codex · textures et visuels |
| --- | --- | --- |
| Fondations | Déplacement, caméra, inventaire, équipement et sauvegarde | Maquette de l’inventaire, grille, cadres d’objets et icônes de base |
| Combat et classe pilote | Attaque, compétences, ennemi, dégâts et XP | Concept de la classe et de l’ennemi, texture de l’arme, icônes de compétences et références d’effets |
| Récolte et artisanat | Nœuds de récolte, inventaire de ressources, recettes et fabrication | Textures de minerais et de bois, icônes des composants et de la clé, maquette de l’atelier |
| Premier donjon | Entrée, caméra, salles, boss, parchemins, butin et tests en groupe | Références du décor et du boss, textures de murs et de sols, icônes de parchemins et signaux visuels des attaques |
| Économie et social | Banque, marché, guildes, maisons et collections | Maquettes du marché et du Codex, icônes de monnaie, d’objets et de succès, références de mobilier |
| Fin de jeu | Boss mondiaux, dieux, Forge divine et Prestige | Concepts des boss et des dieux, textures divines, icônes de fragments et références d’effets de combat |

Pour chaque tâche, Codex note le responsable, le résultat attendu et les fichiers approuvés dans GitHub. Claude intègre les éléments visuels approuvés et fournit une version testable. Le porteur du projet valide le rendu en jeu.

## Premier objectif jouable

Construire un parcours complet à Astralis et dans une zone de départ. Le joueur choisit une classe, combat un monstre, récupère des ressources, fabrique un équipement, puis termine un donjon. Il retrouve ensuite sa progression après s’être reconnecté. Ce parcours sert de référence aux tests avant d’étendre le contenu.

### Premier test à Astralis

1. Jouer l’**Épéiste** avec l’épée en fer de test et parler au garde d’Astralis.
2. Vérifier les quatre chemins vers la grotte, la forêt, les champs et l’étang. Récolter une herbe médicinale aux champs, puis valider la [recette de départ](08_Artisanat.md) avec les ingrédients nécessaires.
3. Affronter un **gobelin éclaireur** près d’Astralis. Vérifier que son attaque laisse le temps de réagir et que les récompenses ne sont données qu’une fois.
4. Quitter et reprendre la partie pour vérifier l’inventaire et la progression. Tester le donjon gobelin au jalon suivant du parcours.

| Jalon | Livrable jouable | Critère de sortie |
| --- | --- | --- |
| 1 · Fondations | Déplacement, caméra du monde ouvert, inventaire, équipement, statistiques et sauvegarde | Un joueur se reconnecte avec le même personnage, le même équipement et le même inventaire. Une sauvegarde en échec ne remplace pas une sauvegarde valide. |
| 2 · Combat et classes | Une classe pilote, un ennemi et des récompenses, puis extension aux six classes et au Sanctuaire des héros | Un joueur peut essayer sa classe, vaincre un ennemi, gagner de l’XP et investir ses points. Les dégâts et récompenses sont validés par le serveur. |
| 3 · Métiers et artisanat | Récolte, recettes simples et fabrication d’une clé par le Bricoleur | Le joueur récolte les composants, fabrique un objet et l’équipe. Un ingrédient manquant bloque la recette. |
| 4 · Premier donjon | Un donjon de trois salles et un boss final, avec clé, vue du dessus et choix de parchemins | Le donjon peut être terminé en solo et à quatre. L’expiration du temps et la sortie retirent les bonus temporaires. Les récompenses ne peuvent pas être perçues deux fois. |
| 5 · Économie | Banque, échanges et hôtel des ventes d’Astralis | Une vente, une annonce expirée et une récupération après reconnexion passent les tests. Un objet lié au compte ne peut pas être mis en vente. |
| 6 · Social et collections | Guildes, maisons, Codex, succès, familiers et montures | Les droits de la banque de guilde sont vérifiés. Le Codex et les succès enregistrent leur progression après reconnexion. Les bonus des familiers et les règles de déplacement des montures restent distincts des achats cosmétiques. |
| 7 · Fin de jeu | Premier boss mondial, cycle des quatre dieux, Forge divine et Prestige | Le boss mondial termine correctement son événement en cas de victoire ou d’échec. Le joueur peut fabriquer un objet divin, le conserver après un Prestige et retrouver sa puissance selon la règle d’éveil validée. |
| 8 · Préparation du lancement | Parcours d’accueil, équilibrage, validation des sauvegardes et boutique cosmétique | Le parcours fonctionne en solo et en groupe sur les appareils ciblés. Les achats ne donnent aucun avantage de combat ni de progression. |
| 9 · Extensions | Dieu de la Mort et contenus associés | La rencontre et ses ressources mortelles suivent leur propre progression. Le parcours de fin de jeu existant reste accessible. |

## Ordre des dépendances

- **Sauvegarde et inventaire** avant les récompenses persistantes, l’artisanat et le commerce.
- **Combat et Bricoleur** avant le premier donjon. Commencer par une recette de clé et une seule difficulté jouable.
- **Commerce** après les tests d’inventaire et de reconnexion, avec validation côté serveur du prix, de la propriété et de la livraison.
- **Dieux et Forge divine** avant le Prestige complet. Les [boss mondiaux](10_Boss_Mondiaux.md) suivent leur propre progression et leur propre table de récompenses.

## Répartition du travail

- [Claude](22_Instructions_Claude.md) développe et teste chaque module dans Roblox Studio. Pour chaque jalon, il documente les scénarios vérifiés et les problèmes ouverts.
- Codex prépare les maquettes, icônes, textures et effets du prochain jalon. Commencer par les éléments nécessaires au parcours jouable.
- La documentation GitHub conserve les règles et les décisions. Toute valeur encore ouverte reste indiquée dans le chapitre concerné jusqu’à validation.

## Décisions à valider avant de fixer des dates

- Valider en jeu l’Épéiste comme classe pilote, Astralis comme zone de départ et le donjon gobelin comme premier donjon.
- Fixer les formules et plafonds nécessaires au combat dans le [chapitre Statistiques](04_Statistiques.md).
- Trancher le niveau de rééquipement divin après Prestige entre les chapitres [Progression](02_Progression.md) et [Équipements](06_Equipements.md).
- Définir les appareils ciblés, le périmètre du lancement et le contenu de la boutique dans le respect des [règles absolues](00_Regles_Absolues.md).
