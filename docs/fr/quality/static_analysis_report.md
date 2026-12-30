# Rapport d'analyse statique

Ce rapport donne le nombre d'avertissements et d'erreurs clang-tidy de Shimera à trois moments du projet, et ce qui a été corrigé entre les mesures.

## Méthode de mesure

Toutes les mesures utilisent le même outil et la même méthode, pour que les chiffres soient comparables.

- **Outil :** clang-tidy 23 (23.1.8 pour ces mesures, 23.1.9 dans la CI).
- **Commande :** `clang-tidy -p=build <fichier>` sur chaque fichier `.cpp` des dossiers mesurés, avec `build/compile_commands.json` généré par `xmake project -k compile_commands --outputdir=build`.
- **En-têtes :** un en-tête est analysé à travers les fichiers `.cpp` qui l'incluent, comme le définit `HeaderFilterRegex`. Un avertissement trouvé par plusieurs fichiers est compté une seule fois.
- **Règles :** le fichier `.clang-tidy` du dépôt au moment de la mesure.

## Résultats

| Mesure | Code | Règles | Dossiers | Avertissements | Erreurs |
|---|---|---|---|---|---|
| Initiale | `aa40c0d`, 2026-10, pendant la refonte de la bibliothèque et avant les tests | `617d9f4` | `src/`, `examples/` (34 fichiers) | 68 | 1 |
| Intermédiaire | `ac78655`, 2026-12, tests écrits et refonte presque terminée | `617d9f4` | `src/`, `examples/`, `tests/` (62 fichiers) | 518 | 0 |
| Finale | `4b3fffd`, 2026-12 | règles finales, voir plus bas | `src/`, `examples/`, `tests/` (62 fichiers) | **0** | **0** |

### Mesure initiale

| Dossier | Avertissements | Principales règles |
|---|---|---|
| `examples/` | 47 | `bugprone-unchecked-optional-access` (18), `bugprone-throwing-static-initialization` (9), `bugprone-signed-bitwise` (6) |
| `src/` | 21 | `modernize-avoid-c-arrays` (4), `readability-trailing-comma` (4), `readability-function-cognitive-complexity` (3) |

L'erreur est une erreur de compilation : `examples/opengl/OpenGLMain.cpp:211` utilisait `shimera::HDRBloom`, qui n'existait plus après la refonte (issue #291).

### Mesure intermédiaire

Le nombre a augmenté parce que les tests ont été ajoutés : ils représentent 413 des 518 avertissements.

| Dossier | Avertissements | Principales règles |
|---|---|---|
| `tests/` | 413 | `misc-use-internal-linkage` (162), `bugprone-throwing-static-initialization` (158), `modernize-type-traits` (29), `misc-use-anonymous-namespace` (17), `readability-inconsistent-ifelse-braces` (16), `readability-function-cognitive-complexity` (15) |
| `examples/` | 81 | `bugprone-unchecked-optional-access` (49), `bugprone-throwing-static-initialization` (12), `bugprone-signed-bitwise` (5) |
| `src/` | 24 | `readability-trailing-comma` (5), `modernize-avoid-c-arrays` (5), `readability-function-cognitive-complexity` (3) |

L'erreur de compilation de la mesure initiale a été corrigée pendant la refonte.

## Ce qui a été corrigé entre les mesures

Toutes les modifications ci-dessous sont sur la branche `chore/339-add-static-analysis-ci` (PR #342).

| Modification | Commits |
|---|---|
| Vérification de chaque `std::optional` avant de le lire | `69c92e5` |
| Paramètres nommés, tableaux C remplacés par `std::array`, enums réduits à un octet, virgules finales ajoutées | `7183dcb`, `309f833`, `d1e5314`, `cfdf6cb`, `e0ac20f` |
| `GLC` réécrit en une seule expression | `f944797` |
| Corrections `modernize-*` : `std::string_view`, valeurs de retour entre accolades, initialisation des membres à la déclaration | `700d476` |
| Avertissements restants de la bibliothèque, des exemples et des tests, par exemple les fonctions utilitaires des tests déplacées dans des namespaces anonymes (12 dans `e39be03`) | `ccadd3d`, `0067f15`, `e39be03`, `29667a4` |
| Parenthèses explicites dans les expressions mathématiques | `9a27c51`, `4b3fffd` |

### Changements de règles

Les règles finales sont plus strictes que celles des deux premières mesures.

| Changement | Pourquoi |
|---|---|
| `readability-math-missing-parentheses` réactivée | Les calculs d'index comme `m[column * 4 + row]` décident quelle valeur d'une matrice est lue. Avec des parenthèses, l'ordre des opérations se vérifie d'un coup d'œil. 64 expressions ont été corrigées |
| `cert-err33-c` réactivée | Elle signale une fonction C dont la valeur de retour est ignorée, comme `fclose` ou `fwrite`. Une valeur de retour ignorée est une erreur que personne ne voit |
| `modernize-use-constraints` réactivée | Le projet est en C++20 : une clause `requires` donne une erreur de compilation plus courte que `std::enable_if` quand un template reçoit le mauvais type |
| `modernize-macro-to-enum` réactivée | Un groupe de `#define` entiers devient un `enum`, qui a un type et une portée et apparaît dans le débogueur |
| `readability-convert-member-functions-to-static` réactivée | Une méthode qui n'utilise pas `this` devient `static`, sa déclaration montre donc qu'elle ne dépend pas de l'état de l'objet |
| Les fichiers `.inl` sont traités comme des en-têtes | Ils sont inclus comme des en-têtes, ils doivent donc être analysés avec le fichier qui les inclut |
| `readability-function-cognitive-complexity` ignore les macros | `GLC` et `EXPECT_THROW` ajoutent des conditions cachées : seules les conditions que nous écrivons doivent compter |
| `tests/.clang-tidy` : `bugprone-throwing-static-initialization`, `cert-err58-cpp` et `readability-inconsistent-ifelse-braces` désactivées dans les tests, et macros ignorées par `modernize-type-traits` | Ces avertissements viennent des macros de GoogleTest, pas de notre code : chaque `TEST` crée un objet statique, et `EXPECT_NO_THROW` se développe en une suite de `if`/`else` |

### Avertissements gardés volontairement

Certains avertissements portent sur du code correct que clang-tidy ne peut pas comprendre. Ils sont désactivés ligne par ligne avec un commentaire `NOLINT` qui nomme la règle, jamais pour un fichier entier.

| Où | Règle | Pourquoi |
|---|---|---|
| `src/GL/GLFramebuffer.hpp`, `src/hosts/RaylibTarget.hpp`, `src/hosts/SfmlTarget.hpp` | `bugprone-unchecked-optional-access` | Jamais vide : le constructeur appelle `resize()`, qui le remplit ou lève une exception |
| `src/GL/GLPostProcessor.cpp`, `examples/opengl/OpenGLMain.cpp` | `performance-no-int-to-ptr` | OpenGL reçoit un décalage en octets sous forme de pointeur |
| `tests/integration/GL/GLTextureTest.cpp` | `bugprone-use-after-move` | Le test vérifie l'état d'un objet après son déplacement |
| 3 tests fonctionnels | `misc-const-correctness` | `INSTANTIATE_TEST_SUITE_P` range les valeurs dans sa propre variable, qui ne peut pas être const |
| 2 tests fonctionnels | `readability-identifier-naming` | GoogleTest cherche `GetName`, le nom ne peut donc pas suivre le camelCase du projet |

## Sorties brutes

La sortie complète de chaque mesure est dans les annexes :

- [Mesure initiale](https://github.com/ShimeraTeam/PrivateDocs/blob/main/docs/measurement/clang-tidy-initial.txt)
- [Mesure intermédiaire](https://github.com/ShimeraTeam/PrivateDocs/blob/main/docs/measurement/clang-tidy-intermediate.txt)
- [Mesure finale](https://github.com/ShimeraTeam/PrivateDocs/blob/main/docs/measurement/clang-tidy-final.txt)
