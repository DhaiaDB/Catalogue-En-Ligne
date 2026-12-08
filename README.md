# Gamme Theraplos – Présentation des produits

Page web de présentation de la gamme Theraplos Laboratoires (19 produits), destinée aux médecins et aux pharmaciens. Pas de commande.

## Contenu
- `index.html` : la page complète (carrousel d’événements scientifiques, gamme de produits, bouton WhatsApp, images et styles inclus, aucun autre fichier nécessaire)
- `.nojekyll` : indique à GitHub Pages de publier le site tel quel

## Publier avec GitHub Pages
1. Créer un dépôt sur github.com (par exemple `theraplos-gamme`), puis **Add file > Upload files**.
2. Déposer `index.html`, `.nojekyll` et `README.md` à la racine, puis **Commit changes**.
3. Ouvrir **Settings > Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, la page est en ligne à l’adresse `https://<votre-compte>.github.io/theraplos-gamme/`.

## Modifier la page
Les produits sont dans le tableau `P` du script (nom, catégorie, prix, description), les fiches détaillées dans `DET`. Un prix à `null` est simplement masqué.

## Événements scientifiques
La liste est dans le tableau `EV` du script (date de début `s`, date de fin `e`, titre, organisateur, lien d’inscription). Les événements dont la date de fin est passée disparaissent automatiquement de la page.

## WhatsApp
Le numéro est écrit sous la forme `213770318349` dans le script (constante `WA`) et dans les liens `wa.me` du bouton flottant et du pied de page. Pour le changer, remplacer ce numéro partout (format international, sans 0 ni +).

## Photo de l’auteur
Dans `index.html`, la constante `PHOTO` (près de la fin du script) reçoit la photo en `data:image/jpeg;base64,...`. Tant qu’elle est vide, les initiales « MB » s’affichent.
