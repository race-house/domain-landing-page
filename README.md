# race.house

Static GitHub Pages site for [https://race.house](https://race.house).

No build step. The site is `index.html`, `style.css`, and the files in `assets/`.

## What’s on the page

- Jeremy Clarkson’s line, **“I believe in speed. And power.”**, with the YouTube clip embedded to start at 0:51 (`https://youtu.be/4n91tUoUWSo`).
- A freeze frame of Eisen mid-freefall, taken from [this Frieren clip](https://youtu.be/JU0d_PvRCz0) at **21.000 seconds**. Alternate frames (including the cliff-drop with Frieren and Himmel) are in `../race-house-frames/` if you want to swap the still.

## Deploy to GitHub Pages

GitHub is not connected from this checkout yet. When you are ready:

1. Create a new GitHub repository (public, unless you are using GitHub Pro/Team/Enterprise with private Pages).
2. Add it as the remote and push this `main` branch:

   ```bash
   git remote add origin git@github.com:<your-user>/<your-repo>.git
   git push -u origin main
   ```

3. In the repo on GitHub: **Settings → Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save.
4. Under **Custom domain**, enter `race.house` and save.
   This checkout already has a `CNAME` file containing `race.house`. If GitHub writes one when you save the domain, pull that commit before you push again so you do not overwrite it.
5. After DNS is in place (below), check **Enforce HTTPS**. The checkbox can take up to 24 hours to become available once the domain resolves and the certificate is issued.

### DNS

Add the custom domain in the GitHub Pages settings **before** you point DNS at GitHub, so nobody else can claim the domain first. Prefer verifying the domain in the organization or account settings if you can.

**Apex (`race.house`)** — create all four `A` records and all four `AAAA` records (GitHub’s published Pages addresses, confirmed from [GitHub’s custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) on 5 Dec 2026):

| Type | Name | Value |
| ---- | ---- | ----- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

Keep the `A` records even if you add `AAAA`. If your DNS host offers `ALIAS` or `ANAME` for the apex, you may point `@` at `<your-user>.github.io` instead of the A/AAAA set — do not mix both approaches.

**`www`** — create a `CNAME` record:

| Type | Name | Value |
| ---- | ---- | ----- |
| CNAME | `www` | `<your-user>.github.io` |

Point `www` at `<your-user>.github.io` (the user or org site), **not** at `<your-user>.github.io/<repo>` and not at the `*.pages.github.io` hostname shown in the Pages settings. GitHub will redirect between the apex and `www` once both records are in place.

Do **not** add a wildcard (`*.race.house`); that opens the domain to takeover.

Propagation can take up to 24 hours. Check with:

```bash
dig race.house +noall +answer -t A
dig race.house +noall +answer -t AAAA
dig www.race.house +nostats +nocomments +nocmd
```

The apex answers should match the addresses above.
