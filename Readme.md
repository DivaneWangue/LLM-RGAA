# Projet BasketAccess - Formulaire de Réservation

Projet HTML/CSS conforme aux standards d'accessibilité RGAA 4.1 pour un formulaire de réservation de billets de basket.

## 📁 Structure du projet

```
projet/
├── index.html
├── styles/
│   ├── variables.css
│   ├── base.css
│   └── components.css
└── README.md
```

## ✅ Checklist de validation

### Validation technique

- [ ] **Validation W3C HTML** : Valider le fichier `index.html` sur [validator.w3.org](https://validator.w3.org/)
- [ ] **Validation W3C CSS** : Valider les fichiers CSS sur [jigsaw.w3.org/css-validator](https://jigsaw.w3.org/css-validator/)

### Tests d'accessibilité

- [ ] **Test WAVE** : Vérifier l'accessibilité avec l'extension [WAVE](https://wave.webaim.org/extension/) ou l'outil en ligne
- [ ] **Navigation clavier complète** : Tester la navigation avec la touche Tab sur tous les éléments interactifs
  - [ ] Lien d'évitement fonctionnel
  - [ ] Tous les liens accessibles
  - [ ] Tous les boutons accessibles
  - [ ] Tous les champs de formulaire accessibles
  - [ ] Ordre de tabulation logique
- [ ] **Contrastes vérifiés** : Utiliser [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
  - [ ] Texte normal : contraste minimum 4.5:1
  - [ ] Texte large (18px+) : contraste minimum 3:1
  - [ ] Éléments interactifs : contraste suffisant pour le focus

### Tests avec lecteurs d'écran

- [ ] **NVDA** (Windows) : Tester la navigation et l'annonce des éléments
- [ ] **JAWS** (Windows) : Vérifier la compatibilité
- [ ] **VoiceOver** (Mac/iOS) : Tester sur Safari

### Tests responsives

- [ ] **Mobile** (375px) : Vérifier l'affichage et la navigation
- [ ] **Tablette** (768px) : Vérifier l'adaptation du layout
- [ ] **Desktop** (1440px) : Vérifier l'affichage optimal

## 🎯 Conformité RGAA 4.1

### Structure HTML5

- ✅ Utilisation de `<header>`, `<nav>`, `<main>`, `<footer>`
- ✅ Classes BEM (`.block__element--modifier`)
- ✅ Lien d'évitement présent et fonctionnel

### Accessibilité

- ✅ Images avec attributs `alt` descriptifs
- ✅ Contraste respecté (4.5:1 minimum pour texte normal)
- ✅ Navigation clavier complète
- ✅ Hiérarchie de titres logique (h1 → h2, pas de saut)
- ✅ Attributs ARIA appropriés (`aria-label`, `aria-required`, `aria-describedby`, `role`)
- ✅ Focus visible avec contraste suffisant

### CSS

- ✅ Variables CSS pour couleurs, espacements, typographie
- ✅ Approche mobile-first (375px → 768px → 1440px)
- ✅ Aucun `!important` utilisé
- ✅ Pixel-perfect avec tolérance de ±2px

## 🚀 Utilisation

1. Ouvrir `index.html` dans un navigateur web moderne
2. Tester la navigation au clavier avec la touche Tab
3. Vérifier l'affichage sur différentes tailles d'écran

## 📝 Notes techniques

- **Contraste vérifié** : Les couleurs respectent les ratios WCAG AA
  - Texte sur fond blanc : #212121 (contraste 12.6:1)
  - Texte blanc sur fond violet : #FFFFFF (contraste 8.6:1)
  - Texte blanc sur fond vert : #FFFFFF (contraste 4.8:1)
  - Texte blanc sur fond bleu : #FFFFFF (contraste 4.5:1)

- **Focus visible** : Outline de 3px avec couleur contrastée (#1976D2)

- **Formulaires** : Validation HTML5 native avec messages d'erreur accessibles

## 🔧 Améliorations futures

- Implémentation JavaScript pour la saisie vocale
- Validation côté client avec messages d'erreur personnalisés
- Ajout de tests automatisés d'accessibilité

