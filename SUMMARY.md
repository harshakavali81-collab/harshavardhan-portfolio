# Portfolio verification results

Generated UTC: 2026-11-30T15:33:25.287763+00:00

Source commit: 44bc7aec7f5823c9827039a111e4b42b003cb85e

## Direct checks
- Live and current-release URL checks: 26/26
- External links: 274 reachable; 0 broken; 3 access-limited/unknown; 0 HTTP errors
- Chromium, Firefox and WebKit viewport tests: 208/208 passed
- Live site load under 3 seconds (p75 for every critical URL, desktop and simulated 4G mobile): PASS

## Performance: p75 page-load event, 3 cold contexts per case

| Page | Desktop ms | Simulated 4G mobile ms |
|---|---:|---:|
| index.html | 366.0 | 2589.5 |
| all-projects.html | 288.5 | 1753.5 |
| flagship-projects.html | 159.5 | 1375.0 |
| certificates.html | 133.5 | 1093.5 |
| portfolio-readiness.html | 136.5 | 1543.5 |
| career-portfolio.html | 132.5 | 1228.0 |
| work.html | 264.0 | 2123.5 |
| job-platforms.html | 265.0 | 1724.0 |
| evidence.html | 273.0 | 1649.5 |
| engineering.html | 249.0 | 1207.5 |
| proof-map.html | 237.5 | 1731.0 |
| hiring.html | 187.0 | 1129.5 |
| interview.html | 134.0 | 1614.5 |
| profile.html | 301.5 | 1981.5 |
| contact.html | 252.0 | 1623.0 |
| resumes.html | 133.0 | 1868.5 |
| quality.html | 131.5 | 1638.5 |
| cases/demandpilot.html | 130.5 | 1798.5 |
| cases/transactionshield.html | 140.5 | 1649.0 |

## Limits
- All measured timings are from GitHub-hosted runners, not universal user experiences.
- External sites returning 401/403/429/999 or network errors are marked unknown, not incorrectly marked working.
- Internal links and target files are separately checked by the existing static-site audit.
- Browser checks use local-hosted copies of repository files. Live HTTP and performance checks use public GitHub Pages.
- screenshots/ contains representative desktop, tablet and mobile browser renders.
