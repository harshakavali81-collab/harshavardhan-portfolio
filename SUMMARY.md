# Portfolio verification results

Generated UTC: 2026-12-14T20:59:21.275993+00:00

Source commit: 44bc7aec7f5823c9827039a111e4b42b003cb85e

## Direct checks
- Live and current-release URL checks: 26/26
- External links: 275 reachable; 0 broken; 2 access-limited/unknown; 0 HTTP errors
- Chromium, Firefox and WebKit viewport tests: 208/208 passed
- Live site load under 3 seconds (p75 for every critical URL, desktop and simulated 4G mobile): PASS

## Performance: p75 page-load event, 3 cold contexts per case

| Page | Desktop ms | Simulated 4G mobile ms |
|---|---:|---:|
| index.html | 515.5 | 2581.0 |
| all-projects.html | 384.5 | 1802.0 |
| flagship-projects.html | 383.0 | 1368.0 |
| certificates.html | 168.5 | 1555.0 |
| portfolio-readiness.html | 458.0 | 1558.5 |
| career-portfolio.html | 123.0 | 1839.0 |
| work.html | 238.0 | 2078.5 |
| job-platforms.html | 267.0 | 1712.0 |
| evidence.html | 691.5 | 1645.5 |
| engineering.html | 168.0 | 1729.5 |
| proof-map.html | 223.0 | 1714.5 |
| hiring.html | 1477.5 | 2570.5 |
| interview.html | 147.0 | 2789.5 |
| profile.html | 262.0 | 1922.0 |
| contact.html | 264.5 | 1597.0 |
| resumes.html | 181.0 | 1850.5 |
| quality.html | 180.0 | 1603.5 |
| cases/demandpilot.html | 123.0 | 1772.5 |
| cases/transactionshield.html | 205.5 | 1606.5 |

## Limits
- All measured timings are from GitHub-hosted runners, not universal user experiences.
- External sites returning 401/403/429/999 or network errors are marked unknown, not incorrectly marked working.
- Internal links and target files are separately checked by the existing static-site audit.
- Browser checks use local-hosted copies of repository files. Live HTTP and performance checks use public GitHub Pages.
- screenshots/ contains representative desktop, tablet and mobile browser renders.
