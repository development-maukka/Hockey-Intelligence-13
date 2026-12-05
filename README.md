# Hockey Intelligence 13 — 0.5.6
Development Maukka

Personal NHL, National League and Liiga dashboard. European statistics use sportsdataverse 0.2.0b1 with the official National League and Liiga sources; install it for local runs. SIHF public access is discontinued. European news, transfer and injury reports show dated source headlines from swisshockeynews.ch and Jatkoaika, with SuomiKiekko as the Liiga fallback. Injury reports are not a current absence register; source text remains in its original language. European data failures do not block the NHL update. Enable Settings > Pages > GitHub Actions, optionally add repository secret GROQ_API_KEY, then manually run Update NHL dashboard. Public Pages is publicly accessible. No API key is sent to the browser. Scheduled runs use Swiss local time and may be delayed. ESPN news, transactions and injuries are collected automatically, subject to endpoint availability. Source text is displayed in its original language. Salary cap uses the public CC0 nhl-contracts mirror at EyeWall Analytics; estimates are not official cap space. Transfer rumours are labelled separately from other contract reports. Finnish players are matched by current roster birth country. SVG icon and PWA manifest included; offline support not implemented.

Scheduled collection uses Europe/Zurich, including automatic summer/winter time changes: 02:37, 03:37, 04:17, 04:37, 06:17, 07:17, 12:17, 18:17 and 22:17. Early runs aim to make a same-morning snapshot available by 05:00; GitHub Actions does not guarantee a start or completion deadline and can delay or drop scheduled events. Later runs continue to collect games still in progress overnight. Publication allows artifact metadata to settle, retries a failed deployment twice, and verifies that the public data timestamp matches the newly collected snapshot. A run is successful only after that public check passes. Deployment retries reuse the collected snapshot rather than requesting new AI briefings.

Local use: python3 -m pip install 'groq>=0.30,<2', then python3 update.py, then python3 -m http.server 8000 --directory site.

Changelog:
- 0.5.6: Fixed National League and Liiga game dates to use European day–month format.
- 0.5.5: Updated National League and Liiga games to show home teams first with centred team headings.
- 0.5.4: Fixed app installation options in settings.
- 0.5.3: Added app installation options and a dismissible installation suggestion.
- 0.5.2: Added goals in scoring order with scorers and assists for all leagues.
- 0.5.1: Fixed missing Liiga scoring leaders.
- 0.5.0: Added National League and Liiga game statistics, rosters and recent results. Added team logos across National League and Liiga views.
- 0.4.0: Added NHL game statistics, team rosters and recent results. Added team logos to NHL games and form guide.
- 0.3.9: Corrected the final game status. Improved National League tables on phones.
- 0.3.8: Added today’s NHL games and pregame odds.
- 0.3.7: Added National League and Liiga news, transfer reports and injury updates.
- 0.3.6: Fixed National League and Liiga scores, standings and player statistics.
- 0.3.5: Improved browser shortcut icons.
- 0.3.4: Added a language selector in settings.
- 0.3.3: Improved briefing language and factual accuracy.
- 0.3.2: Added settings for theme and followed leagues.
- 0.3.1: Added NHL salary cap estimates and a National League medical report link.
- 0.3.0: Added National League and Liiga sections.
- 0.2.1: Added team logos to news, transactions and injury reports.
- 0.2.0: Added division standings, news, transactions and injury reports.
- 0.1.5: Redesigned the interface and made daily briefings easier to read.
- 0.1.4: Improved AI briefing reliability.
- 0.1.3: Automatically selects an available AI model and switches to a fallback when needed.
- 0.1.2: Official Groq Python SDK, safe HTTP status diagnostics and workflow syntax check.
- 0.1.1: Groq model availability, safe HTTP diagnostics, per-run token counts and localized status panel.
- 0.1.0: Initial release.

NHL matchdays use America/New_York; tip-off dates and times display in device local time. The new Today & odds view uses NHL schedules and optional ESPN scoreboard DraftKings two-way pregame moneylines converted to decimal. This market includes overtime and shootouts ([provider rules](https://sportsbook.draftkings.com/help/general-betting-rules/general-rules)). Only matching start times and both team identities are joined; missing quotes never become estimates. Opening, live, spread and regulation-only markets are not substituted. Retrieved time is collection time, since the feed does not supply a quote update time. Data follows scheduled dashboard updates and is not a live betting feed. After start, pregame prices are hidden. Current and following NHL matchdays are collected to support midnight rollover; missing current-day data is shown explicitly.


Version 0.4.0 adds NHL-only detail snapshots. Game scores open NHL box scores with team shots, skater statistics and goalie statistics. Team names in every standings mode open current rosters, including goalies. Form records open up to ten most recent completed regular-season games, matching the standings context; overtime and shootout losses remain distinct from regulation losses. Team logos use NHL asset URLs, with team text retained if an image fails. All details update with the existing scheduled collection; they are not live queries. Each detail source fails independently, without substituting empty success or made-up results. Cached boxes from the existing previous-day collector are reused.


Version 0.5.0 extends game statistics, rosters and last-ten results to National League and Liiga. European rosters list season-registered players; they are not a matchday lineup or a live transfer register. Liiga player shots are shot attempts, separately labelled from team shots on goal. Final game boxes are cached for up to 24 hours, with score corrections invalidating the cache. The cache is not part of the deployed site or source archive.

Version 0.5.2 adds verified chronological goal summaries before player statistics in all three leagues. Elapsed game time is shown consistently. Shootout decisions are separate from assisted goals, and missing or inconsistent source events display an unavailable message without hiding player statistics. NHL summaries use gamecenter landing data; National League uses game actions; Liiga uses goal events, excluding unsuccessful penalty shots.

Version 0.5.3 adds an installation option in Settings and a dismissible suggestion from the second browsing session. Reloads and language changes within the same tab session do not count as new visits. Dismissal is stored in localStorage and shared across tabs on the same origin; clearing site data resets it. Storage failures suppress the suggestion but preserve manual installation help. Supported browsers can supply a one-use native prompt; Firefox Android, Safari and other browsers receive manual instructions. Installed display modes and the appinstalled event hide installation controls. Browsers do not expose a universal cross-session installed-app detection API, so opening an already installed site in a regular tab can still show manual installation help. No offline cache or service worker is introduced.

Version 0.5.5 displays National League and Liiga matchups and scores home-first, including game details, scoring summaries and recent results. NHL keeps away-first presentation. Team headings in compact European game tables are centred over the logos and team names. Source home/away identities and statistics are unchanged.
