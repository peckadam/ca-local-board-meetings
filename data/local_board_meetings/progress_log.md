# Local Board Meeting Monitor Progress Log

## 2026-05-09T00:03:57.763240+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 9
- Missing agendas within 72 hours: 0
- Failures requiring human review: 22
- Review: Foothill WDB - https://www.foothillwdb.org/ - DNS resolution failed during validation.
- Review: Fresno Regional WDB - https://www.fresno-ca-wdb.com/ - DNS resolution failed during validation.
- Review: Humboldt County WDB - https://humboldtgov.org/1709/Workforce-Development-Board - HTTP 404; registry URL likely changed.
- Review: Kern/Inyo/Mono WDB - https://www.kern-inyo-mono.org/ - DNS resolution failed during validation.
- Review: Kings County WDB - https://kingsworkforce.org/ - HTTP 403; may need browser/manual verification.
- Review: Long Beach WIN - https://www.longbeach.gov/economicdevelopment/workforce-development/ - redirect loop in urllib fetcher.
- Review: Los Angeles City WDB - https://ewddlacity.com/index.php/wdb - HTTP 404; registry URL likely changed.
- Review: Los Angeles County WDB - https://wdb.lacounty.gov/ - DNS resolution failed during validation.
- Review: Merced County WDB - http://www.workforce-merced.com/ - DNS resolution failed during validation.
- Review: Monterey County WDB - https://www.montereycountywdb.org/ - request timed out.
- Review: North Central Counties (NCCC) - https://ncccwdb.org/ - DNS resolution failed during validation.
- Review: Oakland WDB - https://www.oaklandworkforce.org/ - DNS resolution failed during validation.
- Review: Riverside County WDB - https://www.rivcoworkforce.com/ - certificate hostname mismatch.
- Review: San Benito County WDB - https://sbcworkforce.org/ - DNS resolution failed during validation.
- Review: San Bernardino County WDB - https://wp.sbcounty.gov/workforce/ - HTTP 410; registry URL likely changed.
- Review: San Diego Workforce Partnership - https://workforce.org/ - HTTP 403; may need browser/manual verification.
- Review: San Francisco OEWD - https://oewd.org/ - HTTP 308 redirect not followed by urllib.
- Review: Solano County WDB - https://www.solanowdb.org/ - certificate hostname mismatch.
- Review: Sonoma County WDB - https://sonomawdb.org/ - DNS resolution failed during validation.
- Review: Ventura County WDB - https://vcwdb.org/ - DNS resolution failed during validation.
- Review: Verdugo WDB - https://www.verdugowdb.org/ - DNS resolution failed during validation.
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetch.

Live smoke test is blocked until Microsoft Graph credentials are present in the environment.
## 2026-05-09T21:30:00.944530+00:00 (dry-run)

- Boards checked: 5
- Meetings found: 0
- Missing agendas within 72 hours: 0
- Failures requiring human review: 2
- Review: Foothill WDB - https://www.foothillwdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Fresno Regional WDB - https://www.fresno-ca-wdb.com/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>

## 2026-05-09T22:15:18.117066+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 46
- Missing agendas within 72 hours: 3
- Failures requiring human review: 23
- Review: Foothill WDB - https://www.foothillwdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Fresno Regional WDB - https://www.fresno-ca-wdb.com/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Humboldt County WDB - https://humboldtgov.org/1709/Workforce-Development-Board - HTTP Error 404: Not Found
- Review: Kern/Inyo/Mono WDB - https://www.kern-inyo-mono.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Kings County WDB - https://kingsworkforce.org/ - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://www.longbeach.gov/economicdevelopment/workforce-development/ - HTTP Error 301: The HTTP server returned a redirect error that would lead to an infinite loop.
The last 30x error message was:
Moved Permanently
- Review: Los Angeles City WDB - https://ewddlacity.com/index.php/wdb - HTTP Error 404: Not Found
- Review: Los Angeles County WDB - https://wdb.lacounty.gov/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Merced County WDB - http://www.workforce-merced.com/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Monterey County WDB - https://www.montereycountywdb.org/ - <urlopen error timed out>
- Review: North Central Counties (NCCC) - https://ncccwdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Oakland WDB - https://www.oaklandworkforce.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Riverside County WDB - https://www.rivcoworkforce.com/ - <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for 'www.rivcoworkforce.com'. (_ssl.c:1129)>
- Review: San Benito County WDB - https://sbcworkforce.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: San Bernardino County WDB - https://wp.sbcounty.gov/workforce/ - HTTP Error 410: Gone
- Review: San Diego Workforce Partnership - https://workforce.org/ - HTTP Error 403: Forbidden
- Review: San Francisco OEWD - https://oewd.org/ - HTTP Error 308: Permanent Redirect
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/pdfs/STEP Application Packet 1-6-26.pdf - URL can't contain control characters. '/pdfs/STEP Application Packet 1-6-26.pdf' (found at least ' ')
- Review: Solano County WDB - https://www.solanowdb.org/ - <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for 'www.solanowdb.org'. (_ssl.c:1129)>
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>

## 2026-05-09T22:36:09.683588+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-09T22:51:27.135106+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-09T22:59:27.480377+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 5
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-09T23:10:49.894266+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-09T23:11:26.590848+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-09T23:24:57.309595+00:00 (dry-run)

- Boards checked: 4
- Meetings found: 3
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T00:01:55.138902+00:00 (dry-run)

- Boards checked: 3
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T00:30:30.008298+00:00 (dry-run)

- Boards checked: 7
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T00:31:23.350589+00:00 (dry-run)

- Boards checked: 7
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T00:32:48.982803+00:00 (dry-run)

- Boards checked: 7
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T01:20:53.617399+00:00 (dry-run)

- Boards checked: 5
- Meetings found: 15
- Missing agendas within 72 hours: 1
- Failures requiring human review: 0

## 2026-05-10T01:53:05.075439+00:00 (dry-run)

- Boards checked: 5
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T01:54:39.112005+00:00 (dry-run)

- Boards checked: 5
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-05-10T02:10:20.176088+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 5
- Missing agendas within 72 hours: 0
- Failures requiring human review: 5
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden

## 2026-05-10T02:12:25.257401+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 0
- Missing agendas within 72 hours: 0
- Failures requiring human review: 6
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Merced County WDB - https://worknetmerced.com/assets/pdf/WDB-Executive-Mtg-Agenda 1-27-25.pdf - URL can't contain control characters. '/assets/pdf/WDB-Executive-Mtg-Agenda 1-27-25.pdf' (found at least ' ')

## 2026-05-10T02:13:38.924376+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 5
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden

## 2026-05-10T02:14:09.068162+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 5
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden

## 2026-05-10T02:22:25.403836+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 2
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden

## 2026-05-10T02:33:03.743618+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 11
- Missing agendas within 72 hours: 0
- Failures requiring human review: 1
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden

## 2026-05-10T02:41:42.564068+00:00 (dry-run)

- Boards checked: 6
- Meetings found: 4
- Missing agendas within 72 hours: 0
- Failures requiring human review: 1
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden

## 2026-05-10T02:55:47.192152+00:00 (dry-run)

- Boards checked: 5
- Meetings found: 0
- Missing agendas within 72 hours: 0
- Failures requiring human review: 2
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-10T14:37:35.312326+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 30
- Missing agendas within 72 hours: 0
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-10T14:41:27.340394+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 0
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-10T16:57:21.747899+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 0
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-10T16:59:36.784477+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 0
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Diego Workforce Partnership - https://workforce.org/boards/workforce-development-board/agendas-minutes/ - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-20T14:12:53.785589+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 5
- Failures requiring human review: 9
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno -2] Name or service not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-05-20T14:26:55.636115+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 5
- Failures requiring human review: 10
- Review: Foothill WDB - https://fwdbworks.org/events/ - The read operation timed out
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-10T22:01:01.957670+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 33
- Missing agendas within 72 hours: 3
- Failures requiring human review: 9
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-10T22:11:06.888834+00:00 (dry-run)

- Boards checked: 3
- Meetings found: 11
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-10T22:12:22.971977+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 30
- Missing agendas within 72 hours: 0
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: SELACO WDB - https://www.selacowdb.com/wp-content/uploads/April-23-2024-Executive-Committee-Meeting.pdf - The read operation timed out
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-10T23:42:22.313001+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 30
- Missing agendas within 72 hours: 0
- Failures requiring human review: 9
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno 8] nodename nor servname provided, or not known>
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-10T23:54:28.237999+00:00 (dry-run)

- Boards checked: 3
- Meetings found: 7
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-10T23:55:02.255955+00:00 (dry-run)

- Boards checked: 3
- Meetings found: 7
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-10T23:55:21.781883+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 0
- Failures requiring human review: 8
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-11T00:03:49.847320+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Failures requiring human review: 8
- Assessment: `data/local_board_meetings/audits/agenda_process_effectiveness_20260610.md`
- Recovered sources/parsers in this pass: Sonoma Job Link Board Meetings, Solano WDB Board of Directors calendar PDF, Madera current WDB meeting archives, Santa Clara/work2future event-card detail pages.
- Current future/today calendar coverage: 32 events across 14 boards; 8 agenda links, 14 locations, and 3 virtual links attached.
- Remaining source blockers: Kern/Inyo/Mono 403, Kings 403, Los Angeles County 403, Riverside 403, and Yolo robots.txt.

## 2026-06-11T00:02:35.097306+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-11T00:03:29.373163+00:00 (dry-run)

- Boards checked: 1
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-11T00:03:49.847320+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Failures requiring human review: 8
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
## 2026-06-10T17:09:04.052357-07:00 (dry-run)

- Boards checked: 3
- Meetings found: 6
- Missing agendas within 72 hours: 0
- Failures requiring human review: 0

## 2026-06-10T17:09:35.744988-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Failures requiring human review: 8
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-11T13:25:59.764191-07:00 (dry-run)

- Boards checked: 9
- Meetings found: 16
- Missing agendas within 72 hours: 0
- Failures requiring human review: 6
- Review: Fresno Regional WDB - https://www.google.com/calendar/event?action=TEMPLATE&dates=20260909T160000/20260909T173000&text=FRWDB%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net - Agenda location enrichment failed: robots.txt disallows fetching https://www.google.com/calendar/event?action=TEMPLATE&dates=20260909T160000/20260909T173000&text=FRWDB%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net
- Review: Fresno Regional WDB - https://www.google.com/calendar/event?action=TEMPLATE&dates=20261202T160000/20261202T173000&text=FRWDB%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net - Agenda location enrichment failed: robots.txt disallows fetching https://www.google.com/calendar/event?action=TEMPLATE&dates=20261202T160000/20261202T173000&text=FRWDB%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net
- Review: Fresno Regional WDB - https://www.google.com/calendar/event?action=TEMPLATE&dates=20260715T150000/20260715T170000&text=Executive%20Committee%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net - Agenda location enrichment failed: robots.txt disallows fetching https://www.google.com/calendar/event?action=TEMPLATE&dates=20260715T150000/20260715T170000&text=Executive%20Committee%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net
- Review: Fresno Regional WDB - https://www.google.com/calendar/event?action=TEMPLATE&dates=20261021T150000/20261021T170000&text=Executive%20Committee%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net - Agenda location enrichment failed: robots.txt disallows fetching https://www.google.com/calendar/event?action=TEMPLATE&dates=20261021T150000/20261021T170000&text=Executive%20Committee%20Meeting&details=This+agenda+for+this+meeting+is+not+yet+available.&location=AJCC%20Comprehensive&trp=false&ctz=America/Los_Angeles&sprop=website:https://frwdb.net
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-11T13:27:34.179457-07:00 (dry-run)

- Boards checked: 9
- Meetings found: 16
- Missing agendas within 72 hours: 0
- Failures requiring human review: 2
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-06-11T13:30:02.228444-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 51
- Missing agendas within 72 hours: 0
- Failures requiring human review: 8
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:02:47.968126-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 32 of 45
- Boards with agenda history: 16 of 45
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/wdb.asp - HTTP Error 404: Not Found
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:10:53.462318-07:00 (dry-run)

- Boards checked: 5
- Meetings found: 18
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 0

## 2026-09-24T07:11:33.491726-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/wdb.asp - HTTP Error 404: Not Found
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:16:47.187448-07:00 (dry-run)

- Boards checked: 1
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 0

## 2026-09-24T07:17:00.031740-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/wdb.asp - HTTP Error 404: Not Found
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:22:22.102818-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 10
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/wdb.asp - HTTP Error 404: Not Found
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:28:39.337828-07:00 (dry-run)

- Boards checked: 1
- Meetings found: 2
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 0

## 2026-09-24T07:28:50.596808-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 11
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Santa Barbara County WDB - https://www.countyofsb.org/3033/Board-Agendas - The read operation timed out
- Review: Santa Barbara County WDB - https://www.countyofsb.org/611/Workforce-Development-Board - The read operation timed out
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T07:32:35.307898-07:00 (dry-run)

- Boards checked: 1
- Meetings found: 1
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 0

## 2026-09-24T07:32:49.240000-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 43
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 42 of 45
- Boards with agenda history: 17 of 45
- Failures requiring human review: 9
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T12:48:48.061110-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 49
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 11
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sacramento (SETA) - https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%2C%20Inc.%20Board&start_date=2026-09-24&end_date=2027-03-23&per_page=50 - The read operation timed out
- Review: Sacramento (SETA) - https://www.seta.net/event/sacramento-works-executive-committee-6/2026-11-12/ - Detail page enrichment failed: The read operation timed out
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T12:59:45.343211-07:00 (dry-run)

- Boards checked: 1
- Meetings found: 3
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 0

## 2026-09-24T19:07:14.827814+00:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 1
- Failures requiring human review: 22
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Madera County WDB - https://maderaworkforce.com/wdb - <urlopen error [Errno -2] Name or service not known>
- Review: Madera County WDB - https://maderaworkforce.com/ - <urlopen error [Errno -2] Name or service not known>
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sacramento (SETA) - https://www.seta.net/resources/board-operations/ - The read operation timed out
- Review: Sacramento (SETA) - https://www.seta.net/resources/agendas/ - The read operation timed out
- Review: Sacramento (SETA) - https://www.seta.net/ - The read operation timed out
- Review: San Joaquin County WorkNet - https://www.sjcworknet.org/wdb.asp - HTTP Error 404: Not Found
- Review: Sonoma County WDB - https://sonomawdb.org/ - <urlopen error [Errno -2] Name or service not known>
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests

## 2026-09-24T14:13:38.878109-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 51
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 16
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Sacramento (SETA) - https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%2C%20Inc.%20Board&start_date=2026-09-24&end_date=2027-03-23&per_page=50 - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%2C%20Inc.%20Board&start_date=2026-09-24&end_date=2027-03-23&per_page=50']' returned non-zero exit status 28.
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T14:34:26.362094-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 53
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 15
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/_files/ugd/b8c0dc_82137877088f46c58d412feed087b649.pdf - Agenda location enrichment failed: HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T14:40:39.672338-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 52
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 16
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T14:58:13.832409-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 52
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 17
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://www.longbeach.gov/edo/talent-workforce/workforce-development-board/ - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.longbeach.gov/edo/talent-workforce/workforce-development-board/']' returned non-zero exit status 28.
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T16:16:48.167341-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 52
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 16
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-24T16:21:36.038802-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 55
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 16
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-25T08:04:57.541663-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 53
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 43 of 45
- Boards with agenda history: 21 of 45
- Failures requiring human review: 16
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/about-the-board - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/board-of-supervisors/boards-commissions/workforce-development-board - HTTP Error 403: Forbidden
- Review: Long Beach WIN - https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126 - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Review: Los Angeles County WDB - https://www.ajcc.lacounty.gov/wdb - HTTP Error 403: Forbidden
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/agendas-and-minutes - HTTP Error 429: Too Many Requests
- Review: Mother Lode Workforce Development Board - https://www.mljt.org/wdb - HTTP Error 429: Too Many Requests
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: South Bay WIB - https://www.sbwib.org/ - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/wibboard - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/pec - HTTP Error 429: Too Many Requests
- Review: Tulare County WIB - https://www.tularewib.org/ - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/

## 2026-09-25T08:50:12.925069-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 59
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-25T12:14:04.764701-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 57
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 5
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Sacramento (SETA) - https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%2C%20Inc.%20Board&start_date=2026-09-25&end_date=2027-03-24&per_page=50 - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%2C%20Inc.%20Board&start_date=2026-09-25&end_date=2027-03-24&per_page=50']' returned non-zero exit status 28.
- Review: Sacramento (SETA) - https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%20Executive%20Committee&start_date=2026-09-25&end_date=2027-03-24&per_page=50 - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.seta.net/wp-json/tribe/events/v1/events?search=Sacramento%20Works%20Executive%20Committee&start_date=2026-09-25&end_date=2027-03-24&per_page=50']' returned non-zero exit status 28.
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-26T11:35:33.756497-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 59
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-27T11:58:20.549916-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 58
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 10
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - schedule - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.longbeach.gov/edo/talent-workforce/workforce-development-board/']' returned non-zero exit status 28.
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-28T14:13:07.236655-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 59
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-29T12:58:13.592929-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 55
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-09-30T12:59:22.580302-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 47
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-01T13:20:02.508258-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 43
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-02T12:55:56.369272-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Review: Tulare County WIB - https://www.tularewib.org/_files/ugd/58cba3_56c895e449494e5185560af6cc368429.pdf - Agenda notification failed: HTTP Error 429: Too Many Requests
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda - Agenda location enrichment failed: HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-03T11:40:18.153439-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-04T11:37:41.855208-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 3
- Degraded source warnings: 9
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-05T14:59:35.350928-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-06T13:16:06.085648-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-07T13:35:14.879235-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-08T13:40:51.515212-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-09T13:05:41.511371-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 2
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-10T12:16:13.832997-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-11T12:32:14.574257-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 24 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-12T15:28:56.913172-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 25 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-13T13:38:58.760419-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 3
- Boards with meeting history: 44 of 45
- Boards with agenda history: 26 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-14T12:20:33.678665-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 3
- Boards with meeting history: 44 of 45
- Boards with agenda history: 26 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-15T12:05:34.083997-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 43
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 26 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-16T11:47:06.314070-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 45
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 27 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-17T10:51:18.663949-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 49
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 2
- Boards with meeting history: 44 of 45
- Boards with agenda history: 28 of 45
- Failures requiring human review: 5
- Degraded source warnings: 18
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://contra-costa.legistar.com/Calendar.aspx']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: San Joaquin County WorkNet - schedule - HTTP Error 502: Bad Gateway
- Warning: San Joaquin County WorkNet - agenda - HTTP Error 502: Bad Gateway
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - detail - Detail page enrichment failed: HTTP Error 403: Forbidden
- Warning: Ventura County WDB - agenda - HTTP Error 403: Forbidden

## 2026-10-18T11:03:50.330010-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 48
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 28 of 45
- Failures requiring human review: 4
- Degraded source warnings: 11
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: San Joaquin County WorkNet - schedule - HTTP Error 502: Bad Gateway
- Warning: San Joaquin County WorkNet - agenda - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://sjcworknet.org/api/agendas?boardId=cmp323sd50001ict5fpgb619o&dateFrom=2026-01-01&dateTo=2026-12-31&includeCancelled=true&page=1&pageSize=1000']' returned non-zero exit status 22.
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-19T13:33:52.210877-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 49
- Missing agendas within 72 hours: 4
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 28 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-20T12:12:40.293074-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 50
- Missing agendas within 72 hours: 4
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-21T12:16:57.943274-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 50
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-22T12:11:52.284412-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 47
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-23T12:10:13.305382-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 46
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 8
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-24T11:05:58.826449-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 46
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 9
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: South Bay WIB - https://www.sbwib.org/2026-meeting-agendas - HTTP Error 429: Too Many Requests
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Mother Lode Workforce Development Board - agenda - HTTP Error 429: Too Many Requests
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Tulare County WIB - agenda,schedule - HTTP Error 429: Too Many Requests
- Warning: Tulare County WIB - executive - HTTP Error 429: Too Many Requests

## 2026-10-25T11:23:06.309197-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 47
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Golden Sierra Workforce Board - https://goldensierra.com/calendar/category/public-meeting/workforce-board - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://goldensierra.com/calendar/category/public-meeting/workforce-board']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-26T13:27:04.179602-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 48
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-27T13:02:59.058473-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 48
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-28T13:14:26.197906-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 47
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Golden Sierra Workforce Board - https://goldensierra.com/calendar/category/public-meeting/workforce-board - HTTP Error 502: Bad Gateway
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-29T13:15:25.057861-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 46
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Richmond WDB - agenda,schedule - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.richmondca.gov/671/Richmond-WDB']' returned non-zero exit status 28.
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-30T12:55:27.832640-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 43
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Richmond WDB - agenda,schedule - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.richmondca.gov/671/Richmond-WDB']' returned non-zero exit status 28.
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-10-31T12:15:18.847730-07:00 (dry-run)

- Boards checked: 45
- Meetings found: 42
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Richmond WDB - agenda,schedule - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.richmondca.gov/671/Richmond-WDB']' returned non-zero exit status 28.
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-01T11:37:45.194473-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-02T15:05:34.979326-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-03T12:57:33.045372-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 44
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-04T13:17:03.317374-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 42
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-05T13:27:40.743875-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 42
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-06T12:51:42.556344-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-07T11:23:56.793278-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-08T11:38:50.976352-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-09T15:45:54.303711-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 42
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-10T13:16:28.574680-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-11T13:54:39.684353-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 43
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-12T13:49:46.418461-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-13T13:24:39.846316-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 39
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-14T11:54:47.770715-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 4
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-15T12:22:40.541497-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-16T15:43:53.044062-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-17T14:51:42.070352-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 40
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 2
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-18T14:34:18.072233-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 41
- Missing agendas within 72 hours: 4
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-19T14:39:09.430999-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-20T14:14:02.699903-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - robots.txt disallows fetching https://www.yoloworks.org/
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-21T12:53:21.224844-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-22T13:01:23.398159-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-23T18:10:08.889061-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Santa Clara County (work2future) - https://www.work2future.org/board/ - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.work2future.org/board/']' returned non-zero exit status 28.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-24T15:52:21.034825-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 29 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Yolo County WDB - https://www.yoloworks.org/ - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-25T15:35:55.287306-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-26T15:48:19.042942-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-27T15:25:17.607731-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 33
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-28T14:07:12.624372-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 34
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-29T14:08:28.831773-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 34
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-11-30T21:45:06.323519-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 34
- Missing agendas within 72 hours: 5
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-02T05:04:00.653881-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 2
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-03T09:14:49.770632-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 31
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Richmond WDB - https://www.richmondca.gov/671/Richmond-WDB - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.richmondca.gov/671/Richmond-WDB']' returned non-zero exit status 28.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-04T14:28:38.266745-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 31
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 4
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-05T14:16:19.885244-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 30
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 2
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-06T14:21:19.450062-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 30
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - Remote end closed connection without response
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-07T20:19:49.208648-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 32
- Missing agendas within 72 hours: 6
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Workforce Alliance North Bay - https://www.workforcealliancenorthbay.org/wp-content/uploads/2026/12/Workforce-Alliance-Regional-Board_-AGENDA-12-10-2026-1.pdf - Agenda notification failed: HTTP Error 404: Not Found
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Workforce Alliance North Bay - agenda - Agenda location enrichment failed: HTTP Error 404: Not Found

## 2026-12-08T17:16:46.090783-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 38
- Missing agendas within 72 hours: 4
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Workforce Alliance North Bay - https://www.workforcealliancenorthbay.org/wp-content/uploads/2026/12/Workforce-Alliance-Regional-Board_-AGENDA-12-10-2026-1.pdf - Agenda notification failed: HTTP Error 404: Not Found
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: Workforce Alliance North Bay - agenda - Agenda location enrichment failed: HTTP Error 404: Not Found

## 2026-12-09T21:40:05.995766-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 4
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 3
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-10T23:35:29.171798-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 5
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-11T23:39:35.025171-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 5
- Degraded source warnings: 7
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Santa Clara County (work2future) - https://www.work2future.org/board/ - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.work2future.org/board/']' returned non-zero exit status 28.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - schedule - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.longbeach.gov/edo/talent-workforce/workforce-development-board/']' returned non-zero exit status 28.
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-12T21:56:16.496283-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-13T21:38:57.398214-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 34
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-15T03:58:59.077380-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 3
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 8
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden
- Warning: San Joaquin County WorkNet - schedule - HTTP Error 502: Bad Gateway
- Warning: San Joaquin County WorkNet - agenda - HTTP Error 502: Bad Gateway

## 2026-12-15T23:21:50.613192-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 1
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-16T14:36:55.358873-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-17T11:42:29.995213-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-18T11:44:02.012398-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 1
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-19T11:05:15.889647-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-20T11:17:26.057323-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 35
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-21T14:35:19.702942-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-22T12:49:49.790125-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 36
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 4
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-23T12:38:24.923250-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 37
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 6
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Humboldt County WDB - https://humboldtgov.org/agendacenter - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://humboldtgov.org/agendacenter']' returned non-zero exit status 28.
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Richmond WDB - https://www.richmondca.gov/671/Richmond-WDB - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.richmondca.gov/671/Richmond-WDB']' returned non-zero exit status 28.
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Riverside County WDB - executive - HTTP Error 403: Forbidden

## 2026-12-24T12:37:30.632032-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 31
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 5
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Madera County WDB - executive - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.maderaworkforce.org/wdb/executive-committee-meetings/']' returned non-zero exit status 28.

## 2026-12-25T12:31:12.437587-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-26T11:23:58.141329-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 28
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-27T11:41:44.883488-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 29
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-28T16:10:06.770455-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 29
- Missing agendas within 72 hours: 2
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-29T13:48:42.926578-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 29
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-30T15:42:56.147046-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 27
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 6
- Degraded source warnings: 4
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - agenda,schedule - HTTP Error 403: Forbidden
- Warning: Kern/Inyo/Mono WDB - executive - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2026-12-31T13:21:51.507694-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 21
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 9
- Degraded source warnings: 2
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Review: Santa Clara County (work2future) - https://www.work2future.org/board/ - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://www.work2future.org/board/']' returned non-zero exit status 28.
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

## 2027-01-01T13:40:40.686509-08:00 (dry-run)

- Boards checked: 45
- Meetings found: 26
- Missing agendas within 72 hours: 0
- Agenda notifications sent: 0
- Boards with meeting history: 44 of 45
- Boards with agenda history: 30 of 45
- Failures requiring human review: 8
- Degraded source warnings: 2
- Review: Anaheim WDB - https://www.anaheim.net/AgendaCenter/Workforce-Development-Board-24 - HTTP Error 403: Forbidden
- Review: Contra Costa County WDB - https://contra-costa.legistar.com/Calendar.aspx - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/full-wdb-board - HTTP Error 403: Forbidden
- Review: Kern/Inyo/Mono WDB - https://www.employerstrainingresource.com/wdb/executive-committee - HTTP Error 403: Forbidden
- Review: Kings County WDB - https://www.countyofkingsca.gov/departments/general-services/jto - HTTP Error 403: Forbidden
- Review: Los Angeles City WDB - https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx - Command '['curl', '-L', '--fail', '--silent', '--show-error', '--max-time', '8', '--max-filesize', '26214400', '-A', 'Mozilla/5.0 (compatible; CWA-local-board-meeting-monitor/0.1; +https://calworkforce.org)', '-H', 'Accept: text/html,application/pdf,*/*;q=0.8', 'https://wiblacity.novusagenda.com/agendapublic/meetingsgeneral.aspx']' returned non-zero exit status 7.
- Review: Riverside County WDB - https://rivcoworkforce.org/workforce-development-board - HTTP Error 403: Forbidden
- Review: Riverside County WDB - https://rivcoworkforce.org/executive-committee - HTTP Error 403: Forbidden
- Warning: Long Beach WIN - agenda - robots.txt disallows fetching https://longbeach.primegov.com/api/v2/PublicPortal/ListUpcomingMeetingsByCommitteeId?committeeId=126
- Warning: Los Angeles County WDB - agenda,schedule - HTTP Error 403: Forbidden

