# VKT Item Pin

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | [Deutsch](README_de.md) | [日本語](README_ja.md) | Français

Une extension de navigateur pour la recherche shopping : capturez des fiches produits d'un simple survol. Titre, prix, lien, modèle, site et date sont enregistrés dans une bibliothèque locale, avec suivi automatique de l'historique des prix.

> Chrome / Edge / Firefox · Manifest V3 · Autorisations minimales · Aucun tracking · 100 % local

---

## Pourquoi VKT Item Pin ?

Comparer des produits entre sites marchands, c'est souvent des dizaines d'onglets ouverts et du copier-coller dans un tableur. VKT Item Pin vous permet de survoler un produit, de cliquer sur **Pin** et de construire une bibliothèque suivie dans le temps, directement dans votre navigateur.

| Avantage | Détail |
|----------|--------|
| 🎯 **Capture au survol** | Survolez un produit et cliquez sur Pin — titre, prix, lien, modèle, site et date extraits automatiquement |
| 🔁 **Prix relevé automatiquement** | Rouvrez une fiche produit déjà épinglée : le prix est enregistré sans second clic |
| 🔔 **Alerte de prix locale (Pro)** | Fixez un prix cible par produit : la première visite qui l'atteint ou passe en dessous déclenche une notification système, sans serveur ni e-mail |
| 📈 **Historique des prix** | Chaque capture, manuelle ou automatique, ajoute un point et construit le graphique de tendance |
| 🛒 **24 sites préconfigurés** | Sélecteurs ajustés pour Amazon, eBay, Etsy, Walmart, AliExpress, Temu et plus — plus un moteur universel (JSON-LD / OG / sélecteurs génériques) pour toutes les autres boutiques |
| 🏷 **Notes et étiquettes** | Notez la raison (« attendre le Black Friday ») et classez avec jusqu'à 10 étiquettes par produit, toutes cherchables |
| 🖼️ **Vignettes** | L'image du produit est enregistrée avec chaque fiche |
| 🔒 **Confidentialité d'abord** | Toutes les données restent dans votre navigateur via `storage.local`. Rien n'est envoyé en ligne |

---

## Fonctionnalités

### 🆓 Gratuit

| Fonctionnalité | Description |
|----------------|-------------|
| 🎯 **Capture en un clic** | Épinglez n'importe quel produit, sur une fiche produit ou dans une grille de résultats |
| 📋 **Aperçu et sélection** | Modifiez les champs avant d'enregistrer ; le mode « Choisir » remplit un champ en cliquant sur un élément de la page |
| 🔁 **Historique automatique** | Rouvrir un produit épinglé relève le prix en arrière-plan : un point par jour maximum |
| 📈 **Historique des prix** | Recaptures illimitées sur les produits suivis, avec graphique de tendance par article |
| 🏷 **Notes et étiquettes** | Une note libre et jusqu'à 10 étiquettes par produit ; servent à la recherche, aux filtres et à l'export |
| 🔍 **Filtres et tri** | Filtrez par site ou étiquette, triez par dernière activité, plus forte baisse ou prix |
| 📊 **Statistiques** | Bandeau récapitulatif : nombre de baisses sur 30 jours |
| 🧭 **Comparer ailleurs** | Un clic pour rechercher le même titre sur Google Shopping, eBay ou Amazon |
| ✏️ **Modifier les fiches** | Corrigez titres et modèles, corrigez ou supprimez les points de prix erronés, modifiez notes et étiquettes (le prix cible est Pro) |
| 💾 **Sauvegarde JSON** | Exportez / importez une sauvegarde complète de votre bibliothèque (hors ligne), notes, étiquettes et prix cible inclus |
| 📤 **Export CSV** | Format long (une ligne par point de prix, avec BOM, compatible Excel) incluant notes, étiquettes et prix cible |
| 🧮 **Moniteur de stockage** | Affiche l'utilisation réelle et alerte avant saturation |
| 🌍 **6 langues** | Anglais, chinois, japonais, espagnol, allemand, français |

### ⭐ Pro (licence requise)

| Fonctionnalité | Description |
|----------------|-------------|
| 🔔 **Alerte de prix cible** | Fixez un prix cible par produit ; la première visite qui l'atteint affiche une notification système (100 % locale, avec interrupteur dans le tableau de bord) |
| ♾️ **Produits illimités** | Le plan gratuit couvre 10 produits ; Pro supprime la limite (les recaptures ne comptent jamais) |
| 🔍 **Filtres avancés** | Filtrez par période et fourchette de prix (les filtres par site et étiquette sont gratuits) |
| 📊 **Comparaison multi-produits** | Superposez l'historique de prix de 6 produits dans un même graphique |

---

## Sites pris en charge

**Préréglages manuels (24) :** Amazon (toutes marketplaces), eBay, Etsy, Walmart, Target, AliExpress, Temu, Best Buy, Home Depot, Lowe's, Newegg, Wayfair, Mercari, Shopee, Lazada, Rakuten, SHEIN, Alibaba.com / 1688, DHgate, TikTok Shop, bol.com, Allegro, Otto.de, Cdiscount…

**Tout le reste** (Shopify / WooCommerce / boutiques indépendantes) est couvert par le moteur universel : données structurées JSON-LD → balises Open Graph → sélecteurs génériques → expressions régulières → mode de sélection manuelle.

---

## Navigateurs pris en charge

| Navigateur | Statut |
|------------|--------|
| Google Chrome | ✅ Entièrement pris en charge |
| Microsoft Edge | ✅ Entièrement pris en charge |
| Mozilla Firefox | ✅ Entièrement pris en charge |
| Autres navigateurs Chromium | ✅ Devrait fonctionner |

> **Note Firefox :** la capture au survol, l’aperçu, le suivi automatique des prix, les alertes de prix cible, l’historique des prix, les notes et étiquettes, la bibliothèque et la sauvegarde JSON se comportent de la même façon sur les trois navigateurs. Chrome, Edge et Firefox utilisent la même interface en **popup de la barre d’outils** ; seule l’implémentation en arrière-plan diffère (service worker sur Chromium, page d’événements sur Firefox). Firefox demande `activeTab`, `scripting`, `storage`, `notifications`, `<all_urls>` et `https://api.annmax1983.com/*` (validation de licence Pro facultative) : exactement le même ensemble que Chrome et Edge.

---

## Installation

| Store | Lien |
|---|---|
| Chrome Web Store | [Installer dans Chrome](https://chromewebstore.google.com/detail/ijimihnecmjmgllhibaljdocbkhfmjca) |
| Microsoft Edge Add-ons | [Installer dans Edge](https://microsoftedge.microsoft.com/addons/detail/ahgadlbdecpnpbjiajmaepekmehccpgh) |
| Modules complémentaires Firefox (AMO) | [Installer pour Firefox](https://addons.mozilla.org/firefox/addon/vkt-item-pin/) |

> Installez uniquement depuis les boutiques officielles ci-dessus — évitez les sites de téléchargement tiers.

---

## Utilisation

### Capturer un produit

1. Survolez un produit (fiche produit **ou** grille de résultats) — le bouton 📌 apparaît
2. Cliquez : un panneau latéral s'ouvre avec le titre, le prix, le lien, le modèle, le site et la date extraits
3. Corrigez ce qu'il faut, utilisez **Choisir** pour compléter un champ manquant, puis cliquez sur **Enregistrer**

### Suivre les prix

- Rouvrez simplement une fiche déjà enregistrée : le prix est relevé automatiquement, un point par jour maximum (le plan gratuit permet d'enregistrer jusqu'à 10 produits ; relever à nouveau le prix d'un produit déjà enregistré n'ajoute aucun enregistrement et ne consomme aucune place supplémentaire)
- Définissez un **prix cible** (Pro) dans le tableau de bord : quand une visite amène le prix à ce niveau ou en dessous, une notification système s'affiche, une seule fois par franchissement et sans répétition
- Ouvrez le tableau de bord pour le graphique de tendance et le bilan des baisses sur 30 jours, ou utilisez **Comparer** (Pro) pour superposer plusieurs produits
- Utilisez **note** et **étiquettes** pour garder en tête pourquoi le produit vaut l'attente

### Sauvegarde

- Le pied du tableau de bord propose **Sauvegarde JSON** / **Importer** — recommandé régulièrement, car les données ne vivent que dans votre navigateur

---

## Confidentialité

- `storage` — Enregistre votre bibliothèque localement. Aucun contenu de page ne quitte votre navigateur.
- `scripting` + `activeTab` — Injectent le bouton Pin / extraient les champs uniquement pendant votre interaction.
- `notifications` — Utilisée uniquement pour les alertes locales de prix cible (Pro) ; rien n'est envoyé nulle part.
- `<all_urls>` — Permet de fonctionner sur tous les sites marchands. Ne lit ni n'envoie jamais de contenu en arrière-plan.
- Aucun tracking, aucune analytics. Les requêtes réseau se limitent à l'activation/validation de la licence Pro et aux vignettes de produits, chargées directement depuis le site d'origine.

---

## Avis sur le code source

> ⚠️ **Ce dépôt sert uniquement à la présentation du projet — le code source complet n'y est pas publié.** Il ne contient que la documentation d'utilisation, les notes de version et les informations d'assistance de l'extension.

> 📥 **Téléchargement et installation uniquement depuis les boutiques officielles :** Chrome Web Store · Microsoft Edge Add-ons · Modules complémentaires Firefox (AMO). Aucun installateur hors ligne n'est distribué ici.

---

## Licence

Copyright © 2026 VKT Item Pin. Tous droits réservés.

Ce logiciel est propriétaire et à code fermé. Sans autorisation écrite préalable de l'auteur, la décompilation, l'ingénierie inverse, le crackage, la modification, le reconditionnement, la redistribution ou la revente du logiciel (en tout ou en partie) sont strictement interdites.

---

## ❤️ Soutenir

Si VKT Item Pin vous est utile, pensez à soutenir le projet !

**[👉 Obtenir une clé de licence](https://annmax1983.com/checkout?plugin=itempin)** · [GitHub](https://github.com/annmax1983/ItemPin) · [Site officiel](https://www.annmax1983.com/extensions/itempin)

---

## Liens

- **☕ Soutenir le projet (Ko-fi):** https://ko-fi.com/annmax?ref=vkt-item-pin
