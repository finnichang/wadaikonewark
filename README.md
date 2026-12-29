# Wadaiko Newark website

Static website for Wadaiko Newark, part of the Adult School in the Newark
Unified School District. Hosted on GitHub Pages at wadaikonewark.org.

## Status of this branch

Branch `website-pages-cms` holds the refined website for Finni's review,
rebuilt Dec 29, 2026 from the Muse Library version. The live site on
`main` is still a temporary redirect to the Newark Adult course page.
Nothing on this branch is live until the pull request is merged to
`main`, which happens only with Finni's approval.

## How the site is put together

Content editing is separate from layout, so group leaders can change
words and photos without touching design:

- `index.html` and `404.html` are the whole site (identical copies):
  landing page with Home, About (nested under Learn more, auto-expanding
  from the nav), Classes, Performance, and Get in touch sections, plus a
  Taiko glossary page. Design, colors, layout, and navigation live here
  and are locked. The favicon is inlined in these files.
- `content/site.json` holds the 35 leader-editable fields: announcement,
  hero and About words, class days, times, session length and price,
  youth times, upcoming and past performance words, booking words,
  contact name, phone, address, class times summary, Taiko page opening,
  and five photo slots with descriptions. The page loads this file when
  it opens; the text built into `index.html` is the fallback if the file
  cannot load, so the site still reads correctly either way.
- `assets/uploads/` holds the photos. New photos uploaded through the
  editor land here too.
- `.pages.yml` tells Pages CMS which fields to show, with plain-language
  labels. Only safe fields are exposed; design is not editable there.
  Its field list matches `content/site.json` keys exactly.
- `CNAME` keeps wadaikonewark.org pointed at GitHub Pages. Do not delete.
- `LEADER-INSTRUCTIONS.md` is the one-page guide for group leaders.

## Preview before publishing

Serve the folder over HTTP, then open the local address:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` as a file (file://) shows the fallback text only,
because browsers block loading `content/site.json` from a file. Always
preview over HTTP.

GitHub Pages serves only the branch chosen in Settings, which stays
`main` until publishing, so this branch has no public preview URL.

## Editing with Pages CMS

1. Go to https://app.pagescms.org and sign in.
2. Open this repository and choose the `website-pages-cms` branch while
   the site is in review, or `main` after publishing.
3. Open "Website words and photos", change the words or pick a photo,
   and Save. Each save is a commit; GitHub Pages republishes in about a
   minute when the edited branch is the published one.
4. Leaders are invited by email and do not need GitHub accounts. Only
   the fields in `.pages.yml` are visible to them.

## Publishing (Finni)

1. Review the pull request from `website-pages-cms` to `main`.
2. Merge it. This replaces the redirect `index.html` and `404.html`
   with the website. `CNAME` is unchanged, so wadaikonewark.org keeps
   working with HTTPS.
3. Wait a minute, then check https://wadaikonewark.org and
   https://www.wadaikonewark.org, including Classes, Performance
   booking, and the registration link.
4. Connect Pages CMS to this repository, make one test edit end to end
   (save, commit, republish), then invite leaders by email and walk
   through one practice edit using `LEADER-INSTRUCTIONS.md`.

To undo publishing, revert the merge commit on `main`; the redirect
returns.

## Ownership

Built under Finni's accounts for now. When everything is done, ownership
migrates to wadaikoweb@gmail.com: this repository, the
wadaikonewark.org domain, and Pages CMS manager access, after verifying
who controls that account. Finni stays on as a collaborator until
leaders confirm they can sign in and edit.
