# Reproducibility Test – 25 November 2026

## Objective

Verify, after the complete rewrite of the library and the fixes that followed the [first test](./reproducibility_test.md), that a person outside the project can install Shimera, set up the effect pipeline and apply a first shader, without any help from the team.

## Test Protocol

| Item | Details |
| --- | --- |
| **Date** | 25 November 2026 |
| **Tester** | A former Epitech student who stayed in touch with the team, not involved in the Shimera project |
| **Shimera version** | 0.6.1, after the complete rewrite of the library |
| **Graphics libraries** | SFML and raylib |
| **Build system** | xmake, which the tester had never used |
| **Starting point** | No template provided: the tester set up his project himself |
| **Machine** | Operating system not recorded |
| **Resources provided** | Shimera documentation and a test sheet describing the steps, with code snippets |
| **Task** | Install the library, set up the effect pipeline and add a shader |

The team did not intervene during the test. The tester wrote down his results and comments in the test sheet.

The sheet covered 44 features, 18 of which were still in development at that date. This report focuses on the first three, which match the path of a new user.

## Results

### Time Taken

**1 hour 30 minutes at most**, according to the tester's estimate. This includes setting up raylib, as no template was provided, and discovering xmake.

### Steps Tested

| # | Step | Result | Tester's comment |
| --- | --- | --- | --- |
| F1 | **Install and set up the library** | Meets requirements | The library works, tested with SFML and raylib |
| F2 | **Set up the effect pipeline** | Meets requirements | The effect works perfectly, but `begin()` and `end()` seem to do nothing with SFML |
| F3 | **Add a shader (Color Tint)** | Meets requirements | The effect works perfectly |

### Blocking Points

Nothing prevented the tester from completing these three steps. However, he reported a behavior he could not explain: with SFML, the effects apply to the whole scene whether or not he calls `begin()`.

## Feedback and Follow-up

### 1. `begin()` / `end()` with SFML

We reproduced this behavior with Shimera 0.6.1, with one effect and then with two. With SFML, the user draws directly on the scene texture, obtained with `scene.native<sf::RenderTexture>()`. Everything drawn on that texture therefore gets the effects, even outside `begin()` and `end()`.

Both calls should still be made: they prepare the texture, finish the scene and hand control back to the window. To keep an element free of effects, draw it on the window, after `pipeline.render(scene)`:

```cpp
auto& texture = *scene.native<sf::RenderTexture>();

scene.begin();
    texture.clear(sf::Color::Black);
    texture.draw(sprite);   // gets the effects
scene.end();

window.clear();
pipeline.render(scene);
window.draw(hud);           // does not get the effects
window.display();
```

**Follow-up**: behavior confirmed, SFML documentation to be clarified.

### 2. Other Feedback on These Steps

| Feedback | Follow-up |
| --- | --- |
| Provide a wrapper for CMake users | Planned |
| Use `unsigned int` for the size in the `SfmlTarget` constructor, to avoid a cast with `-Wall` and `-Wextra` | To be studied |
| Put the effects in their own namespace | To be discussed |

### 3. Feedback on the Rest of the Sheet

| Feedback | Follow-up |
| --- | --- |
| The example on the Fresnel page no longer matches the library's API | Fresnel material updated on the `dev` branch in December 2026, documentation to be updated |
| Provide demo repositories for SFML, SDL and raylib, with the effect pipeline already in place | Planned |

## Comparison with the First Test

| Item | 9 September 2026 | 25 November 2026 |
| --- | --- | --- |
| Shimera version | Before the rewrite | 0.6.1, after the rewrite |
| Profile | 3rd-year Epitech student | Former Epitech student |
| Graphics library | raylib | SFML and raylib |
| Starting point | raylib template, already set up | No template |
| Resources | Documentation only | Documentation and a detailed test sheet |
| Time | ~20 minutes, excluding the raylib setup | 1 hour 30 minutes at most, including the raylib setup and discovering xmake |
| Blocking points | 2 (library linking, scene organization) | 0 |

The two times are not directly comparable, because the library version, the starting point and the resources were different.

Linking the library, a blocking point in the first test, was no longer one in the second. The library and its installation documentation had been rewritten in the meantime, but the detailed test sheet may also have helped. Scene organization did not block the tester, but it still needs to be clarified for SFML.

## Summary

| Item | Result |
| --- | --- |
| Time to install and set up | 1 hour 30 minutes at most (tester's estimate) |
| Steps meeting requirements | 3 out of 3 |
| Blocking points | 0 |
| Documentation to update | `begin()` / `end()` with SFML, Fresnel example |
| Planned improvements | CMake wrapper, demo repositories for each library |
| To be studied or discussed | `unsigned int` in `SfmlTarget`, dedicated namespace for the effects |
