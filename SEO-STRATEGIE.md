# Stratégie SEO commerciale — CrmAssur

**Cible :** cabinets de courtage en assurance, agences et agents généraux, courtiers en ligne et plateaux d'appels (France).
**Objectif :** générer des demandes de démo depuis Google.

## 1. Mots-clés ciblés par la landing page

| Priorité | Mot-clé | Intention | Où il est placé |
|---|---|---|---|
| 1 | CRM assurance | Commerciale | title, H1, meta description, FAQ |
| 1 | CRM courtier assurance | Commerciale | title, FAQ, alt d'images |
| 1 | logiciel courtage assurance | Commerciale | H2 « Pour qui ? », footer |
| 2 | CRM cabinet de courtage | Commerciale | H1, alt d'images |
| 2 | logiciel gestion cabinet d'assurance | Commerciale | sous-titre du hero, footer |
| 2 | CRM agent général / agence d'assurance | Commerciale | section « Pour qui ? », FAQ |
| 1 | gestion prospect / gestion des prospects | Commerciale | meta description, sous-titre du hero, H3 « Gestion des prospects », FAQ |
| 1 | gestion leads / gestion des leads | Commerciale | meta description, H3 « Gestion des leads », FAQ, données structurées |
| 2 | logiciel gestion prospects / CRM leads assurance | Commerciale | meta keywords, données structurées |
| 3 | logiciel gestion contrats d'assurance | Commerciale | section contrats, alt |
| 3 | CRM mutuelle santé | Niche | section « Pour qui ? » |

## 2. Ce qui a été fait sur la page

- `<title>` (58 caractères) et meta description (152 caractères) orientés mots-clés et conversion.
- Canonical, hreflang, robots, Open Graph et Twitter Card avec une image 1200×630 dédiée (`img/og-crm-courtier-assurance.jpg`).
- Données structurées JSON-LD : `Organization`, `WebPage`, `SoftwareApplication`, `FAQPage`.
- H1 réécrit autour de « CRM assurance » + « cabinets de courtage et agences ».
- Nouvelle section **Pour qui ?** (4 profils ciblés) et nouvelle section **FAQ** (6 questions, identiques au JSON-LD).
- Images converties en WebP avec des noms de fichiers en mots-clés (≈ 4,3 Mo → 360 Ko), `alt` descriptifs, `width`/`height`, `loading="lazy"`.
- Page responsive (Google indexe la version mobile en priorité).
- `robots.txt` et `sitemap.xml` (avec images).

## 3. À faire avant la mise en ligne

1. **Remplacer le domaine** `https://www.crmassur.fr/` (index.html, robots.txt, sitemap.xml) par le vrai domaine.
2. ~~Renommer la page en `index.html`~~ (fait).
3. Brancher le formulaire sur un vrai backend (Formspree, Brevo, CRM…) : `mailto:` ne fonctionne pas sur la plupart des postes et n'est pas mesurable.
4. Déclarer le site dans Google Search Console et soumettre `sitemap.xml`.
5. Installer une mesure d'audience (GA4 ou Matomo) avec la conversion « demande de démo ».

## 4. Pages à créer ensuite (une page = un mot-clé)

- `/crm-courtier-sante-mutuelle` — CRM pour courtiers en mutuelle santé
- `/crm-courtier-auto-flotte` — CRM pour courtiers auto et flotte
- `/logiciel-agent-general-assurance` — logiciel pour agents généraux
- `/distribution-leads-assurance` — distribution automatique des leads assurance
- `/comparatif-crm-assurance` — comparatif des CRM pour le courtage (fort potentiel)
- Blog : « Comment choisir un CRM pour son cabinet de courtage », « DDA et CRM : tracer le devoir de conseil », « RGPD et prospection en assurance ».

## 5. Netlinking ciblé

Annuaires et médias du secteur : CSCA, Planète CSCA, L'Argus de l'assurance, Tribune de l'Assurance, News Assurances Pro, annuaires de logiciels SaaS (Capterra, GetApp, Appvizer).
