# Seattle Career and AI Events

This project publishes regularly updated reports of career, AI, software, and technical networking events relevant to the Seattle area. Reports are now available as a readable webpage, with day navigation and a mobile-friendly layout.

**[Read the latest report on the website → events.jimmytsai.org](https://events.jimmytsai.org/)**

The website is hosted on **GitHub Pages** and uses **events.jimmytsai.org** as its custom-domain alias. Markdown versions and past reports remain available below.

- [Latest report: December 28, 2026–January 24, 2027 — completed with source gaps](reports/2026-12-27%20-%20Career%20AI%20Events%20for%20December%2028%E2%80%93January%2024.md)
- [December 27 source audit and run summary](reports/2026-12-27%20-%20Run%20Summary.md)
- [Previous report: December 21, 2026–January 17, 2027 — completed with source gaps](reports/2026-12-20%20-%20Career%20AI%20Events%20for%20December%2021%E2%80%93January%2017.md)
- [December 20 source audit and run summary](reports/2026-12-20%20-%20Run%20Summary.md)
- [Previous report: December 14, 2026–January 10, 2027 — completed with source gaps](reports/2026-12-13%20-%20Career%20AI%20Events%20for%20December%2014%E2%80%93January%2010.md)
- [December 13 source audit and run summary](reports/2026-12-13%20-%20Run%20Summary.md)
- [Previous report: December 7, 2026–January 3, 2027 — completed with source gaps](reports/2026-12-06%20-%20Career%20AI%20Events%20for%20December%207%E2%80%93January%203.md)
- [December 6 source audit and run summary](reports/2026-12-06%20-%20Run%20Summary.md)
- [Previous report: November 30–December 27, 2026 — completed with source gaps](reports/2026-11-29%20-%20Career%20AI%20Events%20for%20November%2030%E2%80%93December%2027.md)
- [November 29 source audit and run summary](reports/2026-11-29%20-%20Run%20Summary.md)
- [Previous report: November 23–December 20, 2026 — completed with source gaps](reports/2026-11-22%20-%20Career%20AI%20Events%20for%20November%2023%E2%80%93December%2020.md)
- [November 22 source audit and run summary](reports/2026-11-22%20-%20Run%20Summary.md)
- [Previous report: November 16–December 13, 2026 — completed with source gaps](reports/2026-11-15%20-%20Career%20AI%20Events%20for%20November%2016%E2%80%93December%2013.md)
- [November 15 source audit and run summary](reports/2026-11-15%20-%20Run%20Summary.md)
- [Previous report: November 9–December 6, 2026 — completed with source gaps](reports/2026-11-08%20-%20Career%20AI%20Events%20for%20November%209%E2%80%93December%206.md)
- [November 8 source audit, run summary and event record links](reports/2026-11-08%20-%20Run%20Summary.md)
- [Previous report: November 2–29, 2026 — PARTIAL; ingestion and coverage audit incomplete](reports/2026-11-01%20-%20Career%20AI%20Events%20for%20November%202%E2%80%93November%2029.md)
- [Previous report: October 26–November 22, 2026 — updated; completed with source gaps](reports/2026-10-25%20-%20Career%20AI%20Events%20for%20October%2026%E2%80%93November%2022.md)
- [Previous report: October 19–November 15, 2026 (generated October 18)](reports/2026-10-18%20-%20Career%20AI%20Events%20for%20October%2019%E2%80%93November%2015.md)
- [October 18 source audit and run summary — completed with source gaps](reports/2026-10-18%20-%20Run%20Summary.md)
- [Previous report: October 12–November 8, 2026 (generated October 11)](reports/2026-10-11%20-%20Career%20AI%20Events%20for%20October%2012%E2%80%93November%208.md)
- [Previous corrected report: October 5–November 1, 2026 (generated October 6)](reports/2026-10-06%20-%20Career%20AI%20Events%20for%20October%205%E2%80%93November%201.md)
- [Previous report: October 5–November 1, 2026 (generated October 4)](reports/2026-10-04%20-%20Career%20AI%20Events%20for%20October%205%E2%80%93November%201.md)
- [Previous report: September 28–October 25, 2026 (generated September 27)](reports/2026-09-27%20-%20Career%20AI%20Events%20for%20September%2028%E2%80%93October%2025.md)
- [Earlier report: September 28–October 25, 2026 (generated September 24)](reports/2026-09-24%20-%20Career%20AI%20Events%20for%20September%2028%E2%80%93October%2025.md)
- [Earlier report: September 21–October 18, 2026](reports/2026-09-24%20-%20Career%20AI%20Events%20for%20September%2021%E2%80%93October%2018.md)

## Website

The latest report is automatically rendered from Markdown into HTML and published to **[events.jimmytsai.org](https://events.jimmytsai.org/)** using GitHub Actions and GitHub Pages.

The custom-domain alias points to GitHub Pages through the DNS CNAME `events` → `jtsai24.github.io`; GitHub Pages maps `events.jimmytsai.org` to this repository's website. Squarespace manages the domain's DNS, while GitHub hosts the webpage.

See the [website publishing and custom-domain guide](docs/website-publishing.md) for the pipeline, local preview, DNS setup and troubleshooting (issues [#1](https://github.com/jtsai24/automated_event_pulling/issues/1) and [#2](https://github.com/jtsai24/automated_event_pulling/issues/2)).

Report commits automatically trigger `.github/workflows/pages.yml`, which runs `python scripts/build_site.py` and publishes the generated `docs/` folder. To preview locally, run the same command and open `docs/index.html`. The generator uses only public Markdown reports; it does not access Notion or private notes.

## Special event guides

- [Seattle AI Week 2026: complete event timetable, Opening Reception, AI Summit, and overlapping events](reports/2026-10-10%20-%20Seattle%20AI%20Week%202026%20Complete%20Event%20Timetable.md)

## Project references

- [Event sources](SOURCES.md)
- [Conference sources](CONFERENCE_SOURCES.md)

The current event database is maintained in Notion. Public reports are generated from that database and committed here.

The weekly event pull scans active sources with a priority of **80 or higher**. See [AGENTS.md](AGENTS.md) for the complete workflow and reporting instructions.

The latest dated report is linked above; older reports remain in `reports/`.


