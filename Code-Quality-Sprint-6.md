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
| MINOR | 
'any' overrides all other types in this union type. | src/components/AdditionalInfoPopup.tsx |
| MINOR | Unexpected negated condition. | src/components/RoutePolyline.tsx |
| MINOR | This assertion is unnecessary since it does not change the type of the expression. | src/components/RoutePolyline.tsx |

**(Only the 3 first issues are shown)**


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