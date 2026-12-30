# Tri de messages

- `index.html` : la page. Elle appelle OpenAI directement avec la clé que tu saisis. Elle n'a besoin d'aucun serveur.
- `worker/` : facultatif, non utilisé par la page actuelle.

## Utilisation

Ouvre la page, colle ta clé OpenAI, écris un message et clique sur « Exécuter ». La clé n'est ni enregistrée ni envoyée ailleurs qu'à OpenAI. Ne l'écris jamais dans un fichier du dépôt.

Pour ton propre site, dépose le même `index.html`.

## Variante avec serveur (facultative)

Pour que des visiteurs testent sans clé, il faut un serveur qui garde la tienne. La page actuelle devrait alors être adaptée pour l'appeler.

1. **GitHub** : crée un dépôt et envoie tout le contenu de ce dossier (« Add file » > « Upload files »).
2. **Adresses autorisées** : dans `worker/wrangler.jsonc`, `ALLOWED_ORIGINS` contient `https://wsers657.github.io`. Ajoute l'adresse de ton site après une virgule si tu y déposes aussi `index.html`.
3. **Cloudflare** : « Workers & Pages » > « Create application » > importe le dépôt. Nom du projet : `tri-messages`. Répertoire racine : `worker`. Déploie.
4. **Clé OpenAI** : dans les réglages du Worker, « Variables and Secrets », ajoute un **secret** nommé `OPENAI_API_KEY`.
5. **Relier la page** : dans `index.html`, remplace la valeur de `API` par l'adresse du Worker (`https://tri-messages.….workers.dev`).
6. **GitHub Pages** : dépôt > « Settings » > « Pages » > branche `main`, dossier `/ (root)`.

Pour ton propre site, dépose le même `index.html`, ou intègre la page :

```html
<iframe src="https://wsers657.github.io/tri-messages/" style="width:100%;height:900px;border:0" title="Tri de messages"></iframe>
```

## Coûts et sécurité

- Ne mets jamais la clé OpenAI dans `index.html` ni dans le dépôt.
- La page est publique : tout visiteur consomme ton crédit OpenAI. Le Worker limite à environ 5 exécutions par minute et par visiteur, 30 au total. Ces limites sont approximatives : fixe aussi un plafond de dépense chez OpenAI.
- Le modèle se change avec `OPENAI_MODEL` dans `wrangler.jsonc`.
