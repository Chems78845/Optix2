# OPTIX : Phase 1 (socle)

Next.js 14 (App Router) · TypeScript · Tailwind CSS · Supabase.

## Contenu de la Phase 1

- Design system noir et blanc, navigation responsive, footer, accueil
- Comptes : inscription, connexion, déconnexion, mot de passe oublié/réinitialisation, profil
- OPTIX PLUS : activation par code (vérification 100 % côté serveur)
- Administration : tableau de bord, génération/révocation de codes, gestion des utilisateurs
- Pages À propos, FAQ, Contact, Conditions, Confidentialité
- Pages Outils, PC Builder, FPS Calculator, Logiciels, Gaming : annonce honnête « en développement » (Phase 2+)

## Mise en route

1. Créer un projet sur https://supabase.com (gratuit).
2. Dans **SQL Editor**, coller et exécuter `supabase/schema.sql`.
3. Dans **Authentication > URL Configuration**, ajouter `http://localhost:3000/auth/callback` aux Redirect URLs
   (et l'URL de production plus tard).
4. Copier `.env.example` en `.env.local` et renseigner les valeurs
   (Supabase > Project Settings > API). Générer le secret des codes : `openssl rand -hex 32`.
5. Installer et lancer :

```bash
npm install
npm run dev
```

6. Créer votre compte sur le site, puis, dans le SQL Editor, vous promouvoir administrateur :

```sql
update public.profiles set role = 'admin'
where id = (select id from auth.users where email = 'vous@exemple.fr');
```

7. Aller sur `/admin/codes`, générer un code, puis l'activer sur `/optix-plus`.

## Sécurité : ce qui est en place

- Les codes ne sont jamais stockés en clair : seule leur empreinte HMAC-SHA256 l'est (secret `CODE_HASH_SECRET`).
  Un code n'est affiché qu'une fois, à sa génération.
- Activation atomique dans PostgreSQL (`redeem_plus_code`, verrou de ligne) : existence, révocation, expiration,
  nombre d'utilisations, double usage par le même compte.
- Anti brute-force : 5 échecs maximum par compte sur 15 minutes.
- La fonction d'activation n'est exécutable que par `service_role` (jamais depuis le navigateur).
- RLS activée sur toutes les tables. Un utilisateur ne peut modifier que `username`, `display_name`, `avatar_url`
  (pas son rôle, ni son statut PLUS, ni sa suspension).
- Pages `/admin` et routes `/api/admin/*` vérifient le rôle admin côté serveur.
- Sessions par cookies gérés par Supabase SSR ; le middleware valide le jeton avec `getUser()`.
- En-têtes de sécurité (X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy).

## Limites connues de la Phase 1

- Pas de limitation de débit par IP (seulement par compte). Pour la production, ajouter une limite au niveau
  de l'hébergeur ou d'un service dédié.
- Pas de photo de profil ni de favoris, d'historique d'outils, de configurations sauvegardées (dépendent des
  modules de la Phase 2).
- Visiteurs et statistiques d'usage des outils : non affichés tant qu'aucune mesure réelle n'existe.
- Les pages légales sont des modèles à faire relire avant la mise en ligne.

## Prochaines phases proposées

- Phase 2 : PC Builder et FPS Calculator (nécessitent une source de données de composants et de benchmarks),
  outils réseau fonctionnels (débit, ping, consommation, compatibilité Win11)
- Phase 3 : logiciels, jeux gratuits (API officielles), tutoriels, favoris, notifications
- Phase 4 : application complémentaire Windows pour le diagnostic matériel (un site web ne peut pas lire
  température, SSD, etc. : il faut une application locale)
