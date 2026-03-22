# Code Quality Report - Sprint 5
---

## Reliability
| Metric | Value | Rating |
|---|---|---|
| Total Bugs | 0 | A |

## Maintainability
| Metric | Value | Rating |
|---|---|---|
| Code Smells | 55 | A |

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
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |
| MAJOR | Method 'processNeighbors' has too many parameters (8). Maximum allowed is 7. | frontend/conuwalks/src/indoors/services/PathFinder.ts |
| MINOR | Unexpected negated condition. | frontend/conuwalks/src/indoors/services/PathFinder.ts |
| MINOR | Prefer `.at(…)` over `[….length - index]`. | frontend/conuwalks/src/_tests_/unit/indoor/PathFinder.test.tsx |
| MINOR | Remove this unused import of 'useDestinationData'. | frontend/conuwalks/src/_tests_/unit/ScheduleView.test.tsx |
| MINOR | Prefer `Number.parseInt` over `parseInt`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `Number.parseInt` over `parseInt`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 37 to the 15 allowed. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/RightControlsPanel.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/RightControlsPanel.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/RightControlsPanel.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/ScheduleView.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/TimeSelectorModal.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | Prefer `.at(…)` over `[….length - index]`. | frontend/conuwalks/app/(dev)/_layout.tsx |
| CRITICAL | Refactor this code to not nest functions more than 4 levels deep. | frontend/conuwalks/app/(dev)/_layout.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/AdditionalInfoPopupHeader.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/DestinationPopupContent.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/DestinationPopupContent.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/DestinationPopupContent.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |
| MINOR | useState call is not destructured into value + setter pair | frontend/conuwalks/src/context/DirectionsContext.tsx |

*(Showing first 50 smells only)*

## Security Review
| Metric | Value | Rating |
|---|---|---|
| Hotspots to Review | 3 | E |

### Security Review: Hotspot Details
| Probability | Message | File:Line |
|---|---|---|
| MEDIUM | Make sure the regex used here, which is vulnerable to super-linear runtime due to backtracking, cannot lead to denial of service. | `frontend/conuwalks/src/utils/searchbar.ts:30` |
| LOW | Make sure using a hardcoded IP address 10.0.2.2 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:20` |
| LOW | Make sure using a hardcoded IP address 192.168.1.50 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:29` |

## Coverage & Duplication
| Metric | Value |
|---|---|
| Overall Line Coverage | 0.0% |
| Duplicated Lines (%) | 1.8% |

## Size & Issues
| Metric | Value | Rating |
|---|---|---|
| Lines of Code (NCLOC) | 21833 | - |
| Vulnerabilities | 0 | A |

## Metrics Evolution
Comparing **v2.0.0** & **v3.0.0**

| Metric | Sprint 3 & 4 | Sprint 5 | Trend |
|---|---|---|---|
| Bugs | 9 | 0 | 🔻 |
| Code Smells | 302 | 55 | 🔻
| Hotspots | 3 | 3 | ➖ |
| Coverage | 0.0% | 62.1% | 🟢 |

### Visual Trend
```mermaid
graph LR
  B1(Bugs: 9) --> B2(Bugs: 0)
  S1(Smells: 302) --> S2(Smells: 55)
  H1(Hotspots: 3) --> H2(Hotspots: 3)
```