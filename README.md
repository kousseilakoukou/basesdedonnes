# EcoPulse Insight 📊
## Frontend Design - Projet Base de Données Environnementales

![Next.js](https://img.shields.io/badge/Next.js-15.4.6-black)
![React](https://img.shields.io/badge/React-19.1.0-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.0-blue)

**Design frontend moderne** pour la visualisation des données environnementales canadiennes, développé avec React/Next.js et Tailwind CSS.

## 🎯 Vue d'ensemble du Projet

### Fonctionnalités du Design
- **📊 Interface de Tableaux de Bord** - Visualisation moderne avec graphiques interactifs
- **🔍 Page Requêtes Spécialisées** - Interface pour les analyses environnementales
- **👥 Page Équipe** - Présentation professionnelle des membres
- **🌍 Branding EcoPulse Insight** - Logo et identité visuelle

### Données Simulées
- Température par province et année
- Niveaux de pollution (CO2, PM2.5, NO2)
- Précipitations et patterns météorologiques
- Analyses comparatives 2019-2024

## 🚀 Démarrage Rapide

### Prérequis
- Node.js 18+
- npm ou yarn

### Installation
```bash
# Cloner le repository
git clone <votre-repo>
cd projet-bases-de-donnes

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) pour voir l'application.

## 🏗️ Architecture Frontend

```
┌─────────────────────────────────────────┐
│         Frontend Next.js App            │
│  ┌─────────────┬─────────────────────┐   │
│  │ Dashboard   │ Queries │   Team    │   │
│  │ Tab         │ Tab     │   Tab     │   │
│  │             │         │           │   │
│  │ • Charts    │ • Mock  │ • Members │   │
│  │ • Graphs    │   Data  │ • Skills  │   │
│  │ • Stats     │ • SQL   │ • Contact │   │
│  └─────────────┴─────────────────────┘   │
└─────────────────────────────────────────┘
```

## 💻 Technologies Utilisées

### Frontend
- **React 19** - Framework UI moderne
- **Next.js 15** - Framework React avec SSR
- **Tailwind CSS 4** - Styling utilitaire moderne
- **Recharts** - Bibliothèque de graphiques React
- **Emojis** - Icônes pour interface friendly

### Design System
- **Couleurs** - Palette blue/green/purple moderne
- **Typography** - Police Geist optimisée
- **Spacing** - Système de grille responsive
- **Components** - Composants réutilisables

## 🎨 Pages de l'Interface

### 📊 Page Tableaux de Bord
- **Graphiques en Barres** - Température par province
- **Graphiques Linéaires** - Tendances annuelles
- **Graphiques en Secteurs** - Distribution provinciale
- **Cartes de Statistiques** - Métriques clés
- **Design Cards** - Layout moderne avec ombres

### 🔍 Page Requêtes Spécialisées
- **Onglets par Catégorie** - Température, Pollution, Précipitations
- **Cartes de Résultats** - Réponses aux questions clés
- **Code SQL Simulé** - Aperçu des procédures stockées
- **Interface Interactive** - Navigation fluide

### 👥 Page Équipe
- **Profils Membres** - 4 membres avec rôles
- **Contributions Détaillées** - Liste des responsabilités
- **Compétences** - Tags des technologies
- **Statistiques Projet** - Métriques de développement
- **Logo Central** - Branding EcoPulse Insight

## 🎯 Composants Principaux

### Navigation
```jsx
// TabNavigation.js - Navigation principale
- Logo EcoPulse Insight (🌍📊)
- 3 onglets avec emojis
- Design responsive
```

### Graphiques
```jsx
// SimpleDashboard.js - Tableaux de bord
- BarChart (Recharts)
- LineChart (Recharts) 
- PieChart (Recharts)
- Cartes statistiques
```

### Équipe
```jsx
// TeamPage.js - Page équipe
- Cartes membres
- Logo design
- Technologies grid
```

## 🔧 Scripts Disponibles

```bash
npm run dev          # Développement (port 3000)
npm run build        # Build production
npm run start        # Serveur production
npm run lint         # Linting ESLint
```

## 📱 Design Responsive

- **Mobile First** - Optimisé pour mobile
- **Breakpoints** - sm, md, lg, xl
- **Grid System** - CSS Grid et Flexbox
- **Touch Friendly** - Boutons et navigation tactile

## 🌟 Fonctionnalités Design

### Interactions
- ✅ Hover effects sur cartes et boutons
- ✅ Transitions fluides (duration-200)
- ✅ États actifs sur navigation
- ✅ Feedback visuel utilisateur

### Accessibilité
- ✅ Contraste de couleurs approprié
- ✅ Tailles de police lisibles
- ✅ Navigation au clavier
- ✅ Emojis comme icônes universelles

### Performance
- ✅ Composants optimisés
- ✅ Images lazy loading
- ✅ CSS optimisé avec Tailwind
- ✅ Next.js optimizations

## 🎨 Palette de Couleurs

```css
/* Couleurs principales */
Blue: #3B82F6 (primary)
Green: #10B981 (success)
Purple: #8B5CF6 (accent)
Orange: #F59E0B (warning)
Gray: #6B7280 (text)

/* Backgrounds */
Blue-50: #EFF6FF
Green-50: #ECFDF5
Purple-50: #F5F3FF
Orange-50: #FFFBEB
```

## 📂 Structure des Fichiers

```
app/
├── components/
│   ├── Logo.js              # Logo EcoPulse Insight
│   ├── TabNavigation.js     # Navigation principale
│   ├── SimpleDashboard.js   # Tableaux de bord
│   ├── SimpleQueries.js     # Requêtes spécialisées
│   └── TeamPage.js          # Page équipe
├── globals.css              # Styles globaux
├── layout.js                # Layout principal
└── page.js                  # Page d'accueil
```

## 👥 Équipe EcoPulse Insight

- **Alice Dubois** - Chef de Projet & Développeur Full-Stack
- **Marc Tremblay** - Architecte Base de Données  
- **Sophie Martin** - Analyste de Données & Visualisation
- **Thomas Leblanc** - Développeur Backend & DevOps

## 🚀 Prochaines Étapes

Quand vous serez prêt pour la base de données:

1. **Ajout API** - Endpoints pour données réelles
2. **Base de Données** - Connexion Azure SQL
3. **Procédures SQL** - Implémentation des 6 requêtes
4. **Déploiement** - Azure hosting
5. **Tests** - Tests d'intégration

## 📞 Support

Pour toute question sur le design :
- 📧 Email : ecopulse.insight@example.com
- 🐛 Issues : GitHub Issues
- 📖 Documentation : README.md

---

<div align="center">
  <strong>🎨 Design Frontend Complet 🎨</strong><br>
  Prêt pour intégration base de données
</div>