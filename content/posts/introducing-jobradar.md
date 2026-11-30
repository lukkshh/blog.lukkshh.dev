---
title: "Introducing JobRadar"
date: 2026-11-30
description: "Building a tool to collect and search job vacancies from Georgian employment sites."
tags: ["JobRadar", "Python", "Georgia", "Projects"]
---

I’m building JobRadar to make it easier to collect and search job vacancies from Georgian employment sites in one place. I started with a practical goal: spend less time checking different boards and make it easier to find roles that match what I’m looking for, especially in IT.

JobRadar is a Python 3.13 application managed with `uv`. It has a command-line interface, source-specific collectors for Jobs.ge and FindJobs.ge, and a database for storing vacancies. The default local database is SQLite; PostgreSQL is also supported when explicitly configured. The code uses Playwright to read Jobs.ge’s rendered pages, and BeautifulSoup and Pydantic for parsing and structuring vacancy data. It keeps Georgian text intact, adds category and technology labels, and identifies possible duplicates without merging listings automatically.

There is also a local search interface and an optional desktop client for browsing saved vacancies. GitHub Actions currently runs the project’s CI checks.

Working on JobRadar has taught me that each job site needs its own extraction rules, and that access policies matter as much as whether a page can be loaded. I also want to keep the original source link and text so a vacancy can be checked at the site where it was posted.

Next, I plan to add job alerts. I want to search for specific roles or employers and receive a Discord notification when a matching vacancy appears. I plan to use GitHub Actions to run those searches automatically. That notification workflow is still planned work; it is not part of JobRadar yet.
