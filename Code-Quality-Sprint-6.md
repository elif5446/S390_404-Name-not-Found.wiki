# Code Quality Report - Sprint 6
---

## Reliability
| Metric | Value | Rating |
|---|---|---|
| Total Bugs | 0 | A |

## Maintainability
| Metric | Value | Rating |
|---|---|---|
| Code Smells | 11 | A |

### Code Smell Details
| Severity | Message | File |
|---|---|---|
| MAJOR | Remove this commented out code. | frontend/conuwalks/app/(dev)/login.tsx |
| MINOR | Unexpected negated condition. | frontend/conuwalks/jest.setup.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/CampusMap.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/utils/tokenStorage.test.ts |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/utils/tokenStorage.test.ts |
| MINOR | This pattern can be replaced with '&nbsp;'. | frontend/conuwalks/src/api/shuttleSyncService.ts |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MINOR | This assertion is unnecessary since it does not change the type of the expression. | frontend/conuwalks/src/components/ScheduleView.tsx |
| MAJOR | Provide multiple methods instead of using "preference" to determine which action to take. | frontend/conuwalks/src/components/UserProfileContent.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MAJOR | Remove this commented out code. | frontend/conuwalks/src/hooks/useBuildingEvents.ts |
| MAJOR | Member 'locationTracker' is never reassigned; mark it as `readonly`. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |


## Security Review
| Metric | Value | Rating |
|---|---|---|
| Hotspots to Review | 0 | A |

### Security Review: Hotspot Details
| Probability | Message | File:Line |
|---|---|---|


## Coverage & Duplication
| Metric | Value |
|---|---|
| Overall Line Coverage | 90.9% |
| Duplicated Lines (%) | 2.6% |

## Size & Issues
| Metric | Value | Rating |
|---|---|---|
| Lines of Code (NCLOC) | 19205 | - |
| Vulnerabilities | 0 | A |

## Metrics Evolution
Comparing **Sprint 5** & **Sprint 6**

| Metric | Sprint 5 | Sprint 5 | Trend |
|---|---|---|---|
| Bugs | 0 | 0 | - |
| Code Smells | 55 | 11 | 🟢
| Hotspots | 3 |0 | 🟢 |
| Coverage | 62.1% | 90.9% | 🟢 |

### Visual Trend
```mermaid
graph LR
  B1(Bugs: 0) --> B2(Bugs: 0)
  S1(Smells: 55) --> S2(Smells: 11)
  H1(Hotspots: 3) --> H2(Hotspots: 0)
```