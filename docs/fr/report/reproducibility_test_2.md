# Test de reproductibilité – 25 novembre 2026

## Objectif

Vérifier, après la réécriture complète de la librairie et les corrections apportées à la suite du [premier test](./reproducibility_test.md), qu'une personne extérieure au projet est capable d'installer Shimera, de mettre en place le pipeline d'effets et d'appliquer un premier shader, sans aide de l'équipe.

## Protocole

| Élément | Détails |
| --- | --- |
| **Date** | 25 novembre 2026 |
| **Testeur** | Un ancien étudiant d'Epitech, resté en contact avec l'équipe et extérieur au projet Shimera |
| **Version de Shimera** | 0.6.1, après la réécriture complète de la librairie |
| **Librairies graphiques** | SFML et raylib |
| **Système de build** | xmake, que le testeur ne connaissait pas |
| **Point de départ** | Aucun template fourni : le testeur a mis en place son projet lui-même |
| **Machine** | Système d'exploitation non renseigné |
| **Ressources fournies** | Documentation de Shimera et fiche de test décrivant les étapes, avec des extraits de code |
| **Tâche** | Installer la librairie, mettre en place le pipeline d'effets et ajouter un shader |

L'équipe n'est pas intervenue pendant le test. Le testeur a noté ses résultats et ses remarques dans la fiche de test.

Cette fiche couvrait 44 fonctionnalités, dont 18 encore en développement à cette date. Ce rapport se concentre sur les trois premières, qui correspondent au parcours d'un nouvel utilisateur.

## Résultats

### Temps nécessaire

**1h30 au maximum**, selon l'estimation du testeur. Ce temps comprend la mise en place de raylib, faute de template, et la découverte de xmake.

### Étapes testées

| # | Étape | Résultat | Remarque du testeur |
| --- | --- | --- | --- |
| F1 | **Installer et configurer la librairie** | Conforme | La librairie fonctionne, testée avec SFML |
| F2 | **Mettre en place le pipeline d'effets** | Conforme | L'effet fonctionne parfaitement, mais `begin()` et `end()` semblent sans effet avec SFML |
| F3 | **Ajouter un shader (Color Tint)** | Conforme | L'effet fonctionne parfaitement |

### Points de blocage

Aucun point n'a empêché le testeur de terminer ces trois étapes. Il a en revanche relevé un comportement qu'il n'a pas réussi à s'expliquer : avec SFML, les effets s'appliquent à toute la scène, qu'il appelle `begin()` ou non.

## Retours et suites données

### 1. `begin()` / `end()` avec SFML

Nous avons reproduit ce comportement avec Shimera 0.6.1, avec un effet puis avec deux. Avec SFML, l'utilisateur dessine directement sur la texture de la scène, obtenue avec `scene.native<sf::RenderTexture>()`. Tout ce qui est dessiné sur cette texture reçoit donc les effets, même en dehors de `begin()` et `end()`.

Il faut quand même garder ces deux appels : ils préparent la texture, finalisent la scène et rendent la main à la fenêtre. Pour qu'un élément ne reçoive pas les effets, il faut le dessiner sur la fenêtre, après `pipeline.render(scene)` :

```cpp
auto& texture = *scene.native<sf::RenderTexture>();

scene.begin();
    texture.clear(sf::Color::Black);
    texture.draw(sprite);   // reçoit les effets
scene.end();

window.clear();
pipeline.render(scene);
window.draw(hud);           // ne reçoit pas les effets
window.display();
```

**Suite donnée** : comportement confirmé, documentation SFML à clarifier.

### 2. Autres retours sur ces étapes

| Retour | Suite donnée |
| --- | --- |
| Fournir un wrapper pour les utilisateurs de CMake | Prévu |
| Utiliser `unsigned int` pour la taille dans le constructeur de `SfmlTarget`, afin d'éviter une conversion avec `-Wall` et `-Wextra` | À étudier |
| Placer les effets dans leur propre namespace | À discuter |

### 3. Retours sur le reste de la fiche

| Retour | Suite donnée |
| --- | --- |
| L'exemple de la page Fresnel ne correspond plus à l'API de la librairie | Matériau Fresnel mis à jour sur la branche `dev` en décembre 2026, documentation à mettre à jour |
| Fournir des dépôts de démonstration pour SFML, SDL et raylib, avec le pipeline d'effets déjà en place | Prévu |

## Comparaison avec le premier test

| Élément | 9 septembre 2026 | 25 novembre 2026 |
| --- | --- | --- |
| Version de Shimera | Avant la réécriture | 0.6.1, après la réécriture |
| Profil | Étudiante en 3ème année à Epitech | Ancien étudiant d'Epitech |
| Librairie graphique | raylib | SFML et raylib |
| Point de départ | Template raylib déjà configuré | Aucun template |
| Ressources | Documentation uniquement | Documentation et fiche de test détaillée |
| Temps | ~20 minutes, sans la mise en place de raylib | 1h30 au maximum, avec la mise en place de raylib et la découverte de xmake |
| Points de blocage | 2 (liaison de la librairie, organisation de la scène) | 0 |

Les deux temps ne sont pas directement comparables, car la version de la librairie, le point de départ et les ressources n'étaient pas les mêmes.

La liaison de la librairie, bloquante lors du premier test, ne l'a plus été lors du second. La librairie et sa documentation d'installation avaient été réécrites entre-temps, mais la fiche de test détaillée a aussi pu aider. L'organisation de la scène n'a pas bloqué le testeur, mais elle reste à clarifier pour SFML.

## Bilan

| Élément | Résultat |
| --- | --- |
| Temps d'installation et de mise en place | 1h30 au maximum (estimation du testeur) |
| Étapes conformes | 3 sur 3 |
| Points de blocage | 0 |
| Documentation à mettre à jour | `begin()` / `end()` avec SFML, exemple Fresnel |
| Améliorations prévues | Wrapper CMake, dépôts de démonstration par librairie |
| À étudier ou à discuter | `unsigned int` dans `SfmlTarget`, namespace dédié aux effets |
