# PaieDyali — référence technique
Mis à jour le 11 décembre 2026.

## Architecture
```mermaid
flowchart TD
 OVH["OVH : domaine et messagerie"] --> CF["Cloudflare : DNS"]
 CF --> WEB["paiedyali.fr : vitrine Cloudflare Workers"]
 CF --> APP["app.paiedyali.fr : application Render"]
 GH1["GitHub paiedyali/paiedyali-landing"] --> DIST["dist/ (assets Wrangler)"] --> WEB
 GH2["GitHub paiedyali/paiedyali"] --> APP
 APP --> DB["PostgreSQL : comptes et abonnements"]
 APP <--> STRIPE["Stripe : paiement et facturation"]
 APP --> OVH
```

## Vitrine — règle impérative
Dépôt https://github.com/paiedyali/paiedyali-landing, branche main.
Le fichier wrangler.jsonc configure assets.directory = "./dist".
Modifier les pages à la racine ET synchroniser leurs copies dans dist/ (index.html, entreprises.html et toute autre page concernée). Ne pas modifier le DNS pour un changement de contenu.
Incident du 11/12/2026 : les fichiers racine avaient été modifiés mais dist/ contenait encore l'ancien contenu. Les builds Cloudflare réussissaient sans publier le nouveau texte. Correction : commits fee63828bc12688e8a45dd41e0099f5989efcae1 et 79a416ce94f836cb61ba08ff33e68217ecf2e448 synchronisant les deux pages. Publication effective à vérifier sur le site.
Contrôle : Cloudflare > Workers & Pages > projet > Deployments > Ready ; vérifier la version dans View rollout history (100 %), puis le contenu réel via Ctrl+F5. Un build réussi ne suffit pas.

## Application
Dépôt https://github.com/paiedyali/paiedyali, branche main. Tester les modifications puis fusionner et vérifier le déploiement Render (Live), puis app.paiedyali.fr. Ne pas toucher au laboratoire Quadra ni aux calculs validés sans besoin précis.
PostgreSQL : conserver la base existante. Échéance du plan gratuit : 2 janvier 2027, à traiter avant expiration.
Stripe : compte production PAIE DYALI. Un abonnement par SIREN, cinq tranches, TVA 20 %, euros, carte bancaire. Adaptive Pricing désactivé. Ne jamais effectuer de paiement réel pour un test sans accord.

## Liens
- https://paiedyali.fr/
- https://paiedyali.fr/entreprises.html
- https://app.paiedyali.fr/?espace=entreprise
- https://dash.cloudflare.com/
- https://dashboard.render.com/
- https://dashboard.stripe.com/
- https://www.ovh.com/manager/

## Continuité du projet
Au 11 décembre 2026 : inscription, confirmation e-mail, accès Checkout, promotion, descriptifs Stripe par SIREN et fichier commercial validés. Fichier commercial unique : rapport en premier, bulletins anonymisés ensuite. Mail commercial et calendrier déjà validés : 15 décembre, 5 janvier, 26 janvier. Ne pas refaire ces tâches. Paiement réel reporté au premier client ; gratuité cabinet selon réponse des cabinets ; Silae après lancement Quadra. Décision de conserver Render provisoirement prise par le porteur du projet ; ne pas rouvrir systématiquement ce débat. Cette décision ne constitue pas une attestation de conformité réglementaire. Priorités restantes : vérifier publication de la vitrine, premier envoi commercial et pérennisation PostgreSQL.
