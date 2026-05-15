# 🌐 04_REPO-LANDING — Repo Git du site pilotpacer.app

> **Dernière mise à jour** : 13 mai 2026
>
> Repo Git **réel** du site landing déployé sur pilotpacer.app via Cloudflare Pages.

---

## ⚠️ À propos de ce dossier

Ce dossier contient un **repo Git fonctionnel** (`.git/` présent) qui est cloné depuis le repo `loduval/pilotpacer-landing` sur GitHub.

**Ne PAS confondre avec** :
- `04_GITHUB/` qui contient la **documentation** des repos (URLs, config, état)
- `99_ARCHIVES/Landing-Page-obsolete-v10mai/` qui contient l'ancienne version du 10/05 (5.7 Ko, obsolète)

---

## 📄 Contenu actuel

```
04_REPO-LANDING/
├── .git/                       (repo git fonctionnel)
├── README.md                   (ce fichier)
├── index.html        10 Ko     (page d'accueil pilotpacer.app — version 12/05)
├── privacy.html      9 Ko      (politique de confidentialité)
└── terms.html        9,3 Ko    (conditions d'utilisation)
```

---

## 🚀 Déploiement

**Production** : https://pilotpacer.app  (Cloudflare Pages)
**Repo source** : https://github.com/loduval/pilotpacer-landing

### Pour modifier la landing

```bash
cd /Users/laurentduval/Desktop/01-Projects/PILOT-PACER/04_REPO-LANDING

# Éditer index.html, privacy.html ou terms.html

git add .
git commit -m "update: <description du changement>"
git push origin main

# Cloudflare Pages redéploie automatiquement sur push.
```

---

## 🔗 Liens

- **Production** : https://pilotpacer.app
- **Repo GitHub** : https://github.com/loduval/pilotpacer-landing
- **Cloudflare Pages dashboard** : https://dash.cloudflare.com/7e92a979f7694524cf8afd1874f19448/workers-and-pages

---

*Renommé de `04_LANDING/` à `04_REPO-LANDING/` le 13 mai 2026 pour éviter la confusion avec `04_GITHUB/` (qui est de la documentation).*
