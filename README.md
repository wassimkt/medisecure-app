# Medisecure

Application web de gestion médicale et de réservation de rendez-vous en ligne, développée avec **Symfony 6.4**, **PHP 8.1+**, **Doctrine ORM**, **MySQL**, **Twig** et **Bootstrap 5** (**LiveDoc** pour l'espace public/patient et **Tabler 1.8.5** local pour l'administration).

---

## Fonctionnalités

### Espace public & patient (LiveDoc)
- Page d'accueil dynamique (spécialités, aperçu des services, compteurs, appel à l'action).
- Catalogue des services médicaux avec recherche et filtre par spécialité.
- Réservation de rendez-vous sur créneaux disponibles.
- Consultation et annulation sécurisée des rendez-vous (`POST` + CSRF + confirmation).
- Gestion du compte patient (modification d'adresse e-mail sécurisée par confirmation du mot de passe actuel).
- Inscription et connexion sécurisées.

### Espace administrateur (Tabler 1.8.5)
- Tableau de bord avec statistiques et suivi des patients.
- Gestion CRUD complète : **Spécialités**, **Services** (avec upload d'image sécurisé), **Créneaux** (détection de chevauchement), **Rendez-vous** (filtres et statuts).
- Toutes les suppressions se font via `POST`, jeton CSRF dédié et confirmation utilisateur.

---

## Stack technique

- **Backend** : Symfony 6.4, PHP 8.1+, Doctrine ORM, MySQL 8
- **Frontend** : Twig, Bootstrap 5, LiveDoc (public/patient), Tabler `1.8.5` local (admin), JavaScript vanilla sécurisé (`public/js/medisecure-security.js`)
- **Tests** : PHPUnit 9.6 (`tests/Controller`, `tests/Entity`, `tests/Security`)

---

## Installation (Laragon / local)

1. **Cloner le dépôt** :
   ```bash
   git clone https://github.com/wassimkt/medisecure-app.git
   cd medisecure-app
   ```

2. **Installer les dépendances PHP** :
   ```bash
   composer install
   ```

3. **Configurer l'environnement** :
   Copier `.env.example` vers `.env` et renseigner `APP_SECRET` et `DATABASE_URL`.
   ```bash
   cp .env.example .env
   ```

4. **Créer la base de données et exécuter les migrations** :
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

5. **Vider le cache** :
   ```bash
   php bin/console cache:clear
   ```

6. **Lancer le serveur local** :
   - Via **Laragon** : pointer le Virtual Host vers `public/`.
   - Ou via PHP intégré :
     ```bash
     php -S 127.0.0.1:8000 -t public
     ```

---

## Sécurité mise en place

- **Protection XSS** : échappement automatique Twig sur l'ensemble des 36 templates, aucun `|raw`, aucun script ou gestionnaire d'événements inline (`on*=`), aucun style inline, aucun sink JS dangereux (`innerHTML`, `eval`, `document.write`).
- **Protection CSRF** : activée sur la connexion, la déconnexion (`POST`), l'annulation de rendez-vous et toutes les opérations CRUD/suppressions administrateur.
- **Content Security Policy (CSP)** :
  - En-tête bloquant avec `script-src 'self'` (aucun `'unsafe-inline'`, aucun CDN JS externe).
  - En-tête `Content-Security-Policy-Report-Only` pour préparer le retrait de `'unsafe-inline'` sur `style-src`.
- **En-têtes HTTP de sécurité** : `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`, `HSTS` en HTTPS, et `Cache-Control: no-store, private` sur les routes sensibles.
- **Upload d'images sécurisé** : vérification MIME réelle, `getimagesize()`, extension blanche (`jpg`, `jpeg`, `png`, `webp`), taille max `2 Mo`, dimensions max `4096x4096`, nommage aléatoire hexadécimal et blocage du path traversal.
- **Contrôle d'accès (RBAC)** : `ROLE_ADMIN` pour `/admin/**`, `ROLE_USER` pour l'espace patient.
- **Compte utilisateur** : confirmation du mot de passe actuel obligatoire pour modifier l'adresse e-mail.
- **Validation des données** : contraintes Doctrine/Symfony (`html5` email mode, longueurs maximales, valeurs positives) + contraintes HTML5 côté client.

---

## Tests & vérifications

```bash
php bin/console lint:twig templates
php bin/console lint:yaml config
php bin/console lint:container
php bin/phpunit
```

Derniers résultats :
- `lint:twig` : **36 / 36 OK**
- `lint:yaml` : **21 / 21 OK**
- `lint:container` : **OK**
- `phpunit` : **27 / 27 tests OK (93 assertions)**

---

## Recommandation production

Installer `symfony/rate-limiter` pour activer `login_throttling` sur le firewall `main` dans `config/packages/security.yaml` :

```bash
composer require symfony/rate-limiter
```
