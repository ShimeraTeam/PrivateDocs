# Feuille de route après l'EIP

Voici une arborescence qui montre les priorités des groupes de fonctionnalités que nous voulons ajouter après la fin de l'EIP. Elle ne montre pas les priorités de chaque fonctionnalité prise individuellement :

```
├── Début de l'intégration de Metal
│
├── Davantage d'effets de post-traitement : SSAO (Screen-Space Ambient Occlusion),
│      anticrénelage (FXAA, TAA, SMAA), exposition automatique, lens flare, effet de
│      postérisation, tremblement d'écran, filtre de Kuwahara…
│
├── Utilitaires de rendu de base : shadow mapping (pour les librairies qui n'en ont pas),
│      shader unlit…
│
├── Début de l'intégration de nouvelles librairies : bgfx et autres (pas encore décidés lesquelles)
│
├── Effets de surface et davantage d'effets de matériaux : shader PBR standard (incluant
│      le parallax occlusion mapping, le normal mapping et plus…), cel shading, effet de
│      dissolution, triplanar mapping (mélange de surfaces)…
│
├── Début de l'intégration de Vulkan
│
├── Système de particules (avec des paramètres étendus) : shaders de particules additifs /
│      avec alpha blending
│
├── Système d'éclairage : illumination globale
│
└── Effets environnementaux : skybox et ciel procédural, nuages volumétriques (+ inclus
       dans la diffusion atmosphérique), brouillard volumétrique…
```
