# Code Quality Report - v3.0.0
---

## Reliability
| Metric | Value | Rating |
|---|---|---|
| Total Bugs | 0 | A |

## Maintainability
| Metric | Value | Rating |
|---|---|---|
| Code Smells | 77 | A |

### Code Smell Details
| Severity | Message | File |
|---|---|---|
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/ui/AdditionalInfoPopupHeader.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/ui/OutdoorPOIMarkers.test.tsx |
| MINOR | This assertion is unnecessary since it does not change the type of the expression. | frontend/conuwalks/src/_tests_/ui/POIFilterPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "getByTestId". | frontend/conuwalks/src/_tests_/ui/POIFilterPanel.test.tsx |
| MINOR | This assertion is unnecessary since it does not change the type of the expression. | frontend/conuwalks/src/_tests_/ui/POIFilterPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "getByTestId". | frontend/conuwalks/src/_tests_/ui/POIFilterPanel.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/ui/POIListPanel.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/ui/POIListPanel.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/ui/POIListPanel.test.tsx |
| MINOR | Don't use a zero fraction in the number. | frontend/conuwalks/src/_tests_/ui/POIListPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "callsBefore". | frontend/conuwalks/src/_tests_/ui/campusLabels.test.tsx |
| MINOR | Remove this unused import of 'Platform'. | frontend/conuwalks/src/_tests_/unit/CollapsibleUserProfile.test.tsx |
| MAJOR | Remove this useless assignment to variable "hideCb". | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MAJOR | Prefer using an optional chain expression instead, as it's more concise and easier to read. | frontend/conuwalks/src/_tests_/unit/DirectionsSearchPanel.test.tsx |
| MINOR | Do not use an object literal as default for parameter `requestOverride`. | frontend/conuwalks/src/_tests_/unit/GoogleCalendarAuth.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/GoogleCalendarAuthFlow.test.ts |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/GoogleCalendarAuthFlow.test.ts |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/GoogleCalendarAuthFlow.test.ts |
| MINOR | Remove this unused import of 'act'. | frontend/conuwalks/src/_tests_/unit/IndoorDestinationPopup.test.tsx |
| MAJOR | Move function 'MockIndoorMapHeader' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Move function 'MockMapContent' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Move function 'MockIndoorRoomLabels' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Move function 'MockIndoorPointMarker' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Move function 'MockDestinationMarker' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Move function 'MockPulsingUserMarker' to the outer scope. | frontend/conuwalks/src/_tests_/unit/IndoorMapOverlay.test.tsx |
| MAJOR | Remove this commented out code. | frontend/conuwalks/src/_tests_/unit/IndoorTopPanel.test.tsx |
| MINOR | This assertion is unnecessary since the receiver accepts the original type of the expression. | frontend/conuwalks/src/_tests_/unit/IndoorTopPanel.test.tsx |
| MINOR | Remove this unused import of 'Platform'. | frontend/conuwalks/src/_tests_/unit/MapScheduleToggle.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RightControlsPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RightControlsPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RightControlsPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RightControlsPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RightControlsPanel.test.tsx |
| MAJOR | Remove this useless assignment to variable "React". | frontend/conuwalks/src/_tests_/unit/RoutePolyline.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/RoutePolyline.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/RoutePolyline.test.tsx |
| MINOR | Prefer `Number.NaN` over `NaN`. | frontend/conuwalks/src/_tests_/unit/ScheduleView.test.tsx |
| MINOR | Prefer `Number.NaN` over `NaN`. | frontend/conuwalks/src/_tests_/unit/ScheduleView.test.tsx |
| MINOR | Prefer `Number.NaN` over `NaN`. | frontend/conuwalks/src/_tests_/unit/ScheduleView.test.tsx |
| MINOR | Prefer `Number.NaN` over `NaN`. | frontend/conuwalks/src/_tests_/unit/ScheduleView.test.tsx |
| MINOR | Remove this unused import of 'Text'. | frontend/conuwalks/src/_tests_/unit/TimeSelectorModal.test.tsx |
| MINOR | Prefer `globalThis` over `global`. | frontend/conuwalks/src/_tests_/unit/UpcomingClassBanner.test.tsx |
| MINOR | Remove this unused import of 'saveClassReminderLeadTime'. | frontend/conuwalks/src/_tests_/unit/UserProfileContent.ios.test.tsx |
| MINOR | Remove this unused import of 'saveWheelchairAccessibilityPreference'. | frontend/conuwalks/src/_tests_/unit/UserProfileContent.ios.test.tsx |
| MINOR | Remove this unused import of 'openNotificationSettings'. | frontend/conuwalks/src/_tests_/unit/UserProfileContent.ios.test.tsx |
| MINOR | Remove this unused import of 'openAppearanceSettings'. | frontend/conuwalks/src/_tests_/unit/UserProfileContent.ios.test.tsx |

*(Showing first 50 smells only)*

## Security Review
| Metric | Value | Rating |
|---|---|---|
| Hotspots to Review | 2 | C |

### Security Review: Hotspot Details
| Probability | Message | File:Line |
|---|---|---|
| LOW | Make sure using a hardcoded IP address 10.0.2.2 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:20` |
| LOW | Make sure using a hardcoded IP address 192.168.1.50 is safe here. | `frontend/conuwalks/src/_tests_/utils/IP.test.tsx:29` |

## Coverage & Duplication
| Metric | Value |
|---|---|
| Overall Line Coverage | 0.0% |
| Duplicated Lines (%) | 6.3% |

## Size & Issues
| Metric | Value | Rating |
|---|---|---|
| Lines of Code (NCLOC) | 41752 | - |
| Vulnerabilities | 0 | A |
