# ReelToBuild — Stratégie trafic : de 10 à 1 000 visites/jour en 7 jours

*Analyse du 11 décembre 2026 — site https://reeltobuild.com (projet Vercel `reeltobuild`)*

---

## 0. La vérité d'abord

- **Le SEO ne fera pas x100 en 7 jours.** Une page neuve met en général 2 à 8 semaines à se classer. On répare le SEO cette semaine pour le mois prochain, pas pour les 7 jours.
- **1 000 visites/jour en J+7 viendront de 3 sources rapides** : (1) contenu vidéo court qui montre l'outil, (2) communautés bricolage/déco et lancements, (3) publicité payante, **le seul levier garanti**.
- **Aujourd'hui tu ne peux pas mesurer.** J'ai vérifié : *Vercel Web Analytics n'est pas activé* sur le projet `reeltobuild`, et aucun script d'analytics n'est présent dans le HTML. Le « 10 visites/jour » n'est donc pas mesuré de façon fiable. **Action n°1 = mesurer.**

### Objectif chiffré à J+7 (1 000 visites/jour)

| Canal | Visites/jour visées à J+7 | Fiabilité |
|---|---|---|
| Pub payante (Meta Reels + Pinterest Ads, ciblage FR) | 400 | Élevée (on achète le clic) |
| Vidéos courtes organiques (TikTok, Reels, Shorts) | 200 | Variable (une vidéo peut faire 0 ou 5 000) |
| Communautés (Reddit, groupes Facebook, forums) | 150 | Moyenne |
| Créateurs DIY / partenariats | 100 | Moyenne |
| Pinterest organique | 60 | Monte lentement, dure longtemps |
| Lancements (Product Hunt, Indie Hackers, LinkedIn/X) | 50 + pics | Ponctuel |
| SEO (Google/Bing) | 40 | Faible à 7 jours, fort à 60 jours |
| **Total** | **≈ 1 000** | |

---

## 1. Ce que j'ai trouvé sur le site

### Points forts (à exploiter)
- **Une promesse très visuelle et virale** : « colle le lien d'un TikTok, d'un Reel, d'un YouTube ou d'un Pin → liste du matériel et quantités pour TES dimensions, avec les magasins ». Ça se montre en 10 secondes de vidéo.
- **Gratuit, sans compte.** Pas de friction : parfait pour la pub et le bouche-à-oreille.
- **Boucle de partage déjà codée** : « Envoyer la liste », « Partager ce projet (Story / Reel / Pin) », « Créer ma carte Pinterest ». C'est le moteur de croissance du site, encore sous-utilisé.
- **6 guides de calcul en français** (peinture, carrelage, placo, parquet, papier peint, terrasse), avec réponse courte en haut : très bon format pour Google et pour les IA.
- Bases techniques correctes : HTTPS, redirection www → racine, `canonical`, balises Open Graph avec image 1200×630, `robots.txt` et `sitemap.xml`, données structurées JSON-LD (WebSite, Organization, WebApplication), pages rapides (≈0,3–0,9 s).

### Problèmes qui freinent le trafic (par ordre de gravité)

1. **Pas d'analytics** (confirmé via l'API Vercel : `web_analytics_not_enabled`). Impossible de savoir quel canal marche.
2. **Langue choisie selon l'IP, sur la même URL, sans `hreflang`.**
   - Le JSON-LD annonce 5 langues (fr, es, pt, en, de) mais il n'existe qu'**une URL par page** (`/fr` et `/en` → 404).
   - Depuis les États-Unis (là où Google explore), même avec `Accept-Language: fr` et un user-agent Googlebot, le site sert l'interface **anglaise** avec `<html lang="en">`.
   - Résultat : Google voit des pages **mélangées** (contenu français + menus anglais), par exemple le titre « Comment peindre un mur ? (Castorama): supply list and quantities ». Il ne sait ni quelle langue classer ni pour quel pays. **C'est le plus gros frein SEO.**
3. **Très peu de pages indexables** : 34 URL dans le sitemap, dont seulement 12 projets et 4 idées Pinterest. Chaque analyse de vidéo pourrait devenir une page, mais aujourd'hui presque rien n'est publié.
4. **La page d'accueil est en anglais** pour Google (« Got a DIY tutorial? We'll make your list. »), alors que le public visé, les guides et la page À propos sont en français.
5. **La page `/pro` est trop mince** (≈190 mots) : il manque des preuves, des exemples et des chiffres pour les marques et créateurs.

---

## 2. Correctifs techniques — Jour 1 (≈ une demi-journée de dev)

> Le code de ReelToBuild n'est pas dans ce dépôt (`profound-pme-saas` contient VisiIA). Ces changements se font dans le dépôt du projet Vercel `reeltobuild`.

1. **Mesurer**
   - Activer Vercel Web Analytics (Projet → Analytics → Enable) et ajouter `<Analytics />` de `@vercel/analytics`.
   - Ajouter des événements : `analyse_lancee`, `liste_affichee`, `clic_magasin`, `partage`.
   - **Mettre des UTM sur chaque lien posté** : `?utm_source=tiktok&utm_medium=organic&utm_campaign=j1`.
   - Créer Google Search Console et Bing Webmaster Tools, soumettre le sitemap, puis activer IndexNow (indexation Bing quasi immédiate).
2. **Langue (le plus important pour Google)**
   - Mettre le français par défaut sur le domaine racine.
   - Créer des URL par langue (`/en/...`, `/es/...`) et ajouter `<link rel="alternate" hreflang="…">` avec `x-default`.
   - Mettre `<html lang>` en accord avec la langue de la page.
   - Ne plus changer la langue selon l'IP sur une même URL : proposer la bonne langue avec une bannière à la place.
3. **Pages de projets en masse (SEO programmatique)**
   - Chaque analyse publique ou d'exemple devient une page `/projet/...` indexable, ajoutée automatiquement au sitemap.
   - Viser **100 à 300 pages de qualité** cette semaine, sur les tutoriels FR les plus vus (Castorama, Leroy Merlin, créateurs DIY), avec une liste unique, des quantités et un résumé.
   - Ajouter le schéma `HowTo` et `ItemList` sur ces pages.
4. **Partage viral**
   - Les cartes Pinterest, Stories et listes partagées affichent « Liste faite avec ReelToBuild.com », avec un lien et des UTM.
   - Ajouter un bouton « Envoyer la liste par WhatsApp » (beaucoup utilisé pour partager une liste de courses avec son conjoint ou un artisan).

---

## 3. Plan jour par jour

### J1 — Fondations
- Faire les correctifs de la section 2.1 (analytics et UTM) **avant toute promotion**. Lancer le chantier langue (2.2).
- Créer ou optimiser les comptes **TikTok, Instagram, YouTube Shorts et Pinterest** @reeltobuild, avec le lien en bio (UTM).
- Préparer **10 vidéos** au format « démo » (voir section 4).
- Lancer la pub (section 5) avec un petit budget de test.

### J2 — Vidéo courte et premiers tests de pub
- Publier **3 vidéos/jour** sur TikTok, Reels et Shorts (les mêmes vidéos sur les 3 plateformes).
- Créer **20 épingles Pinterest** à partir des 12 projets et des 6 guides (format 1000×1500, titre « Liste de matériel : … »).
- Pub : garder les 2 visuels les plus performants, couper les autres.

### J3 — Communautés
- Poster une **démo utile, pas une publicité**, dans :
  - Reddit : r/bricolage, r/renovation, r/france (fil du jour), r/DIY, r/HomeImprovement (EN), r/SideProject ;
  - groupes Facebook « Bricolage / Rénovation maison / Déco petit budget » (beaucoup comptent plus de 100 000 membres) ;
  - forums bricolage FR.
- Méthode « **je te fais ta liste** » : répondre aux posts « quoi acheter pour… ? » avec la liste générée et son lien. C'est le meilleur taux de conversion.
- Respecter le règlement de chaque groupe : demander à l'admin avant de poster un lien.

### J4 — Créateurs
- Contacter **30 micro-créateurs DIY/déco FR** (5 000 à 100 000 abonnés) par message privé et e-mail.
- Leur proposer, gratuitement, **leur page « liste de matériel » prête**, avec leurs propres liens affiliés (l'offre existe déjà sur `/pro`).
- Leur argument : « tes abonnés te demandent tous la liste en commentaire, mets ce lien dans ta bio ou en commentaire épinglé ».
- Résultat attendu : 3 à 5 créateurs qui acceptent, soit +50 à 300 visites par post.

### J5 — Lancement
- Publier sur Product Hunt (à 00:01 heure du Pacifique), Indie Hackers, Hacker News (« Show HN »), BetaList, et dans les annuaires d'outils IA (There's An AI For That, Futurepedia…).
- Faire un post LinkedIn et X « build in public » avec les chiffres réels de la semaine (les gens adorent).

### J6 — Accélérer ce qui marche
- Lire les analytics par `utm_source`. **Doubler le budget et la fréquence du canal le plus rentable, couper le pire.**
- Refaire en 3 variantes la vidéo qui a le mieux marché (même idée, autre projet).

### J7 — Viralité et rétention
- Lancer un défi : « Envoie-nous ton Reel déco, on te fait la liste en commentaire ». Ça génère des commentaires, donc de la portée, donc des visites.
- Faire le bilan et le plan pour les semaines 2 à 4 (SEO programmatique et nouveaux guides).

---

## 4. Le contenu vidéo qui ramène du trafic

**Format gagnant (15–25 s), à décliner à l'infini :**
1. Montrer un Reel ou TikTok déco viral (avec crédit au créateur) : « Tu veux refaire ça ? »
2. Copier le lien, puis le coller dans ReelToBuild (enregistrement d'écran).
3. La liste apparaît : « 44 articles, 312 €, chez Leroy Merlin/Castorama ».
4. Texte final : « Lien en bio, c'est gratuit ».

**10 idées de vidéos :**
1. « Combien coûte VRAIMENT ce WC tropical vu sur Pinterest ? » (projet existant, 44 articles)
2. « J'ai collé un TikTok déco et l'IA m'a fait ma liste de courses »
3. « Ne pars plus chez Leroy Merlin sans ça »
4. « Peindre une chambre : combien de litres ? Réponse en 5 s »
5. « Le budget réel d'une terrasse en bois de 15 m² »
6. « Faire soi-même ou appeler un artisan ? » (l'outil compare les deux)
7. « Carrelage : la formule que les vendeurs ne te donnent pas »
8. « POV : ton copain te montre un Reel et dit "on fait ça ce week-end" »
9. « Cette étagère TikTok coûte combien à reproduire ? »
10. « Raccourci iPhone : partage un Reel → liste en 1 tap » (page `/raccourci` existante)

**Hashtags FR :** #bricolage #diy #renovation #deco #decointerieur #homemade #leroymerlin #castorama #astucebricolage

---

## 5. Publicité — le levier garanti

| Plateforme | Pourquoi | CPC estimé FR (à vérifier dès J2) | Budget pour ≈ 400 visites/jour |
|---|---|---|---|
| Meta (Reels Instagram et Facebook) | Le public DIY/déco y est, et le format vidéo démo fonctionne | 0,10–0,35 € | 40–140 €/jour |
| Pinterest Ads | Les gens y cherchent justement des projets à faire | 0,10–0,30 € | complément de 20–50 €/jour |
| TikTok Ads (Spark Ads) | Boost des vidéos organiques qui marchent déjà | 0,05–0,25 € | à tester avec 20 €/jour |

- **Budget total sur 7 jours : environ 400 à 900 €** pour tenir ~400 visites/jour payées à partir de J3.
- Ces CPC sont des ordres de grandeur, pas des garanties : se fier aux chiffres réels dès J2.
- **Ciblage** : France, 25–55 ans, intérêts bricolage, rénovation, décoration, Leroy Merlin, Castorama, IKEA, propriétaires récents.
- **Objectif de campagne** : « Trafic », optimisé pour « Vues de page de destination » (pas « clics sur le lien »).
- **Page d'atterrissage** : une page projet avec la liste déjà calculée (effet waouh immédiat), plutôt que l'accueil vide.
- **Règle d'arrêt** : couper toute pub dont le CPC dépasse 0,40 € après 300 impressions de test.

---

## 6. Suivi quotidien (5 minutes par jour)

| Indicateur | Où le voir | Cible J7 |
|---|---|---|
| Visiteurs/jour | Vercel Analytics | 1 000 |
| Visites par source (`utm_source`) | Vercel Analytics → UTM | 5 canaux actifs |
| % de visiteurs qui lancent une analyse | événement `analyse_lancee` | > 25 % |
| Partages / visiteurs | événement `partage` | > 3 % (boucle virale) |
| Pages indexées | Search Console | 100+ |
| Coût par visite payante | Meta et Pinterest Ads | < 0,25 € |

---

## 7. Après J7 : rendre le trafic durable (semaines 2 à 8)

- **SEO programmatique** : 1 000+ pages « liste de matériel + quantités » pour les tutoriels FR les plus populaires.
- **30 nouveaux guides de calcul**, un par requête FR à fort volume : béton/dalle, enduit, isolation des combles, lambris, gravier, pavés, clôture, laine de verre, plinthes, joint silicone, etc. Chacun avec sa réponse courte en tête, ce qui le rend aussi citable par les IA (ChatGPT, Perplexity, Google AI Overviews).
- **Versions EN/ES/DE propres** grâce au `hreflang` : multiplier les marchés sans créer de nouveau contenu.
- **Affiliation magasins** (Amazon, ManoMano, Leroy Merlin) : rentabiliser le trafic pour financer la pub.

---

## 8. Sécurité et conformité : à demander à Claude Code dans VS Code

*Ajouté le 12/12/2026, à partir de 3 vidéos TikTok sur le lancement d'un site fait avec l'IA :*
- *@buildwithmathias : « 20 choses à vérifier avant de lancer ton site » ;*
- *@saas_builders : « 20 protections contre les hackers » ;*
- *@abyane_nb : « les pièges juridiques avant ta première vente ».*

### 8.1 Ce que j'ai vérifié de l'extérieur sur reeltobuild.com

**Déjà en place (bravo, peu de sites font aussi bien) :**

| Point des vidéos | État sur reeltobuild.com |
|---|---|
| HTTPS forcé | ✅ HSTS 2 ans + `preload`, redirection http → https |
| Protection XSS et clickjacking | ✅ CSP stricte avec nonce et `strict-dynamic`, `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `nosniff` |
| En-têtes de confidentialité | ✅ `Referrer-Policy`, `Permissions-Policy` (caméra, micro et géolocalisation coupés) |
| Polices Google chargées depuis les serveurs de Google (condamnation à Munich, 100 €) | ✅ Aucune police externe (`font-src 'self'`) |
| Anti-spam / anti-bot | ✅ Cloudflare Turnstile présent dans la CSP |
| Vidéos YouTube | ✅ Domaine `youtube-nocookie.com` (sans cookies) |
| Page 404 personnalisée, favicon, image réseaux, sitemap + robots.txt | ✅ |
| Mentions légales, confidentialité, CGU | ✅ Pages présentes ; affiliation Amazon déclarée ; hébergeur indiqué |
| Fichiers sensibles exposés (`/.env`, `/.git/config`) | ✅ 404 |
| Pages privées (`/admin`, `/tester`, `/list`) | ✅ `noindex` |
| Bannière cookies | ✅ Probablement inutile : aucun traceur tiers détecté (à confirmer après l'ajout des analytics) |

**Points d'attention trouvés :**
1. 🔴 **`/admin` accepte un « code administrateur » de secours dans le champ mot de passe** (c'est écrit sur la page). Un secret unique et partagé est la cible n°1 des attaques par force brute. Le texte annonce en plus son existence aux attaquants.
2. 🟠 **Images de créateurs Pinterest et YouTube republiées** sur les pages `/idees` et `/projet`. La vidéo @abyane_nb cite 9 000 € de condamnation pour une seule photo utilisée sans autorisation. Le bouton « Vous êtes l'auteur et voulez la retirer ? » réduit le risque sans l'annuler : préférer l'intégration officielle (embed) ou une vignette avec lien, plutôt qu'une copie de l'image.
3. 🟠 **« Site édité par un particulier, à titre non professionnel »** alors que le site perçoit des commissions d'affiliation et propose une offre `/pro`. Dès qu'il y a un revenu régulier, un statut (micro-entreprise par exemple) et une identification complète deviennent probablement nécessaires. **À valider avec un juriste ou un expert-comptable**, je ne peux pas trancher.
4. 🟠 **Analytics à venir (section 2)** : ne jamais activer l'enregistrement de session (« session replay ») sans masquer les champs. La vidéo montre `maskAllInputs: false`, ce qui enregistre les mots de passe en clair. Vercel Web Analytics, sans cookies, évite le sujet.
5. 🟡 **Âge et consentement** : si une inscription ou une newsletter arrive, prévoir l'accord parental pour les moins de 15 ans (France) et ne pas pré-cocher de case marketing.
6. 🟡 **Futurs e-mails ou offre Pro payante** : lien de désinscription obligatoire dans chaque e-mail. Si un abonnement est lancé, le bouton doit dire « Commande avec obligation de paiement ». Sans information sur le délai de rétractation de 14 jours, ce délai passe à 12 mois.

Tout ce qui se passe **côté serveur** (API, base de données, clés, dépendances) ne se voit pas de l'extérieur. C'est le rôle du prompt ci-dessous.

### 8.2 Prompt à coller dans Claude Code (VS Code), à la racine du projet ReelToBuild

> Copie-colle tel quel. Il demande d'abord un rapport, puis des corrections par petits lots que tu valides.

```text
Tu es auditeur sécurité et conformité (France/UE) sur ce projet Next.js déployé sur Vercel : reeltobuild.com.
Le site est déjà en ligne. Étape 1 : AUDIT SEUL, sans rien modifier.
Rends un rapport SECURITY_AUDIT.md avec, pour chaque point : OK / À corriger / Non applicable,
le fichier et la ligne concernés, la gravité (critique/haute/moyenne/basse) et le correctif proposé.

Déjà vérifié de l'extérieur (ne pas refaire, sauf régression) : HSTS, CSP avec nonce, X-Frame-Options,
Referrer-Policy, Permissions-Policy, Turnstile, 404 custom, aucune police Google externe.

A. Accès et admin
1. /admin : supprime le « code administrateur de secours » accepté dans le champ mot de passe,
   ou remplace-le par un vrai 2e facteur (TOTP ou lien magique). Retire le texte qui l'annonce.
2. Mots de passe hachés (argon2id ou bcrypt), jamais stockés ni journalisés en clair.
3. Limite de tentatives de connexion par IP et par compte (/admin, /tester), avec délai croissant.
4. Cookies de session : HttpOnly, Secure, SameSite=Lax/Strict, durée limitée, rotation à la connexion.
5. Protection CSRF sur toutes les routes qui modifient des données (POST/PUT/DELETE, server actions).
6. Chaque route /api et chaque server action vérifie côté serveur l'authentification ET l'autorisation
   (un utilisateur ne voit que ses propres données : listes, projets, pages créateur).
   Les routes /admin sont protégées par le middleware ET dans le handler.

B. Secrets et clés API
7. Aucune clé (LLM, YouTube, TikTok, Pinterest, Amazon/affiliation, Google Cloud Storage, Cloudflare)
   n'est exposée au navigateur : cherche NEXT_PUBLIC_* sensibles, les clés en dur, et les appels
   aux API payantes faits depuis le front.
8. Analyse tout l'historique Git à la recherche de secrets (gitleaks ou trufflehog). Liste les clés
   à révoquer et à régénérer. Vérifie .gitignore (.env*, *.pem).
9. Bucket storage.googleapis.com : pas de lecture/écriture publique non voulue. URL signées à durée
   courte pour les envois de fichiers.

C. Entrées et API (point critique : le site lit des URL et des vidéos envoyées par les visiteurs)
10. Validation côté serveur (zod) de chaque entrée : URL, dimensions, textes, formulaire /pro.
11. Protection SSRF sur l'analyse de liens : liste blanche des domaines (youtube, tiktok, instagram,
    pinterest), refus des IP privées/locales/metadata (169.254.169.254, 10/8, 127/8…), redirections
    limitées et revérifiées, délai d'attente et taille maximale.
12. Envois de fichiers (« importer une vidéo ou des photos ») : taille max, type vérifié par le contenu
    (et pas seulement par l'extension), nom aléatoire, pas d'exécution, suppression après analyse.
13. Injection de prompt : le texte d'une vidéo ou d'une légende ne doit jamais pouvoir modifier les
    instructions système du LLM ni déclencher d'action. La sortie du LLM est validée par un schéma.
14. Limite de débit et quotas sur /api/teaser et sur toutes les routes qui appellent le LLM
    (par IP + empreinte, et Turnstile au-delà d'un seuil), avec un plafond de coût journalier global
    pour éviter une facture énorme si un bot attaque.
15. Requêtes SQL/ORM paramétrées uniquement ; aucune construction de requête par concaténation.
16. XSS : pas de dangerouslySetInnerHTML avec des données externes (titres de vidéos, légendes Pinterest,
    noms de créateurs) sans les nettoyer (DOMPurify ou équivalent).
17. Liens magasins et affiliés : seulement vers des domaines en liste blanche (pas de redirection
    ouverte), rel="sponsored noopener noreferrer".
18. Prix et commissions recalculés côté serveur, jamais repris tels que le client les envoie.

D. Dépendances et configuration
19. npm audit / pnpm audit : corrige les failles hautes et critiques. Supprime les paquets inutiles.
    Next.js à jour (failles connues du middleware).
20. Vercel : pas de source maps publiques en production, poweredByHeader: false, Deployment
    Protection activée sur les previews, variables d'environnement séparées par environnement.
21. Les messages d'erreur ne renvoient ni stack trace ni requête SQL au navigateur.
22. Journalisation des connexions admin et des erreurs, sans données personnelles en clair.

E. Conformité France/UE (RGPD, CNIL, code de la consommation)
23. Analytics : Vercel Web Analytics (sans cookies). Si un outil de replay ou de heatmap est ajouté,
    masquer toutes les saisies (maskAllInputs: true) et demander le consentement.
24. Inventaire des cookies et stockages locaux (localStorage de « Ma liste ») : bannière seulement si
    un traceur non exempté existe. Mettre la politique de confidentialité à jour en conséquence.
25. Formulaire /pro : case marketing jamais pré-cochée, consentement séparé, durée de conservation
    indiquée, pas de collecte inutile.
26. Si inscription ou newsletter : âge vérifié (< 15 ans = accord parental), lien de désinscription
    dans chaque e-mail, double opt-in.
27. Si paiement ou abonnement : bouton « Commande avec obligation de paiement », information sur le
    droit de rétractation de 14 jours (sinon il passe à 12 mois), récapitulatif avant paiement,
    résiliation en 3 clics.
28. Images tierces (Pinterest, YouTube) : liste les endroits où une image de créateur est copiée ou
    re-servie et propose de la remplacer par l'embed officiel, une vignette liée ou une image générée.
    Garde le formulaire de retrait.
29. Mentions légales : signale si le statut « particulier non professionnel » est incohérent avec les
    revenus d'affiliation et l'offre /pro (à valider avec un humain, ne rien inventer).

Étape 2 : quand je valide le rapport, corrige par lots (critique → basse), un commit par lot,
avec des tests pour chaque correctif (auth, rate limit, SSRF, validation). Ne désactive aucun test.
Étape 3 : re-teste tout et mets à jour SECURITY_AUDIT.md avec « corrigé / reste à faire ».
```

### 8.3 Ordre conseillé (à caser dans le plan des 7 jours)
- **J1, avant de lancer la pub** : lots A1, A3, C11, C14. Une campagne qui envoie 1 000 visites par jour attire aussi des bots, qui peuvent faire exploser la facture du LLM.
- **J2–J3** : lots B (secrets) et D (dépendances).
- **J4–J7** : lot E (conformité), avant de démarcher les créateurs et les marques sur `/pro`.

### 8.4 Points des vidéos déjà couverts par la partie SEO
Meta title, image réseaux, sitemap, textes alternatifs des images, vitesse, responsive, outil d'analytics (section 2) : rien à ajouter. Le contraste et les liens cassés sont à faire contrôler par Claude Code avec un audit Lighthouse.

---

## 9. Prompt SEO et mesure pour Claude Code (complément du prompt sécurité)

> Le prompt de la section 8.2 ne couvre que la sécurité et la conformité. Celui-ci reprend les correctifs SEO et de mesure des sections 1 et 2. À lancer **avant** le prompt sécurité : la mesure doit être en place avant la pub.

```text
Tu es expert SEO technique sur ce projet Next.js déployé sur Vercel : reeltobuild.com.
Public principal : France. Le site existe aussi en en, es, pt, de.
Étape 1 : AUDIT SEUL, sans rien modifier. Rends SEO_AUDIT.md avec, pour chaque point :
OK / À corriger, fichier et ligne, impact (fort/moyen/faible) et correctif proposé.

Constats déjà faits de l'extérieur, à confirmer dans le code :
- La langue est choisie selon l'IP (ou le pays) sur une même URL. Il n'y a pas d'URL par langue
  (/fr et /en renvoient 404) ni de hreflang, et <html lang="en"> est servi même sur les pages
  françaises. Google, qui explore depuis les États-Unis, voit donc l'interface anglaise autour d'un
  contenu français (ex. titre « Comment peindre un mur ? (Castorama): supply list and quantities »).
- Le JSON-LD WebSite annonce 5 langues alors qu'une seule version est indexable.
- La page d'accueil est en anglais pour Google.
- Le sitemap ne contient que 34 URL (12 projets, 4 idées, 6 guides).
- Vercel Web Analytics n'est pas activé et aucun outil de mesure n'est présent.
- La page /pro est mince (≈190 mots).

A. Mesure (priorité J1)
1. Installer @vercel/analytics (<Analytics />) et @vercel/speed-insights. Pas de cookies, pas de replay.
2. Événements personnalisés : analyse_lancee, liste_affichee, clic_magasin (avec le magasin),
   partage (avec le canal), formulaire_pro_envoye.
3. Conserver les paramètres UTM à travers la navigation, et les ajouter automatiquement aux liens
   partagés (cartes Pinterest, Story/Reel, « Envoyer la liste ») : utm_source=share&utm_medium=<canal>.

B. Langues et internationalisation (impact le plus fort)
4. Français par défaut sur le domaine racine (/, /guides, /projet, /idees…).
5. Préfixes de langue pour les autres versions : /en, /es, /pt, /de (routing i18n de Next.js
   ou middleware), avec des slugs traduits quand le contenu l'est.
6. Sur chaque page : <link rel="alternate" hreflang="fr|en|es|pt|de|x-default">, un canonical
   propre à chaque langue, et <html lang> correct, générés côté serveur.
7. Ne plus changer la langue du contenu selon l'IP sur une URL donnée. À la place, proposer une
   bannière « Voir le site en … ». Le pays (pour les magasins et les unités) peut rester détecté,
   mais séparément de la langue.
8. Ne jamais mélanger les langues : titres, meta descriptions, menus, fil d'Ariane, boutons et
   schéma JSON-LD (inLanguage) dans la langue de la page.
9. Sitemap multilingue avec des entrées xhtml:link hreflang, ou un sitemap par langue + index.

C. Pages indexables (SEO programmatique)
10. Chaque analyse publique ou d'exemple devient une page /projet/<slug> indexable, ajoutée
    automatiquement au sitemap (lastmod réel). Seuil de qualité : liste unique, au moins 150 mots
    de texte utile (résumé, étapes, budget, difficulté) ; sinon noindex.
11. Prévoir la génération de 100 à 300 pages à partir des tutoriels FR les plus vus
    (Castorama, Leroy Merlin, créateurs DIY), via un script relançable et un statut brouillon/publié.
12. Données structurées par type de page : HowTo (étapes, outils, fournitures, coût estimé)
    et ItemList sur /projet et /idees ; FAQPage sur les guides ; BreadcrumbList partout.
    Valider avec le Rich Results Test.
13. Maillage interne : sur chaque projet, liens vers 3 à 6 projets similaires et vers le guide de
    calcul concerné ; sur chaque guide, liens vers les projets qui l'utilisent.
14. Préparer un gabarit pour ajouter facilement de nouveaux guides de calcul (béton/dalle, enduit,
    isolation des combles, lambris, gravier, pavés, clôture, plinthes…) : réponse courte en tête,
    méthode, exemple chiffré, erreurs à éviter, calculateur, FAQ.
15. Page d'accueil en français pour la version FR : H1 et texte qui contiennent les requêtes cibles
    (« liste de matériel », « calcul quantités bricolage », « liste de courses travaux »).
16. Étoffer /pro (≥ 600 mots) : exemples concrets, captures, chiffres, FAQ, cas créateurs et marques.

D. Technique et indexation
17. Ajouter le protocole IndexNow (clé + ping à chaque nouvelle page) pour Bing et Yandex.
18. Préparer la vérification Google Search Console et Bing Webmaster (balise meta ou fichier),
    sans y mettre de secret.
19. Image Open Graph propre à chaque projet et guide (titre + visuel), dans la bonne langue.
20. Core Web Vitals : vérifier LCP, CLS et INP sur l'accueil, un guide et un projet (Lighthouse
    mobile). Images en next/image avec alt descriptif dans la langue de la page.
21. Contrôler les liens cassés internes et externes, les redirections en chaîne, et les pages
    orphelines (absentes du maillage et du sitemap).
22. robots.txt : garder /admin, /api, /share, /tester, /list exclus ; vérifier qu'aucune page utile
    n'est bloquée par erreur.

E. Viralité
23. Les cartes Pinterest, Stories et listes partagées affichent « Liste faite avec ReelToBuild.com »,
    avec un lien qui porte des UTM.
24. Ajouter « Envoyer la liste par WhatsApp » et « Copier le lien » sur chaque liste.

Étape 2 : quand je valide le rapport, implémente par lots dans cet ordre : A (mesure),
B (langues), D (indexation), C (pages), E (viralité). Un commit par lot.
Mets en place des redirections 301 si des URL changent, et ne casse aucune URL déjà indexée.
Étape 3 : vérifie le rendu sur 3 pages (accueil, un guide, un projet) en simulant Googlebot
depuis les États-Unis ET un visiteur français : même langue, bon hreflang, bon <html lang>.
Mets à jour SEO_AUDIT.md avec « fait / reste à faire ».
```

**Hors code (à faire toi-même le J1) :** créer Google Search Console et Bing Webmaster Tools, y soumettre le sitemap, puis demander l'indexation des 20 pages les plus importantes.

## 10. Prompt UX et conversion « référence DIY » pour Claude Code

Synthèse de 4 analyses (Claude, Gemini, Perplexity, ChatGPT) confrontées au site en ligne (14/12/2026).
Points écartés car déjà en place : partage direct (Android share_target et raccourci iPhone), envoi WhatsApp, mode magasin, export PDF/CSV.
Point écarté car irréaliste aujourd'hui : un test A/B (16 humains par semaine, aucun résultat significatif avant des mois).

```text
RÔLE
Tu es lead produit + designer UX mobile + dev Next.js senior sur ReelToBuild (reeltobuild.com).
Objectif : qu'un visiteur venu de Pinterest/TikTok/Instagram sur mobile obtienne une liste qu'il
comprend, en laquelle il a confiance et qu'il a envie d'acheter, en moins de 60 secondes.
Cible : couple 25-40 ans, débutant, inspiré par une photo, peur de se tromper, de trop dépenser,
de retourner 3 fois au magasin. Il arrive avec un cerveau « déco », pas « métreur ».
Principe directeur : d'abord rassurer (budget, faisabilité, quantités), ensuite détailler (technique repliée).
Slogan de travail : « Tu l'as enregistré. Maintenant, construis-le. » / EN « Stop saving projects. Start building them. »

ÉTAPE 0 — AUDIT AVANT DE TOUCHER AU CODE (livrer UX_AUDIT.md, ne rien modifier)
- Cartographie : accueil, page idée (/idees/[id]), onglets Projet/Liste/Fiche/Conseils, résultat d'analyse,
  exemple « Voir un exemple en 1 seconde », /raccourci, /a-propos, composants partagés, i18n, calcul des quantités,
  source des prix, tracking /admin.
- Captures 390 px (Playwright) en FR et en US de : accueil (1er écran + page entière), /idees/944348615647281662
  (chaque onglet), un résultat d'analyse YouTube. Mesurer la hauteur en écrans de chaque page.
- Inventaire des écarts constatés (à confirmer dans le code) :
  a) Quantités affichées « – bidon / – pot / – boîte » + badge « à vérifier » sur chaque ligne + bandeau
     « 19 quantités à vérifier » alors qu'une pièce par défaut existe.
  b) Accueil : ~3 500 mots, exemple peinture déplié avec jargon (RAL 9001, EN 166, couverture m²/L, formules,
     statuts Estimated/Validated, « incohérence détectée »).
  c) Unités mélangées (sqft, lb, gal, yd visibles côté FR ; m² côté US) et libellés mal traduits.
  d) Promesse « Lien YouTube, TikTok, Insta… » alors que les liens TikTok/Reels ne fonctionnent pas (import vidéo seulement).
  e) Aucune fourchette de budget ; idées sans photo forte ni titre clair (« 33 items ») ; image du projet en vignette.
  f) Niveaux « Débutant 44 / Expert 36 / L'essentiel 16 » incompris ; « Fiche » obscur ; 5 boutons de partage.
  g) Aucun signe de confiance (qui est derrière, mention d'affiliation seulement en bas de page).
- Pour chaque point : fichier(s) concerné(s), cause, correctif proposé, risque. Puis ATTENDS MON ACCORD.

RÈGLES NON NÉGOCIABLES (à vérifier à chaque phase)
1. Ne jamais casser : /share?text= (raccourcis iPhone installés), /share-target et share_target du manifest,
   les URLs existantes (SEO), la CSP stricte à nonce, Turnstile, les headers de sécurité, « gratuit, sans compte ».
2. Aucune donnée inventée : pas de faux témoignages, faux compteurs, fausses notes, faux prix. Un chiffre
   d'usage n'apparaît que s'il vient de la base et dépasse un seuil que je fixe. Sinon, rien.
3. Budget : jamais un chiffre sans source. Calcul = Σ(quantité × prix connu). Afficher une fourchette
   seulement si ≥ 70 % des articles (en valeur estimée) ont un prix ; sinon « Budget : voir les prix ».
4. Honnêteté sans anxiété : garder les hypothèses (c'est notre différence), mais en langage de copain,
   repliées, et n'alerter que sur ce qui est vraiment incertain.
5. Une seule langue et un seul système d'unités par région (FR/EU : métrique ; US : impérial), y compris
   dans les specs, catégories, unités de conditionnement et textes générés. Test automatisé qui échoue si
   « sqft|gal|lb|yd|in\b » apparaît dans le rendu FR (et l'inverse pour les unités métriques côté US quand une
   conversion existe).
6. Mobile d'abord (390 px), pouce, contrastes AA, cibles ≥ 44 px, focus visibles, aria corrects.
7. Performance : LCP mobile < 2,5 s, CLS < 0,1, pas de nouvelle dépendance lourde ; images next/image,
   dimensions fixes, lazy hors écran.
8. Ne rien supprimer de fonctionnel : déplacer, replier, renommer. La structure en onglets, la liste groupée
   repliable, Aperçu/Détail technique, Conseils, mode magasin, cases « je l'ai déjà », niveaux, export PDF/CSV restent.
9. Branche dédiée, un commit par point, prévisualisation Vercel, captures avant/après. Pas de merge dans main
   sans mon accord explicite.

PHASE 1 — LA PROMESSE TENUE (priorité absolue)
1.1 Quantités toujours chiffrées : calcul immédiat avec une taille par défaut cohérente avec le projet.
    En tête de liste : « Calculé pour un WC standard (1,6 m²) · Ajuster ». Plus jamais « – unité » sans nombre.
    Si une quantité est vraiment incalculable : donner une valeur prudente + « environ ».
1.2 Provenance discrète par ligne (signature ReelToBuild) : icône + infobulle au toucher
    « Vu dans la vidéo » / « Calculé pour ton projet » / « À confirmer » (ce dernier réservé aux cas réels,
    avec la raison en une phrase et ce qu'il faut vérifier). Une ligne de synthèse :
    « Lu dans la vidéo : 8 · Calculé pour toi : 11 ». Supprimer le bandeau orange et les badges en série.
1.3 Tailles prêtes au lieu du formulaire : puces « WC (1–2 m²) · Petite SDB (4 m²) · Chambre (10–12 m²) ·
    Salon (20 m²) · Un mur (3 × 2,5 m) · Mes mesures ». Adapter les puces au type de projet (mur, meuble :
    largeur/hauteur). Recalcul instantané côté client.
1.4 Hypothèses en langage humain, repliées : « On a compté 2 couches (le standard pour un beau rendu).
    Passe à 3 si ton mur est foncé. » Formules, couvertures, statuts de validation → accordéon fermé
    « Détail du calcul ».

PHASE 2 — LE PREMIER ÉCRAN DE LA PAGE IDÉE / RÉSULTAT (ce que voit le couple sans scroller)
Ordre : photo du projet (~1/3 d'écran, recadrée) → titre clair → ligne de réassurance
« ⏱ 1 week-end · Niveau débutant · 💶 120–180 € » → puces de taille → bouton « Voir ma liste (16 articles) ».
2.1 Budget estimé (règle 3), avec « estimation · prix réels chez les enseignes » et le détail par magasin
    dans l'onglet Liste.
2.2 Faisabilité : durée et niveau issus des données existantes ; un lien « Le faire toi-même ou faire faire ? »
    reprenant la première alerte de Conseils (ex. « Appelle un pro si le mur est humide »).
2.3 Liste par défaut = « Juste les matériaux » ; séparer visuellement « À acheter » et
    « À sortir du placard » (outils, avec « je l'ai déjà »). Renommer les niveaux :
    « Juste les matériaux (16) · J'ai déjà des outils (36) · Je pars de zéro (44) », avec une ligne d'aide.
2.4 Le niveau débutant garde sa marge de sécurité (+15 %) et le dit : « +15 % pour les chutes, tu ne seras pas
    à court dimanche ».
2.5 « Fiche » → « Résumé à partager ». Partage : 2 boutons visibles « Envoyer à mon/ma partenaire »
    (WhatsApp, puis SMS/Web Share) et « Plus » (copier, Story/Reel/Pin, visuel Pinterest).
2.6 Mention d'affiliation tôt et simple, près du premier lien magasin :
    « Certains liens nous rapportent une petite commission, sans changer ton prix. »
Cible : la page idée tient en ≤ 2 écrans en Aperçu ; la liste démarre avant 1,5 écran.

PHASE 3 — L'ACCUEIL QUI DONNE ENVIE D'ESSAYER
3.1 Au-dessus de la ligne de flottaison, uniquement : titre émotionnel + sous-titre
    (« Colle ton tuto déco ou brico, obtiens ta liste de courses chiffrée ») + DEUX actions sans ambiguïté :
    « Coller un lien YouTube ou Pinterest » et « Importer une vidéo TikTok ou Reel » (+ aide d'une ligne :
    « Sur TikTok : Partager → Enregistrer la vidéo, puis importe-la ici »). Icônes des 4 plateformes.
    « Gratuit · Sans compte · Vidéo supprimée après lecture ».
    Supprimer toute mention suggérant que les liens TikTok/Instagram fonctionnent tant que ce n'est pas vrai.
3.2 Bouton secondaire « Voir un exemple en 1 seconde » → ouvre un projet coup de cœur (tête de lit ou mur en
    tasseaux) avec un curseur de largeur : le nombre de tasseaux et le budget bougent en direct. C'est la démo.
3.3 Remplacer la fiche peinture dépliée par 3 cartes visuelles « photo du résultat → liste » :
    photo, titre clair, durée, niveau, budget (si règle 3 OK), bouton « Tester avec mes dimensions ».
    Toute la technique de l'exemple passe derrière « Détail du calcul ».
3.4 « Comment ça marche » en 3 pictos : Colle ton inspiration → On repère les matériaux →
    Ajuste et achète.
3.5 Bloc « Qui est derrière ReelToBuild » : 2 phrases + photo (TEXTE ET PHOTO FOURNIS PAR MOI, laisser un
    emplacement clairement marqué en attendant), aussi sur /a-propos.
3.6 Réduire l'accueil d'au moins 50 % en hauteur sans perdre de contenu indexable utile (déplacer vers
    les pages idées / guides, avec liens internes).
3.7 Si l'utilisateur colle un lien TikTok/Instagram : message immédiat et bienveillant
    « Les liens TikTok ne passent pas encore. Enregistre la vidéo et importe-la ici » + bouton d'import.

PHASE 4 — DEVENIR LA RÉFÉRENCE DIY (contenu et SEO, sans réseau social ni compte)
4.1 Chaque carte et page idée a : vraie image (droits vérifiés, attribution source), titre en langage
    courant, budget, durée, niveau. Jamais « 33 items » comme titre.
4.2 Pages « calculateur » indexables par besoin réel, alimentées par le moteur existant :
    « Combien de peinture pour une chambre de 12 m² », « Combien de tasseaux pour un mur de 3 m »,
    « Quantité de carrelage + colle + joint pour 4 m² »… FR et EN, unités locales, liens vers idées liées.
4.3 Données structurées (HowTo/ItemList/BreadcrumbList), hreflang, <html lang> correct, titres/metas uniques,
    maillage interne idées ↔ calculateurs ↔ guides. Mettre à jour le sitemap.
4.4 Visuel Pinterest auto enrichi : photo, budget, matériaux clés, « Liste complète sur reeltobuild.com ».
4.5 NE PAS faire maintenant : compte obligatoire, réseau social, chatbot omniprésent, gestion de chantier,
    devis pro, comparateur de prix temps réel.

PHASE 5 — MESURE (avant de juger quoi que ce soit)
5.1 Événements dans le tracking /admin existant (hors bots, hors mes appareils) :
    home_view, import_start (lien|vidéo|photo), unsupported_link, analysis_success/fail, example_open,
    size_preset_selected, list_view, level_changed, share (canal), store_click (enseigne), pdf_export.
5.2 Entonnoir dans /admin : visite → import ou exemple → liste obtenue → taille ajustée → partage ou clic
    magasin, par source et par pays, avec comparaison période avant/après chaque phase.
5.3 KPI principal : % de visiteurs humains qui obtiennent une liste exploitable. Pas de test A/B tant que le
    trafic est < 1 000 humains/semaine : comparaison avant/après + 5 tests utilisateurs filmés (je les organise).

LIVRABLES À CHAQUE PHASE
- Captures 390 px avant/après (FR et US), hauteur en écrans avant/après.
- Liste des fichiers modifiés, tests ajoutés (unités par région, quantités jamais vides, budget masqué si
  couverture < 70 %, /share?text= toujours en 303 vers /?text=), Lighthouse mobile avant/après.
- Ce qui reste à décider par moi (textes, photos, seuils).
Commence par l'ÉTAPE 0 et arrête-toi après UX_AUDIT.md.
```

## 11. Prompt design « éditorial chaleureux » pour Claude Code

Référence : vidéo d'un site de cuisiniste (style seulement ; ne pas copier marque, textes ni photos). À appliquer avec le prompt UX de la section 10 : la section 10 décide quoi afficher, celle-ci décide comment c'est dessiné.

```text
REFONTE VISUELLE DE REELTOBUILD : STYLE « ÉDITORIAL CHALEUREUX », ORANGE DU LOGO EN ACCENT
Je joins des captures d'un site de référence (cuisiniste). Reprends son LANGAGE VISUEL, pas son contenu :
interdiction de copier sa marque, ses textes, ses photos ou son 3D. Tout le contenu reste celui de ReelToBuild.
Ce prompt complète le prompt UX (quantités toujours chiffrées, budget seulement si ≥ 70 % des prix connus,
provenance par ligne, tailles prêtes, accueil à 2 actions) : il en définit l'apparence. Toutes ses règles
non négociables s'appliquent (/share?text=, share_target, CSP à nonce, Turnstile, aucune donnée inventée,
pas de merge sans mon accord).

0. AVANT DE CODER
- Lis le logo et les couleurs actuelles dans le code ; relève l'hex exact de l'orange du logo.
- Propose dans DESIGN_SYSTEM.md : tokens (couleurs, typo, rayons, ombres, espacements), composants, et
  3 maquettes mobiles 390 px (accueil, page idée, onglet Liste) en HTML statique ou captures. ATTENDS MON ACCORD.

1. CE QUE JE VEUX REPRENDRE DE LA RÉFÉRENCE
- Fond clair très doux (blanc cassé légèrement froid/gris), beaucoup d'air, cartes arrondies (rayon 20–28 px),
  ombres très légères, presque pas de bordures.
- Hero = grande carte sombre et chaude (brun/espresso) avec photo plein cadre + dégradé, insérée avec marges
  (pas pleine largeur), coins arrondis.
- Titres en deux graisses sur deux lignes : 1re ligne fine, 2e ligne grasse
  (ex. « Tu l'as enregistré. / **Maintenant, construis-le.** » ; « Ta liste, / **sans te tromper.** »).
- Petits sur-titres en capitales espacées précédés d'un point d'accent (« • COMMENT ÇA MARCHE »).
- Boutons pilule : principal plein, secondaire transparent ; flèche → à droite.
- Rangée de « puces de confiance » sous le hero (icône + texte court).
- Tuiles chiffres : une grande tuile sombre + deux petites claires (chiffres fins et grands).
- Parcours en étapes « ÉTAPE 2 SUR 3 » avec barre de progression segmentée fine, « ← Retour » discret,
  tuiles de choix sélectionnables (pastille/visuel + titre + sous-titre + coche en haut à droite).
- Carte « Combien ça coûte ? » sombre : visuel, curseur (ex. largeur du mur), puces d'options,
  GRANDE fourchette de prix, mention en petit, bouton pleine largeur.
- Cartes d'inspiration photo avec titre en surimpression en bas à gauche et bouton « + » rond.
- Frise « Comment ça marche » : pastilles numérotées reliées par une ligne courbe d'accent.
- FAQ en accordéon avec « + » (titre type « Avant que tu demandes. »).
- Barre d'action flottante en bas sur mobile (pilule : icône + « Importer ma vidéo → »), qui apparaît après
  le hero et disparaît au-dessus du clavier et du footer.

2. COULEURS (tokens CSS, mode clair ; prévoir le sombre plus tard)
- --bg : blanc cassé doux ; --surface : blanc ; --ink : quasi-noir chaud ; --muted : gris chaud.
- --espresso : brun très foncé chaud (hero, carte prix, tuile chiffre).
- --accent : ORANGE DU LOGO. Usage : point des sur-titres, barre de progression, coches de sélection,
  pastilles et ligne de la frise, curseur, liens, focus visibles, icône de la barre flottante, badge
  « ✓ Vu dans la vidéo ». Pas de grands aplats orange.
- --accent-ink : orange assombri pour tout TEXTE orange sur fond clair (contraste AA ≥ 4,5:1, à vérifier).
- Bouton principal : sur fond sombre, pilule couleur « crème/beurre » chaude avec texte foncé (comme la
  référence) ; sur fond clair, pilule --accent avec texte qui passe AA (sinon --accent-ink + texte blanc).
  Montre-moi les deux options sur la maquette et je choisis.
- Couleur de catégorie uniquement en petites pastilles, jamais en fond de section.

3. TYPOGRAPHIE
- Une seule famille sans-serif néo-grotesque (Inter ou Geist via next/font, auto-hébergée, subset latin,
  display swap) en 300 / 400 / 600. Titres 32–40 px mobile, interlignage serré, léger crénage négatif.
- Chiffres tabulaires pour quantités et prix.

4. APPLICATION À REELTOBUILD
- ACCUEIL : hero sombre avec une photo de projet DIY dont j'ai les droits (sinon emplacement marqué) ;
  titre 2 graisses ; 2 actions (« Importer une vidéo TikTok ou Reel », « Coller un lien YouTube ou Pinterest ») ;
  rangée d'icônes plateformes à la place des pastilles de finitions. Puces de confiance réelles uniquement :
  « Gratuit · Sans compte · 6 pays · 28 enseignes · Vidéo supprimée après lecture ».
  Tuiles chiffres : seulement des chiffres vrais lus en base (nb d'idées prêtes, 28 enseignes, 6 pays) ;
  jamais de nombre d'utilisateurs. Puis cartes d'inspiration (idées à refaire), frise 3 étapes, FAQ, footer.
- PAGE IDÉE / RÉSULTAT : photo du projet en carte arrondie (~1/3 d'écran) ; titre 2 graisses ;
  ligne « ⏱ durée · niveau · 💶 budget » ; parcours en 3 étapes :
  ÉTAPE 1 « Ta taille » (tuiles WC / Petite SDB / Chambre / Salon / Un mur / Mes mesures),
  ÉTAPE 2 « Ce que tu as déjà » (Juste les matériaux / J'ai déjà des outils / Je pars de zéro),
  ÉTAPE 3 « Ta liste » ; puis carte sombre « Combien ça coûte ? » avec curseur et fourchette
  (affichée seulement si la règle des 70 % est remplie, sinon « Voir les prix par magasin »).
  Les onglets Liste / Résumé à partager / Conseils restent accessibles ; Détail technique replié.
- LISTE : cartes groupées par catégorie, lignes aérées (nom simple, quantité en gras à droite, icône de
  provenance), bouton magasin en pilule ; mode magasin et cases « je l'ai déjà » conservés.
- CONSEILS : « Le faire toi-même ou faire faire ? » en cartes avec pastilles d'alerte.

5. MOUVEMENT
- Transitions 150–250 ms (sélection de tuile, ouverture d'accordéon, mise à jour du prix en fondu des
  chiffres). Respect de prefers-reduced-motion. Pas de parallaxe, pas de 3D, pas de librairie d'animation lourde.

6. QUALITÉ
- Mobile 390 px d'abord, puis 768 et 1280 (sur desktop : hero en 2 colonnes, largeur max ~1120 px).
- AA partout (vérifier les textes sur photo : dégradé suffisant), cibles ≥ 44 px, focus visible orange.
- Lighthouse mobile ≥ 90 perf et accessibilité ; LCP < 2,5 s (photo hero en priorité, AVIF/WebP, tailles
  fixes) ; CLS < 0,1 ; pas de nouvelle dépendance UI lourde.
- FR et US : mêmes composants, textes et unités locaux ; aucun texte codé en dur hors fichiers i18n.

7. MÉTHODE
- Branche dédiée ; commit 1 = tokens + typo (aucun changement de mise en page) ; puis un commit par
  composant (bouton, puce, tuile de choix, carte sombre prix, carte inspiration, frise, FAQ, barre flottante),
  puis un commit par page (accueil, page idée, liste).
- Captures 390 px avant/après de chaque page en FR et US, Lighthouse avant/après, prévisualisation Vercel.
- Pas de merge dans main sans mon accord.
Commence par l'étape 0 et arrête-toi après DESIGN_SYSTEM.md + maquettes.
```

## 12. Prompt espace créateurs pour Claude Code

```text
ESPACE CRÉATEURS REELTOBUILD
Objectif : quand je sollicite un créateur DIY, je génère sa liste à partir de sa vidéo, je lui envoie un lien
privé, il corrige les références et ajoute ses propres liens (affiliés ou non), et la liste publique le crédite.
Branche dédiée, maquettes 390 px d'abord, un commit par partie, prévisualisation Vercel, pas de merge sans mon accord.
Règles inchangées : /share?text= et share_target intacts, CSP à nonce, Turnstile, en-têtes de sécurité,
aucune donnée inventée, FR et US (textes i18n, unités locales).

0. AVANT DE CODER
- Lis le modèle de données des listes/articles, le pipeline d'analyse, /admin et le système de liens magasins.
- Livre CREATORS_PLAN.md : schéma de données, routes, écrans (maquettes 390 px), points de risque. ATTENDS MON ACCORD.

A. /admin/createurs (admin seulement)
- CRUD créateur : handle (validé : lettres, chiffres, _ et . ; stocké sans @), plateforme (YouTube, TikTok,
  Instagram, Pinterest), pays, contact facultatif, notes, photo (upload manuel uniquement + case « accord du
  créateur »), réglage « publication directe » (off par défaut).
- Lien de profil construit automatiquement (youtube.com/@handle, tiktok.com/@handle, instagram.com/handle,
  pinterest.com/handle).
- « Ajouter une vidéo » :
  • YouTube / Pinterest : URL analysée par le pipeline actuel ; pour YouTube, option de choisir parmi les
    dernières vidéos de la chaîne via l'API YouTube Data officielle (clé en variable d'env, jamais côté client).
  • TikTok / Instagram : identification uniquement, AUCUN flux ni scraping des vidéos du compte.
    URL de la vidéo d'origine stockée pour le crédit (jamais téléchargée par le serveur), puis UPLOAD du
    fichier vidéo pour l'analyse (pipeline actuel, vidéo supprimée après lecture).
    TikTok uniquement : préremplir handle et titre via l'oEmbed public officiel
    (https://www.tiktok.com/oembed?url=...), appel côté serveur ; si échec, saisie manuelle.
- Génération via le pipeline existant → liste rattachée au créateur, état « brouillon », éditable par moi
  (marque, référence, couleur/finition, URL produit, source_ref, note), historique et annulation.
- « Créer le lien créateur » : token aléatoire ≥ 128 bits stocké haché, lié à UNE liste, expiration 30 j
  (modifiable), révocable, régénérable. Bouton « Copier le message DM » (modèles EN et FR modifiables, lien inclus).
- Vue par créateur : listes, états (brouillon / envoyée / modifiée / publiée), liens actifs, propositions en
  attente, stats réelles hors bots (vues, clics par lien), historique.

B. /creator/[token] (sans compte, noindex, Turnstile, rate limit)
- Affiche la liste du créateur. Par article : marque, référence exacte, couleur/finition, URL produit,
  URL du créateur (affiliée ou non, magasin enregistré ou pas), « je n'ai pas utilisé cet article », commentaire.
- « Ajouter un article oublié » : nom, catégorie, spec ; la quantité est calculée par notre moteur si possible,
  sinon marquée « à confirmer » pour moi.
- Interdit : modifier les quantités, le titre, d'autres listes ou tout autre champ. Texte brut, longueurs limitées.
- Enregistrement : « publication directe » off → propositions dans une file /admin (Valider / Refuser / Modifier) ;
  on → publié immédiatement, avec historique et annulation. Message de confirmation clair au créateur.
- Interface en anglais ou français selon le créateur, mobile d'abord.

C. RÉFÉRENCES : EXACT vs ÉQUIVALENT
- Champ source_ref par article : equivalent (défaut) | exact_visible | exact_spoken | exact_description |
  creator_confirmed. « exact_* » seulement avec une preuve stockée (horodatage, extrait de transcription ou
  de description). creator_confirmed seulement après validation (ou publication directe autorisée).
- Badges publics : « ✓ Confirmé par @handle », « Vu dans la vidéo » (preuve au toucher), « Équivalent conseillé ».
- Phrase en tête : « Les marques exactes ne sont pas toujours visibles : on te propose des équivalents qui font
  le même travail. »

D. SÉCURITÉ DES LIENS CRÉATEUR
- https obligatoire ; résolution côté serveur des redirections (max 5, timeout court) pour connaître le domaine
  final ; refuser IP, ports non standard, javascript:, data:, et toute URL vers nos propres routes admin.
- Domaine final dans la liste blanche (nos enseignes + domaines validés, ex. amazon.*, liketk.it, shopltk.com)
  → accepté. Domaine inconnu → en attente de ma validation, MÊME en publication directe ; une fois validé,
  ajouté à la liste blanche.
- Rendu : rel="sponsored nofollow noopener", target _blank, domaine affiché à côté du bouton.
- Revérification périodique (lien mort ou domaine final changé → masqué + alerte dans /admin).

E. PAGE PUBLIQUE DE LA LISTE CRÉATEUR
- En-tête « Liste de @handle » + lien vers sa vidéo d'origine + lien vers son profil + photo si accord.
- Visiteur du même pays que le créateur : bouton principal = lien du créateur (« Acheté par @handle ici »),
  nos enseignes en secondaire. Autre pays : nos enseignes localisées en principal ; lien créateur masqué
  (ou secondaire si la même marketplace existe dans le pays du visiteur).
- Mention visible près des boutons : « @handle et ReelToBuild peuvent toucher une commission sur certains liens,
  sans changer ton prix. »
- Tant qu'aucune référence n'est confirmée : « Liste basée sur la vidéo de @handle. @handle n'est pas affilié à
  ReelToBuild et ne recommande pas forcément les produits listés. »
- Quantités recalculées pour la pièce du visiteur (tailles prêtes) ; design et composants existants réutilisés.
- Indexable (titre, meta, données structurées) seulement une fois publiée ; noindex en brouillon.

F. MESURE
- Événements hors bots : creator_list_view, creator_link_click (handle, domaine), store_click, share.
- Dans /admin, par créateur : vues, clics sur ses liens, clics sur nos enseignes, par pays et par période,
  pour que je puisse lui envoyer ses vrais chiffres.

G. TESTS
- Token expiré/révoqué refusé ; impossible d'éditer une autre liste, le titre ou les quantités ; lien raccourci
  résolu ; domaine inconnu jamais publié sans validation ; rel sponsored présent ; logique pays créateur/visiteur ;
  badge « Confirmé » absent tant que non validé ; aucun appel serveur à TikTok/Instagram hormis l'oEmbed TikTok ;
  stats hors bots ; /share?text= toujours en 303 vers /?text=.

LIVRABLES
- Captures 390 px : /admin/createurs, ajout de vidéo, /creator/[token], file de validation, page publique FR et US.
- Fichiers modifiés, migrations, variables d'environnement ajoutées (noms seulement).
- Ce qui reste à décider par moi : textes DM, durée des liens, liste blanche initiale, règle d'affichage des liens.
Commence par l'étape 0 et arrête-toi après CREATORS_PLAN.md.
```

## 13. Stratégie créateurs : obtenir un lien en profil ou en commentaire

Résumé (détail dans la conversation du 15/12/2026) :
- Commencer par YouTube (lien cliquable en description et en commentaire épinglé, lien lu par l'outil), puis Pinterest, puis TikTok/Instagram (liens non cliquables en commentaire : viser la page de liens en bio).
- Cible : 5 000 à 50 000 abonnés, projets avec matériel, commentaires pleins de « what did you use ? ».
- Préparer avant d'écrire : liste générée, relue, références exactes reprises de la description, quantités affichées, lien créateur prêt.
- Demande unique et petite : épingler un commentaire (YouTube) ou ajouter une ligne à sa page de liens (TikTok/Instagram).
- Contrepartie réelle : ses liens affiliés en premier pour son pays, crédit et lien vers sa vidéo, épingle Pinterest de son projet, vraies stats à J+7.
- Cadence : 5 messages personnalisés par jour, relance à J+4, dernière à J+10, puis stop.
- Interdits : poster son lien dans ses commentaires sans accord, faux chiffres, promesse de trafic.
