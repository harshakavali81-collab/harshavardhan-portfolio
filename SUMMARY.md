# Portfolio verification results

Generated UTC: 2026-12-07T15:37:40.060601+00:00

Source commit: 44bc7aec7f5823c9827039a111e4b42b003cb85e

## Direct checks
- Live and current-release URL checks: 26/26
- External links: 275 reachable; 0 broken; 2 access-limited/unknown; 0 HTTP errors
- Chromium, Firefox and WebKit viewport tests: 208/208 passed
- Live site load under 3 seconds (p75 for every critical URL, desktop and simulated 4G mobile): PASS

## Performance: p75 page-load event, 3 cold contexts per case

| Page | Desktop ms | Simulated 4G mobile ms |
|---|---:|---:|
| index.html | 301.5 | 2580.5 |
| all-projects.html | 165.0 | 1799.0 |
| flagship-projects.html | 117.0 | 957.5 |
| certificates.html | 239.0 | 1528.0 |
| portfolio-readiness.html | 66.0 | 1504.5 |
| career-portfolio.html | 383.5 | 1808.5 |
| work.html | 306.0 | 2040.5 |
| job-platforms.html | 395.0 | 1721.0 |
| evidence.html | 220.5 | 1622.0 |
| engineering.html | 70.0 | 1708.5 |
| proof-map.html | 234.0 | 1705.0 |
| hiring.html | 205.0 | 1579.5 |
| interview.html | 66.0 | 1592.0 |
| profile.html | 171.5 | 1910.5 |
| contact.html | 255.5 | 1573.0 |
| resumes.html | 66.0 | 1829.0 |
| quality.html | 151.0 | 1568.5 |
| cases/demandpilot.html | 105.5 | 1750.0 |
| cases/transactionshield.html | 383.5 | 1584.5 |

## Limits
- All measured timings are from GitHub-hosted runners, not universal user experiences.
- External sites returning 401/403/429/999 or network errors are marked unknown, not incorrectly marked working.
- Internal links and target files are separately checked by the existing static-site audit.
- Browser checks use local-hosted copies of repository files. Live HTTP and performance checks use public GitHub Pages.
- screenshots/ contains representative desktop, tablet and mobile browser renders.
