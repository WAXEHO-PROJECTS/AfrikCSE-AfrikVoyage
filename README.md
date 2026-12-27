# AfrikCSE & AfrikVoyage

Plateforme SaaS multi-tenant pour la gestion des avantages salariés (CSE) et des voyages d'affaires en Afrique. Le produit combine un catalogue d'avantages CSE (billetterie, offres partenaires, cashback, wallet employé) avec un module de gestion des voyages professionnels façon Navan (politiques de voyage, réservations, voyages de groupe, notes de frais).

> **État du projet (audit du 27/12/2026)** : le périmètre fonctionnel est large, mais plusieurs flux de paiement présentent des failles critiques et certaines briques sont encore simulées. Ne pas ouvrir aux clients réels avant la clôture des issues P0. Voir [État du projet](#état-du-projet) et l'issue de suivi [#173](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/173).

## Sommaire

- [Aperçu](#aperçu)
- [État du projet](#état-du-projet)
- [Stack technique](#stack-technique)
- [Architecture](#architecture)
- [Démarrage rapide](#démarrage-rapide)
- [Variables d'environnement](#variables-denvironnement)
- [Scripts utiles](#scripts-utiles)
- [Rôles & accès](#rôles--accès)
- [Paiements](#paiements)
- [Documentation complémentaire](#documentation-complémentaire)
- [Déploiement](#déploiement)
- [Contribuer](#contribuer)

## Aperçu

Le produit s'adresse à trois publics :

- **Entreprises clientes** (espace `companies/`) — administrent leur CSE (AfrikCSE) et/ou leur programme de voyages (AfrikVoyage) : catalogue, budgets, notes de frais, politiques de voyage, reporting.
- **Employés** (espace `employes/`) — consultent le catalogue d'avantages, réservent des offres/voyages, gèrent leur wallet, leur famille, leurs tickets QR et leur carte de membre.
- **Super Admin Waxeho** (espace `admin/`) — pilote la plateforme multi-tenant : organisations, partenaires, plans commerciaux, commissions, service client, API développeur.

Un quatrième espace, le **portail partenaire** (`partner-portal/`), permet aux marchands partenaires de gérer leurs offres, disponibilités et réservations avec leur propre authentification.

## État du projet

Synthèse de l'audit technique du 27/12/2026 (commit `e2b562b`). Le détail et le suivi sont dans l'issue [#173](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/173).

### Fonctionnalités par statut

| Statut | Fonctionnalités |
|---|---|
| ✅ Opérationnel | Auth (cookies httpOnly, refresh, sessions multi-appareils, CSRF), multi-tenant et RBAC, organisations et modules, catalogue CSE, demandes d'avantages, événements, communication interne, FAQ, famille, tickets QR, portail partenaire, demandes de voyage et approbations, voyages de groupe, notes de frais (saisie et workflow), notifications in-app et e-mail, audit log, plans et pays |
| ⚠️ Partiel | Paiements KkiaPay / FedaPay (webhooks à corriger : [#142](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/142), [#145](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/145)), wallet et cashback ([#144](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/144), [#146](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/146)), abonnements (pas de renouvellement ni d'expiration : [#165](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/165)), politiques de voyage (seuil d'approbation uniquement : [#169](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/169)), subventions ([#154](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/154)), API publique (endpoint `/v1/public/ping` uniquement) |
| 🧪 Simulé | OCR des justificatifs ([#167](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/167)), SMS ([#168](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/168)), paiement par carte (simulé hors production, refusé en production), synchronisation des partenaires, rechargement du wallet entreprise ([#147](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/147)), reversements partenaires (statut manuel, sans virement) |
| ❌ Absent | Réservation réelle de vols, hôtels et trains (catalogues saisis en base, pas de GDS), remboursements automatiques KkiaPay / FedaPay, PDF de la carte de membre, cartes virtuelles (en étude : [#172](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/172)) |

### Qualité

- **Backend** : 45 suites et 920 tests de routes passent (Prisma mocké), typecheck OK. Pas encore de tests d'intégration sur une vraie base ([#170](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/170)).
- **Frontend** : typecheck OK. Le lint renvoie 14 erreurs, ce qui fait échouer la CI ([#160](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/160)).
- **CI/CD** : workflows CI et Deploy rouges sur `main` depuis le 23/09/2026 ([#160](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/160), [#158](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/158)).

### Priorités

Les issues sont étiquetées `priorité: P0` (argent ou sécurité, à corriger avant toute mise en production), `priorité: P1` (fonctionnel majeur) et `priorité: P2` (qualité et dette). L'ordre de traitement conseillé est dans [#173](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/173).

## Stack technique

| Couche | Techno |
|---|---|
| Backend | Node.js, Express 5, TypeScript, Prisma ORM |
| Base de données | PostgreSQL |
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| Style | TailwindCSS v4 |
| Auth | JWT en cookies HTTP-only (access + refresh) |
| Validation | Zod (backend), react-hook-form + Zod (frontend) |
| Uploads | Cloudinary |
| Emails | Resend |
| Paiements | KkiaPay, FedaPay (Mobile Money & carte, Afrique de l'Ouest) |
| i18n | next-intl (FR/EN) |
| Tests | Jest + Supertest (backend), Playwright (E2E, `e2e/`) |
| Runtime | Node.js 22 |

## Architecture

Le repo est un monorepo à deux applications :

```
├── backend/     # API Express (voir backend/API_DOCUMENTATION.md)
└── frontend/    # Application Next.js
```

### Backend — `backend/src/modules/`

Chaque module suit le pattern **application / infrastructure / interfaces** :
- `application/` — logique métier (service)
- `infrastructure/` — accès données (repository, Prisma)
- `interfaces/` — HTTP (controller, routes, validators Zod)

Modules principaux : `auth`, `organization`, `user`, `employee(s)`, `benefits`, `catalog`, `travels`, `travel-policies`, `group-travel`, `travel-rewards`, `billing`, `wallet`, `cashback`, `orders`, `bookings`, `commissions`, `partners`, `partner-portal`, `messaging`, `communication`, `events`, `event-photos`, `family-members`, `tickets`, `faq`, `subsidy-rules`, `notification`, `reporting`, `api-developer`, `country-config`, `plan-config`, `ocr`, `flights`, `hotels`, `car-rentals`, `trains`, `search`, `contact`, `settings`, `audit-log`, `integrations`.

### Frontend — `frontend/src/app/`

Organisé en groupes de routes Next.js (App Router) par espace :
- `(auth)/` — login, register, mot de passe oublié, activation de compte
- `(company-space)/companies/` — espace entreprise (ADMIN/MANAGER/RH/FINANCE)
- `(employes-space)/employes/` — espace employé personnel
- `(super-admin-space)/admin/` — dashboard Super Admin Waxeho
- `(partner-portal)/partner-portal/` — espace partenaire/marchand
- `(infos-pages-space)/infos/` — pages publiques vitrine (accueil, tarifs, à propos, contact…)

Services HTTP dans `src/services/` (par espace) consomment l'API via une instance Axios (`lib/api.ts`) avec `withCredentials: true` et rafraîchissement automatique du token sur 401.

## Démarrage rapide

### Prérequis

- **Node.js 22** (Prisma 7.9 exige Node ≥ 20.19 : `npm ci` échoue avec une version plus ancienne, voir [#161](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/161))
- npm 10+
- PostgreSQL 15+ (ou Docker)

### Option A — Docker (développement local)

```bash
cp backend/.env.example backend/.env   # puis renseigner les secrets
docker compose up --build
```

Démarre `postgres`, `backend` (port 5000) et `frontend` (port 3000).

> La production ne passe pas par ce docker-compose : elle utilise Render (backend) + Vercel (frontend). Voir [DEPLOYMENT.md](DEPLOYMENT.md).

### Option B — Manuel

**Backend**

```bash
cd backend
npm install
cp .env.example .env       # renseigner les variables (voir plus bas)
npx prisma migrate dev
npx prisma generate
npm run dev                 # http://localhost:5000
```

**Frontend**

```bash
cd frontend
npm install
npm run dev                 # http://localhost:3000
```

Le frontend attend `NEXT_PUBLIC_API_URL` (ex. `http://localhost:5000/api`).

## Variables d'environnement

Le détail complet et commenté est dans [backend/.env.example](backend/.env.example). Principales catégories :

- **Serveur** : `NODE_ENV`, `PORT`, `DATABASE_URL`
- **Auth** : `JWT_SECRET` (signe access + refresh tokens, identique frontend/backend), `SESSION_COOKIE_SECRET`
- **CORS** : `FRONTEND_URL`
- **Chiffrement** : `ENCRYPTION_KEY` (AES-256-GCM, clés API partenaires), `TICKET_SECRET` (HMAC-SHA256, QR tickets)
- **Uploads** : `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- **Vols** : `AMADEUS_API_KEY`, `AMADEUS_API_SECRET`, `AMADEUS_BASE_URL` (fallback si intégration non configurée en BDD)
- **Email** : `RESEND_API_KEY`, `EMAIL_FROM`, `MAIL_FROM_NAME`, `SUPPORT_EMAIL`, `SUPER_ADMIN_NOTIFICATION_EMAIL`
- **Paiements** : `KKIAPAY_PUBLIC_KEY` / `KKIAPAY_PRIVATE_KEY` / `KKIAPAY_SECRET_KEY`, `FEDAPAY_SECRET_KEY`, `FEDAPAY_WEBHOOK_TOKEN`, `BACKEND_URL` (callbacks webhook)
- **OCR** (notes de frais) : `OCR_PROVIDER`, `OCR_API_KEY`, `MINDEE_DOCUMENT_TYPE`. Prévues mais **pas encore lues par le code**, l'extraction est simulée ([#167](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/167)).
- **SMS** : `SMS_PROVIDER`, `SMS_API_KEY`, `SMS_FROM`. Service encore à l'état de stub ([#168](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/168)).
- **Rate limiting** : `RATELIMIT_MAX` (plafond global, 100 par défaut sur 15 min ; à revoir, voir [#148](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/148))

Variables vérifiées au démarrage (le serveur s'arrête si l'une manque) : `DATABASE_URL`, `JWT_SECRET`, `TICKET_SECRET`, `ENCRYPTION_KEY`. En production, les clés de paiement (`KKIAPAY_SECRET_KEY`, `FEDAPAY_SECRET_KEY`, `FEDAPAY_WEBHOOK_TOKEN`) et `BACKEND_URL` sont indispensables même si elles ne sont pas encore contrôlées au démarrage ([#159](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/159)).

Côté frontend : `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_APP_NAME`, `NEXT_PUBLIC_KKIAPAY_PUBLIC_KEY`, `JWT_SECRET` (même valeur que le backend, utilisée par le middleware Next.js).

⚠️ Ne jamais committer `.env`.

## Scripts utiles

**Backend** (`backend/`)

```bash
npm run dev              # serveur dev avec rechargement
npm run build            # compilation TypeScript
npm run prisma:migrate   # nouvelle migration + application
npm run prisma:deploy    # applique les migrations (prod)
npm run prisma:studio    # GUI base de données
npm run prisma:seed      # seed initial
npm run db:reset         # reset complet de la BDD
npm test                 # tests Jest
```

**Tests E2E** (racine du dépôt, voir [docs/E2E_TESTING.md](docs/E2E_TESTING.md))

```bash
npm install
npm run test:e2e         # Playwright
npm run test:e2e:ui      # mode interactif
```

**Frontend** (`frontend/`)

```bash
npm run dev     # serveur dev Next.js
npm run build   # build production
npm run start   # lancer le build
npm run lint    # ESLint
```

## Rôles & accès

Hiérarchie RBAC : `SUPER_ADMIN` / `PLATFORM_MANAGER` (équipe Waxeho, `isHost=true`) → `ADMIN` → `MANAGER` → `RH` / `FINANCE` → `EMPLOYE`, avec deux rôles isolés côté marketplace : `PARTNER_ADMIN` → `PARTNER_STAFF` (authentification et cookies séparés).

| Rôle | Espace | Exemples de droits |
|---|---|---|
| `SUPER_ADMIN` | `admin/` | Organisations, partenaires, plans, commissions, logs |
| `PLATFORM_MANAGER` | `admin/` | Service client, catalogue voyage, remboursements |
| `ADMIN` | `companies/` | Paramètres de l'organisation, utilisateurs, facturation, wallet |
| `MANAGER` | `companies/` | Approbations de voyages et de notes de frais |
| `RH` / `FINANCE` | `companies/` | Avantages, budgets, remboursements, allocations |
| `EMPLOYE` | `employes/` | Catalogue, réservations, wallet, notes de frais |
| `PARTNER_ADMIN` / `PARTNER_STAFF` | `partner-portal/` | Offres, disponibilités, réservations, finances |

> Le rôle est lu depuis le JWT : un changement de rôle n'est effectif qu'à la reconnexion, ou au bout de 24 h au plus ([#150](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/150)).

## Paiements

Deux passerelles adaptées au marché africain (Mobile Money + carte) :

- **KkiaPay** — widget frontend, vérification serveur systématique de la transaction avant activation d'un abonnement.
- **FedaPay** — création de transaction backend, redirection checkout, activation via webhook signé (`x-fedapay-webhook-token`).

Les routes webhook sont publiques et déclarées avant le middleware d'authentification. Détails des flows dans `backend/API_DOCUMENTATION.md`.

| Webhook | Route |
|---|---|
| Abonnement KkiaPay | `POST /api/billing/webhook/kkiapay` |
| Abonnement FedaPay | `POST /api/billing/webhook/fedapay` |
| Commande KkiaPay | `POST /api/orders/webhook/kkiapay` |
| Commande FedaPay | `POST /api/orders/webhook/fedapay` |

Points d'attention connus :

- La vérification des webhooks n'est pas encore alignée sur le format officiel des passerelles. Le webhook FedaPay d'abonnement accepte toute requête si `FEDAPAY_WEBHOOK_TOKEN` n'est pas défini ([#142](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/142), [#145](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/145)).
- Le **paiement par carte** n'est pas disponible : simulé hors production, refusé en production. Les réservations n'acceptent que le wallet.
- Les **remboursements** KkiaPay / FedaPay sont manuels, seuls les paiements wallet sont remboursés automatiquement.
- Le wallet (employé et entreprise) est un ledger en écritures, dont le solde est la somme des entrées. Les débits concurrents ne sont pas encore verrouillés ([#144](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/144)).

## Documentation complémentaire

| Fichier | Contenu |
|---|---|
| [backend/API_DOCUMENTATION.md](backend/API_DOCUMENTATION.md) | Référence complète des endpoints API |
| [docs/API_DEVELOPER.md](docs/API_DEVELOPER.md) | Guide d'intégration tierce (clé API, webhooks, signature HMAC) |
| [backend/README.md](backend/README.md) | Setup Prisma/backend détaillé |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Configuration production (Render + Vercel), variables, correctifs cross-origin |
| [docs/ARCHITECTURE_SECURITY.md](docs/ARCHITECTURE_SECURITY.md) | Correctifs de sécurité et d'architecture de l'espace employé |
| [docs/E2E_TESTING.md](docs/E2E_TESTING.md) | Suite de tests E2E Playwright |
| [DIAGNOSIS.md](DIAGNOSIS.md) / [FIXED.md](FIXED.md) | Notes de diagnostic du problème JWT cross-domain de septembre 2026 (à archiver : [#163](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/163)) |

> Les spécifications fonctionnelles V3 et le cahier des charges (business model) ne sont pas encore versionnés dans le dépôt.

## Déploiement

- **Backend** : Render (voir `backend/render.yaml`)
- **Frontend** : Vercel, avec un rewrite `/api/*` vers le backend Render pour que les cookies HTTP-only fonctionnent en cross-origin
- **CI/CD** : `.github/workflows/`

Voir [DEPLOYMENT.md](DEPLOYMENT.md) pour la checklist complète de mise en production (secrets, cookies cross-origin, JWT partagé).

> ⚠️ **Points ouverts** :
> - `backend/render.yaml` référence encore l'image `ghcr.io/thierry-tchonkloe/...` alors que le workflow pousse vers `ghcr.io/waxeho-projects/...` ([#158](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/158)).
> - Le service web et la base PostgreSQL Render sont en plan gratuit (mise en veille, expiration de la base) : à passer sur un plan payant avant tout client réel ([#159](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/159)).
> - Les jobs planifiés (rappels d'événements et de voyages) tournent en `setInterval` dans le processus web ([#164](https://github.com/WAXEHO-PROJECTS/AfrikCSE-AfrikVoyage/issues/164)).

## Contribuer

1. Partir d'une issue existante (ou en créer une), en respectant les labels de priorité `priorité: P0/P1/P2`.
2. Créer une branche depuis `dev` : `fix/<n>-slug`, `feat/<n>-slug`, `docs/<n>-slug`, `chore/<n>-slug`…
3. Faire des commits petits et atomiques au format conventional commits (`fix: …`, `feat: …`), en français, avec `Refs #n`.
4. Ouvrir une PR vers `dev` avec `Closes #n`, en décrivant le problème, le correctif et les vérifications effectuées.
5. La CI (lint, tests, build, Docker) doit être verte avant le merge. Le passage en production se fait par une PR `dev` → `main`.
6. Chaque correctif d'un bug P0 ou P1 doit être accompagné d'un test qui échouait avant le correctif.
