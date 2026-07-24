# Z-Library Resource

An OpenClaw skill for searching and downloading ebooks and academic resources from Z-Library via browser automation.

## Key Features

- **Browser Automation Workflow**: Login → Search → Filter → Download, fully documented
- **DiamWall Handling**: Instructions for Z-Library's anti-DDoS CAPTCHA
- **Search Tips**: By title, author, ISBN, DOI, publisher, MD5
- **Filter Support**: Language, year, file format
- **Common Pitfalls**: Email spam folder, domain changes, CAPTCHA handling

## Prerequisites

- OpenClaw with `browser` tool support
- Z-Library account (free registration)
- Credentials stored in local secrets file

## Usage

This skill is designed for OpenClaw agents. The `SKILL.md` file contains the complete procedure.

## Quick Reference

```
browser navigate https://z-library.sk/ → search → filter → download
browser navigate https://z-library.sk/login → login if needed
```