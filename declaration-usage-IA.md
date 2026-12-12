# Déclaration d'usage de l'IA — groupe 07

Obligatoire (−1 point si elle manque). Une page maximum au rendu.
Chacun complète au fur et à mesure.

## Outils utilisés

| Outil                 | Qui      | Pour quoi faire                                                                                                                                                                                                                                                                                                                                                      | Livrable |
| --------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| Claude Code (VS Code) | Baptiste | Méthode de chargement et `02_chargement.sql` : l'IA a proposé des tables externes + `INSERT ... SELECT` à la place de notre idée de départ (un `INSERT ... VALUES` par ligne puis `ALTER TABLE` pour les contraintes), trop lente pour 355 000 lignes et qui échouait sur les données fautives. | L2       |
| Claude Code (VS Code) | Baptiste | Anomalie de concurrence : la reproduire avec deux sessions (deux étudiants obtiennent la dernière place), comprendre pourquoi `SERIALIZABLE` ne la corrige pas, puis la corriger par un verrou `SELECT … FOR UPDATE` dans le package | L4 |
| Gemini                | Philip   | syntaxe oracle                                                                                                                                                                                                                                                                                                                                                       | L2       |
| ChatGPT               | Younes   | Écriture des scripts pandas du L3 (`l3_normalisation.py`, `l3_decomposition.py`, `l3_denormalisation.py`) et des fichiers .md de l'exploration (`dependances_fonctionnelles.md`, `justification_3NF.md`, `justification_denormalisation.md`, `rapport_normalisation.md`), octobre 2026                                                                               | L3       |
| Claude Code (VS Code) | Younes   | Comprendre la structure du projet ; 12/12 : retrouver mes commits dans l'historique Git et rédiger mes entrées du journal de bord                                                                                                                                                                                                                                 

## Ce qu'on a gardé, ce qu'on a corrigé

- Gardé : Chaque contrainte a été vérifiée par un test qui doit échouer.
- Corrigé : trois tests du script de preuve et la commande d'installation sous PowerShell (BOM).

## Au moins un cas où l'IA s'est trompée

| Ce que l'IA a proposé | Pourquoi c'était faux | Comment on l'a détecté |
| --------------------- | --------------------- | ---------------------- |
| L3 : retenir `libellé → id_session` comme dépendance fonctionnelle et traiter le libellé comme une deuxième clé, parce que la requête de contrôle donnait 0 violation | Le libellé (« Session FLE 1 ») est fabriqué à partir de l'identifiant : c'est une coïncidence du jeu de données, aucune règle ni contrainte `UNIQUE` ne l'impose | À la relecture du L3, en demandant quelle règle de l'école justifie chaque dépendance. Déplacée dans les dépendances écartées (N5) |
| L6 : vérifier l'intégrité entre sites avec `NOT EXISTS` sur les vues globales | Oracle interroge le site distant une fois par inscription, à travers le lien : 4 min 27 s | En chronométrant le script (`SET TIMING ON`). Réécrit en jointure par hachage (`USE_HASH`) : 0,3 s |
| L7 : recommander Neo4j pour la recommandation en reprenant l'argument du cours (« en SQL, chaque saut coûte de plus en plus cher ») | Sur nos données (sessions de 7 étudiants, index du L5), Oracle répond plus vite : 0,02 s contre 0,1 à 0,25 s, mêmes résultats | En écrivant la même requête en SQL pour vérifier le résultat, et en comparant les plans. Neo4j gardé par choix du groupe, mesure écrite telle quelle |
