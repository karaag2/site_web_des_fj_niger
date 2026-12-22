# Les Fabricants de Joie du Niger

Site de l'ONG Les Fabricants de Joie du Niger : une page d'accueil narrative animée, un blog et un espace d'administration pour publier les articles.

**En ligne :** https://fj-niger.vercel.app

![Page d'accueil](portfolio-screenshots/01-home-hero.png)

| Blog | Article |
|---|---|
| ![Liste des articles](portfolio-screenshots/03-blog-overview.png) | ![Page d'un article](portfolio-screenshots/10-article-detail.png) |

## Ce que fait le site

- **Accueil :** récit au défilement avec GSAP et Lenis (manifeste, histoire, programmes, témoignages).
- **Blog :** catégories, étiquettes, recherche, pagination, articles mis en avant et compteur de vues.
- **Administration :** éditeur riche TipTap, brouillons, publication, téléversement d'images.
- **Comptes :** connexion par e-mail avec Better Auth. L'administration est réservée aux rôles `admin` et `superadmin`.
- **Contact :** formulaire validé côté serveur, avec champ piège contre les robots. L'envoi par e-mail reste à brancher.

## Stack

| Domaine | Technologies |
|---|---|
| Interface | Next.js 16 (App Router), React 19, Tailwind CSS 4, GSAP, Lenis, Framer Motion |
| Contenu | TipTap |
| Données | Prisma 7, SQLite en local, Turso (libSQL) en ligne |
| Images | Cloudflare R2, avec repli sur le disque en local |
| Comptes | Better Auth |
| Hébergement | Vercel |

## Architecture

```text
src/
  app/              pages (accueil, blog, contact, connexion, admin) et routes API
  components/       sections de l'accueil, blog, administration
  services/         règles métier et accès aux données
  lib/              base de données, authentification, stockage R2
prisma/             schéma et données de démonstration
```

Les routes API ne parlent jamais à la base directement. Elles gèrent le HTTP (session, paramètres, codes de réponse) et délèguent aux fichiers de `services/`, que les composants serveur appellent aussi. Le détail des points d'entrée est dans [API_DOCUMENTATION.md](API_DOCUMENTATION.md).

## Lancer en local

Prérequis : Node.js 20.19 ou plus récent.

```bash
git clone https://github.com/karaag2/site_web_des_fj_niger.git
cd site_web_des_fj_niger
npm install
```

Créer un fichier `.env` :

```bash
DATABASE_URL="file:./prisma/dev.db"
BETTER_AUTH_SECRET=""      # chaîne aléatoire longue
BETTER_AUTH_URL="http://localhost:3000"
NEXT_PUBLIC_BETTER_AUTH_URL="http://localhost:3000"

# Facultatif : base Turso
TURSO_AUTH_TOKEN=""

# Facultatif : stockage des images. Sans ces valeurs, les fichiers vont dans public/uploads
R2_ACCOUNT_ID=""
R2_ACCESS_KEY_ID=""
R2_SECRET_ACCESS_KEY=""
R2_BUCKET_NAME=""
R2_PUBLIC_URL=""
```

Puis :

```bash
npx prisma generate
npx prisma db push
npm run dev
```

Le site répond sur http://localhost:3000.

## Statut

En ligne. Site réalisé pour les FJ Niger, en partie bénévole.
