# Famille Milito — règles du dépôt

- Certitudes `data.json` : uniquement `prouve`, `probable`, `hypothese`, `famille`. Homonymes séparés, liens incertains en pointillés.
- Articles et fun facts : à chaque article, photo, fiche ou fait vérifié nom + contexte sur un membre Milito/Vampo/Pinto, ajouter au fur et à mesure une tuile dans `data.json` → `stories` (une tuile par fait : `id`, `title`, `certainty`, `text`, `sources[{label,url}]`), certitude visible, identité probable dite comme telle, aucun homonyme sans discriminant. Ne jamais écrire la suspicion mafieuse sur le site.
- Après chaque mise à jour : valider le JSON, vérifier le rendu, commit, push, contrôler le déploiement GitHub Pages et les données en direct, annoncer le nombre de personnes avec ses limites (capture téléphone, défauts visibles).
