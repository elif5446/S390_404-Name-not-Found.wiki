# Code Quality Report - Sprint 1 & 2
---

## Reliability
| Metric | Value | Rating |
|---|---|---|
| Total Bugs | 0 | A |

## Maintainability
| Metric | Value | Rating |
|---|---|---|
| Code Smells | 7 | A |

### Code Smell Details
| Severity | Message | File |
|---|---|---|
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 26 to the 15 allowed. | src/components/AdditionalInfoPopup.tsx |
| MINOR | 'Clipboard' is deprecated. | src/components/AdditionalInfoPopup.tsx |
| MAJOR | Remove this useless assignment to variable "targetHeight". | src/components/AdditionalInfoPopup.tsx |
| MINOR | 'Clipboard' is deprecated. | src/components/AdditionalInfoPopup.tsx |
| CRITICAL | Refactor this function to reduce its Cognitive Complexity from 17 to the 15 allowed. | src/components/AdditionalInfoPopup.tsx |
| MINOR | Remove this unused import of 'View'. | src/components/campusLabels.tsx |
| MINOR | Don't use a zero fraction in the number. | src/data/BuildingLabels.ts |

## Security Review
| Metric | Value | Rating |
|---|---|---|
| Hotspots to Review | 1 | E |

### Security Review: Hotspot Details
| Probability | Message | File:Line |
|---|---|---|
| LOW | Make sure using a hardcoded IP address 10.0.2.2 is safe here. | `src/config/IP.ts:8` |

## Coverage & Duplication
| Metric | Value |
|---|---|
| Overall Line Coverage | 12.8% |
| Duplicated Lines (%) | 5.0% |

## Size & Issues
| Metric | Value | Rating |
|---|---|---|
| Lines of Code (NCLOC) | 1896 | - |
| Vulnerabilities | 0 | A |
