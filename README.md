# 🏍️ BulletRide

Bullet journal pour tracker chaque jour où tu as fait de la moto.

**En ligne :** https://christophem59.github.io/BulletRide-app/ (installable en PWA, fonctionne hors-ligne)

Vue **grille annuelle** (toute l'année d'un coup, une pastille par jour), colorée
par **type de sortie**. Deux thèmes **clair (papier crème)** et **sombre**, au choix.

## Utilisation

- **Tap sur un jour** → ouvre une modale pour choisir le type de sortie (ou « Aucune »),
  saisir **km**, **temps de route** et une **note** facultative.
- **🏍️ J'ai roulé aujourd'hui** → raccourci vers la saisie du jour.
- **Tap sur le titre d'un mois** → **vue mensuelle détaillée** (récap du mois,
  grand calendrier, liste des sorties avec km / temps / note).
- **📊 Bilan** (barre d'année) → **bilan de l'année** en plein écran : jours roulés
  et % de l'année, km + moyenne, temps en selle + moyenne, meilleur(s) mois,
  répartition par catégorie et rythme mois par mois. Depuis le bilan, **« Partager
  ma carte »** génère une carte souvenir « Wrapped » (identité bordeaux/crème fixe)
  partagée via le partage natif du téléphone.
- **🎨** → personnaliser les catégories (nom, couleur, et **valeurs par défaut**
  km / temps qui pré-remplissent le jour).
- **☁️** → synchro / sauvegarde des données via un repo GitHub privé (voir plus bas).
- **‹ / ›** → changer d'année. Les jours futurs ne sont pas modifiables.
- **☀️ / 🌙** → bascule thème clair / sombre (défaut selon l'appareil, choix mémorisé).

## Technique

PWA en **vanilla JS** (aucun build). Le `localStorage` est la copie de travail
(offline-first). Installable (manifest + service worker, fonctionne hors-ligne).

**Synchro (facultative) :** un fichier privé `bulletride.json` dans un repo GitHub
choisi sert de sauvegarde + synchro multi-appareils, via l'API Contents avec un
**token personnel stocké uniquement sur l'appareil** (jamais dans le repo de code,
qui est public). Fusion sans perte jour par jour (horodatage + tombstones ;
dernier-écrit-gagne), couverte par des tests.

Modèle de données : jour = `{ cat, note, km, min, u }` (clé `"AAAA-MM-JJ"`) ;
catégorie = `{ id, label, color, defKm, defMin }`.

Fichiers :

| Fichier | Rôle |
|---|---|
| `index.html` | structure |
| `styles.css` | deux thèmes (clair / sombre) + grille |
| `app.js` | logique (rendu, saisie, catégories, stats, bilan, carte Wrapped, synchro, thème) |
| `manifest.json` / `sw.js` | PWA installable + offline (⚠️ bumper `CACHE_NAME` à chaque modif) |
| `favicon.png` / `icon-192.png` / `icon-512.png` | icônes (favicon + install PWA) |
| `titre-ink.png` / `titre-cream.png` | image de titre (bandeau), déclinée par thème |
| `moto.png` / `moto-ink.png` | moto en filigrane de fond, déclinée par thème |
| `chagrin-ink.png` / `chagrin-cream.png` | illustration d'état vide, déclinée par thème |
| `presentation.html` | page de présentation partageable (hors app) |

> À chaque modification poussée : incrémenter `APP_VERSION` (`app.js`) **et**
> `CACHE_NAME` (`sw.js`) — sinon le nouveau code n'atteint pas les téléphones.
> La version est visible dans ☁️ → « À propos ».

## Lancer en local

```bash
python3 -m http.server 4599
```

Puis ouvrir http://localhost:4599

## Backlog

Voir [BACKLOG.md](BACKLOG.md) pour les évolutions faites et à venir.
