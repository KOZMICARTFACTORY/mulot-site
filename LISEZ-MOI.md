# Site mulot-app.fr : à faire une fois

1. GitHub : crée un nouveau dépôt (par exemple `mulot-site`), public. Envoie-y tout le contenu de ce dossier (index.html, cgv.html, images, CNAME, robots.txt, sitemap.xml...). Pas LISEZ-MOI.md si tu ne veux pas.
2. Dépôt > Settings > Pages : Source = « Deploy from a branch », branche `main`, dossier `/ (root)`. Dans « Custom domain » : `mulot-app.fr`. Coche « Enforce HTTPS » quand il devient disponible.
3. Chez ton gestionnaire de domaine (DNS de mulot-app.fr) :
   - 4 enregistrements A sur `@` : 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - 1 enregistrement CNAME `www` vers `<ton-compte-github>.github.io` (ou vers mulot-app.fr)
   - Ne touche pas au CNAME `app` : il continue d'envoyer app.mulot-app.fr vers l'appli.
   (Vérifie ces adresses sur la page d'aide GitHub « Managing a custom domain for your GitHub Pages site » avant de les saisir.)
4. Attends quelques minutes à quelques heures (DNS), puis ouvre https://mulot-app.fr
5. Dans le dépôt de l'appli (Plancheo_v2) : tu peux retirer presentation.html, cgv.html, mentions-legales.html, confidentialite.html, les captures et robots.txt / sitemap.xml qui ne sont plus utiles là. Garde index.html, sw.js, manifest, icônes et CNAME (app.mulot-app.fr).
6. Google Search Console : ajoute https://mulot-app.fr et déclare https://mulot-app.fr/sitemap.xml.
