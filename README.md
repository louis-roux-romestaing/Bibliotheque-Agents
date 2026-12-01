# Agents CGP · Apana

Interface d'installation des agents IA pour cabinets de gestion de patrimoine, branchés sur Apana Officer, Advisor (avec Finance) et Copilot.

- `index.html` : l'interface (page unique, autonome).
- `telechargements/` : les fichiers à télécharger.
  - `Agents-CGP-Apana.zip` : le pack complet.
  - `agents-cgp-plugin.zip` : le plugin Claude (tous les agents).
  - `autres-outils/agent-*.zip` : un agent par fichier, pour ChatGPT, Le Chat, Microsoft Copilot et Gemini.
  - `skills-claude/*.zip` : une compétence par fichier, pour Claude.

## Mise en ligne (GitHub Pages)

1. Créer le dépôt `agents-cgp` dans l'organisation `apana-ai`.
2. Pousser ce dossier :
   ```
   git init
   git add .
   git commit -m "Agents CGP : première mise en ligne"
   git branch -M main
   git remote add origin git@github.com:apana-ai/agents-cgp.git
   git push -u origin main
   ```
3. Dans le dépôt : Settings > Pages > Source : `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Le site est en ligne en une à deux minutes sur `https://apana-ai.github.io/agents-cgp/`.

Adresse personnalisée (facultatif) : ajouter un fichier `CNAME` contenant `agents.apana.ai`, puis un enregistrement DNS `CNAME agents → apana-ai.github.io`.

## Logiciels Apana affichés dans la page

La page se contente d'afficher Officer, Advisor, Copilot et Academy tels quels, dans un cadre, sans rien modifier sur ces sites.
Si un de ces sites refuse d'être affiché dans une autre page (réglage de sécurité de son côté), le cadre reste vide et la page propose de l'ouvrir dans un onglet.
Pour tester : ouvrir le site, cliquer sur Officer, Advisor, Copilot puis Academy. Ajouter `?demo` à l'adresse affiche des maquettes à la place.

## Mettre à jour

Remplacer `index.html` (et les zips si besoin), puis `git commit` et `git push`. Le site se met à jour en une minute.
