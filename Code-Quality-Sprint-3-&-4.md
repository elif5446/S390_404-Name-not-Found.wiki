# Code Quality Report - Sprint 3 & 4
---

## Reliability
| Metric | Value | Rating |
|---|---|---|
| Total Bugs | 9 | C |

### Bug Details
| Severity | Message | File |
|---|---|---|
| MAJOR | Convert the conditional to a boolean to avoid leaked value | frontend/conuwalks/src/components/DirectionsSearchPanel.tsx |
| MAJOR | Convert the conditional to a boolean to avoid leaked value | frontend/conuwalks/src/components/DirectionsSearchPanel.tsx |
| MAJOR | Duplicate name 'shadowColor'. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MAJOR | Duplicate name 'shadowOffset'. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MAJOR | Duplicate name 'shadowOpacity'. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MAJOR | Duplicate name 'shadowRadius'. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MAJOR | Duplicate name 'elevation'. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |

## Maintainability
| Metric | Value | Rating |
|---|---|---|
| Code Smells | 302 | A |

### Code Smell Details
| Severity | Message | File |
|---|---|---|
| MINOR | Remove this unused import of 'FeatureCollection'. | frontend/conuwalks/src/_tests_/data/BuildingLabels.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/CampusMap.test.tsx |
| MINOR | 'react' imported multiple times. | frontend/conuwalks/src/_tests_/unit/UpcomingClassBanner.test.tsx |
| MINOR | 'react' imported multiple times. | frontend/conuwalks/src/_tests_/unit/UpcomingClassBanner.test.tsx |
| MINOR | Remove this unused import of 'NodeType'. | frontend/conuwalks/src/_tests_/unit/indoor/IndoorMapService.test.tsx |
| MINOR | Remove this unused import of 'Graph'. | frontend/conuwalks/src/_tests_/unit/indoor/hallBuilding.test.tsx |
| MINOR | Remove this unused import of 'PathFinder'. | frontend/conuwalks/src/_tests_/unit/indoor/hallBuilding.test.tsx |
| MINOR | Remove this unused import of 'Constants'. | frontend/conuwalks/src/_tests_/utils/IP.test.tsx |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 39 to the 15 allowed. | frontend/conuwalks/src/components/CampusMap.tsx |
| CRITICAL | Refactor this code to not nest functions more than 4 levels deep. | frontend/conuwalks/src/components/CampusMap.tsx |
| MAJOR | Member 'nodes' is never reassigned; mark it as `readonly`. | frontend/conuwalks/src/indoors/services/Graph.ts |
| MAJOR | Member 'edges' is never reassigned; mark it as `readonly`. | frontend/conuwalks/src/indoors/services/Graph.ts |
| MINOR | Unexpected negated condition. | frontend/conuwalks/src/indoors/services/Graph.ts |
| MINOR | Remove this unused import of 'Node'. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |
| MINOR | Remove this unused import of 'UserLocation'. | frontend/conuwalks/src/indoors/services/IndoorMapService.ts |
| MAJOR | Member 'graph' is never reassigned; mark it as `readonly`. | frontend/conuwalks/src/indoors/services/PathFinder.ts |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 22 to the 15 allowed. | frontend/conuwalks/src/indoors/services/PathFinder.ts |
| MINOR | This assertion is unnecessary since the receiver accepts the original type of the expression. | frontend/conuwalks/src/indoors/services/PathFinder.ts |
| MINOR | Remove this unused import of 'LatLng'. | frontend/conuwalks/src/indoors/types/Navigation.ts |
| MINOR | Unexpected negated condition. | frontend/conuwalks/src/screens/GoogleCalendarAuth.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/unit/DirectionsContext.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/unit/DirectionsContext.test.tsx |
| MINOR | Prefer `Number.NaN` over `NaN`. | frontend/conuwalks/src/_tests_/unit/RoutePolyline.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/calendarApi.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/shuttleSyncService.test.tsx |
| MAJOR | Default parameters should be last. | frontend/conuwalks/src/api/calendarApi.ts |
| MAJOR | Default parameters should be last. | frontend/conuwalks/src/api/calendarApi.ts |
| MINOR | Prefer `String#codePointAt()` over `String#charCodeAt()`. | frontend/conuwalks/src/api/directions.ts |
| MINOR | Prefer `String#codePointAt()` over `String#charCodeAt()`. | frontend/conuwalks/src/api/directions.ts |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 28 to the 15 allowed. | frontend/conuwalks/src/api/directions.ts |
| MINOR | Use the "RegExp.exec()" method instead. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Use the "RegExp.exec()" method instead. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `Number.parseInt` over `parseInt`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `Number.parseInt` over `parseInt`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `Number.parseFloat` over `parseFloat`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `Number.parseFloat` over `parseFloat`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/api/shuttleEngine.ts |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 37 to the 15 allowed. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Handle this exception or don't catch it at all. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Handle this exception or don't catch it at all. | frontend/conuwalks/src/api/shuttleEngine.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/api/shuttleSyncService.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/api/shuttleSyncService.ts |
| MINOR | Prefer `String#replaceAll()` over `String#replace()`. | frontend/conuwalks/src/api/shuttleSyncService.ts |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 17 to the 15 allowed. | frontend/conuwalks/src/components/CollapsibleUserProfile.tsx |
| MAJOR | Extract this nested ternary operation into an independent statement. | frontend/conuwalks/src/components/DestinationPopupHeader.tsx |
| MINOR | Unexpected negated condition. | frontend/conuwalks/src/components/DirectionsSearchPanel.tsx |
| MINOR | Unexpected negated condition. | frontend/conuwalks/src/components/DirectionsSearchPanel.tsx |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 23 to the 15 allowed. | frontend/conuwalks/src/components/MapScheduleToggle.tsx |
| MINOR | Remove this unused import of 'Image'. | frontend/conuwalks/src/components/RightControlsPanel.tsx |

*(Showing first 50 smells only)*

## Security Review
| Metric | Value | Rating |
|---|---|---|
| Hotspots to Review | 3 | E |

### Security Review: Hotspot Details
| Probability | Message | File:Line |
|---|---|---|
| MEDIUM | Make sure the regex used here, which is vulnerable to super-linear runtime due to backtracking, cannot lead to denial of service. | `frontend/conuwalks/src/utils/searchbar.ts:28` |
| LOW | Make sure using a hardcoded IP address 10.0.2.2 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:21` |
| LOW | Make sure using a hardcoded IP address 192.168.1.50 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:30` |

## Coverage & Duplication
| Metric | Value |
|---|---|
| Overall Line Coverage | 0.0% |
| Duplicated Lines (%) | 1.7% |

## Size & Issues
| Metric | Value | Rating |
|---|---|---|
| Lines of Code (NCLOC) | 19366 | - |
| Vulnerabilities | 0 | A |

## Metrics Evolution
Comparing **v1.0.0** & **v2.0.0**

| Metric | Sprint 1 & 2 | Sprint 3 & 4 | Trend |
|---|---|---|---|
| Bugs | 0 | 9 | 🔺 |
| Code Smells | 7 | 302 | 🔺 |
| Hotspots | 1 | 3 | 🔺 |
| Coverage | 12.8% | 68.46% | 🟢 |

### Visual Trend
```mermaid
graph LR
  B1(Bugs: 0) --> B2(Bugs: 9)
  S1(Smells: 7) --> S2(Smells: 302)
  H1(Hotspots: 1) --> H2(Hotspots: 3)
```
