# Saraswati Future Leaders - work notes
Site: GitHub Pages, flat files, owner uploads from Android phone. Contact: saraswatifutureleaders38@gmail.com
Domain: not bought yet (still github.io). Base URL not confirmed, so canonical, sitemap.xml and ads.txt are NOT added yet.

## Done (24 December 2026)
- 7 posts, each now 400+ words with mistakes list and FAQ
- Pages: Home, About, Contact, Privacy, Terms, Disclaimer (menu + footer links)
- Kannada/English menu switch, logo, Open Graph tags, Article schema on posts, robots.txt
- Contact email set

## To do
1. Buy .in domain, connect to GitHub Pages, enable HTTPS
2. Then add canonical URLs, sitemap.xml (and Sitemap line in robots.txt), Search Console
3. Grow to 25-30 verified posts (official sources only)
4. Cookie/consent notice, ads.txt and ad slots only after AdSense approval
5. Verify on official sites: KSEAB 18 Mar, Yuva Nidhi rules, crop insurance dates for the owner's district

## Admin panel (added 24 Dec 2026)
- admin.html (not linked, noindex): login with GitHub fine-grained token (stored only in the owner's phone browser), write article, photo upload, preview, draft, publish.
- Publish = commits to GitHub: new article page, optional images/<slug>.jpg, and a new card in index.html (inserted after the "ADD EACH NEW UPDATE HERE" comment in index.html - do not delete that comment).
- The page template is embedded inside admin.html. If the menu/header/footer changes, Claude must rebuild admin.html.
- Publish needs 3 ticks: official link added, dates matched on official site, article read.
- Token setup (owner): GitHub > Settings > Developer settings > Fine-grained tokens > only this repo > Contents: Read and write > 90 days.
- 24 Dec 2026: admin token is now kept in sessionStorage (removed when browser closes) unless "yaad rakho" is ticked; auto logout after 15 minutes idle. Token advice: 30 days expiry, one repo only.
- Repo name is karnataka-student-updates-site (owner mallushivashimpi-oss). Site URL has the repo name in the path.
