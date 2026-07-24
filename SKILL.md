---
name: "z-library-resource"
description: "Z-Library resource search and download skill: quickly search, filter, and download ebooks and academic resources via browser automation."
---

# Z-Library Resource Retrieval

## Account Setup

| Item | Content |
|------|------|
| Primary Site | `z-library.sk` |
| SSO Login Portal | `singlelogin.re` |
| Registration | Free account (10 books/day); Premium available |
| Login Persistence | Browser cookie-based; persists across sessions |

> ⚠️ **Credentials**: Store Z-Library credentials in a local secrets file (e.g., `~/.openclaw/secrets/z-library-password.txt`). Never commit credentials to version control.

## Workflow

### 1. Login

When login is needed:
1. Open `https://z-library.sk/login` via browser
2. Fill email and password (read from local secrets file)
3. Click "Log In"
4. If DiamWall CAPTCHA (slider verification) appears, refresh page or retry

**Login state is typically persistent** — no need to re-login within browser cookie validity period.

### 2. Search Books

#### General Search
1. Open `https://z-library.sk/` via browser
2. Enter keywords in the search box (title / author / ISBN / DOI / publisher / MD5)
3. Press Enter or click "Search"
4. Browse search results

#### Full-Text Search
1. On the homepage, switch to the "Full-Text Search" tab
2. Enter keywords to search within book contents

#### Search Tips
- **By title**: Enter the book title directly
- **By author**: Enter the author name
- **By ISBN**: Paste the ISBN directly
- **Combined**: Author + title keywords

### 3. Filter Results

Search results page supports filtering by:
- Language
- Year
- File format (PDF / EPUB / MOBI / DJVU, etc.)
- Extension

**Preference order**: PDF > EPUB > MOBI. Evaluate by file size and download count.

### 4. Download Books

1. Click the target book in search results
2. On the book detail page, click the download button
3. Select the desired format (PDF/EPUB/MOBI)
4. Wait for download to complete

**Notes**:
- Unregistered users have daily limits (typically 5-10 books)
- Premium users get unlimited speed
- Downloaded files save to the browser's default download directory

### 5. Favorites & Management

- Click ❤️ on the book detail page to add to Favorites
- Downloaded/favorited books automatically appear in "My Library"
- Custom Tags can be added for categorization
- Booklists can be created for organizing collections

### 6. Book Upload

To upload books:
1. Click the share button (📤 icon) in the navigation bar
2. Upload the file
3. Fill in book metadata (title, author, ISBN, etc.)

## Common Issues & Pitfalls

### DiamWall DDoS Protection
- Z-Library uses DiamWall for DDoS protection
- Slider CAPTCHA may appear on first visit or frequent requests
- Solution: Refresh the page and retry, or wait a few minutes
- Slider CAPTCHA can sometimes block browser automation; may require manual handling

### Email Verification
- Z-Library verification emails are often routed to the **Spam folder** by Gmail
- Registration and password reset scenarios require checking the Spam folder
- Sender appears as "Library," subject "Your confirmation code:"

### Site Availability
- Z-Library domains may change due to legal reasons
- Common domains: `z-library.sk`, `singlelogin.re`, `1lib.sk`
- Official social channels for latest domains:
  - X (Twitter): `@Z_Lib_official`
  - Mastodon: `@Z_Lib_official@mastodon.social`
  - Telegram: Search Z-Library official channel

### Network Environment
- Access to Z-Library may require a proxy depending on your region
- Ensure proxy service is running if needed

## Typical Usage Scenarios

### Scenario 1: "Find 'Atomic Habits' for me"
```
1. Open z-library.sk via browser
2. Search "Atomic Habits"
3. Confirm login status (login if needed)
4. Filter English PDF version
5. Download to local → deliver to target
```

### Scenario 2: "Find the latest books on machine learning"
```
1. Open z-library.sk
2. Search "machine learning"
3. Sort by year descending
4. Filter results from the last 2 years
5. List top 5-10 for selection
6. Download selected items
```

### Scenario 3: ISBN provided
```
1. Enter ISBN directly in the search box
2. Precisely locate the target book
3. Select format and download
```

## Collaboration with Other Skills

| Scenario | Collaborating Skill |
|------|----------|
| Proxy access required | Confirm proxy service is running |
| Deliver to chat/channel | Use `message` tool with media attachment |
| Complex web interaction | Use `browser` tool (host mode) |
| Browser login expired | Use Chrome user profile to maintain login |

## Quick Reference

```
# Quick search (when browser is logged in)
browser navigate https://z-library.sk/ → fill search term → Enter

# Quick login
browser navigate https://z-library.sk/login → fill email/password → click Log In

# View My Library
browser navigate https://z-library.sk/profile#tags

# Read credentials
read <local-secrets-path>/z-library-password.txt
```