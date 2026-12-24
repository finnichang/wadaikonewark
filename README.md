# Wadaiko Newark website

Static website for Wadaiko Newark, part of the Adult School in the Newark
Unified School District. Hosted on GitHub Pages at wadaikonewark.org.

## Status of this branch

Branch `website-pages-cms` holds the new website for review. The live site
on `main` is still a temporary redirect to the Newark Adult course page.
Nothing on this branch is live until it is merged to `main`.

## How the site is put together

- `index.html` is the whole site: five pages (Home, About, Performance,
  Taiko, Out and about) plus Classes and Get in touch sections on the home
  page. Design, colors, layout, and navigation live here and are locked.
- `content/site.json` holds the words and photo choices leaders may edit:
  announcement, class days and times, price, contact name, phone, address,
  page paragraphs, and four photo slots with descriptions. The page loads
  this file when it opens; the text built into `index.html` is the fallback
  if the file cannot load.
- `assets/uploads/` holds the photos. New photos uploaded through the
  editor land here too.
- `.pages.yml` tells Pages CMS which fields to show, with plain-language
  labels. Only safe fields are exposed.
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

On GitHub, this branch can also be previewed with a pull request, but
GitHub Pages serves only the branch chosen in Settings, which stays `main`
until publishing.

## Editing with Pages CMS

1. Go to https://app.pagescms.org and sign in.
2. Open this repository and choose the `website-pages-cms` branch while the
   site is in review, or `main` after publishing.
3. Open "Website words and photos", change the words or pick a photo, and
   Save. Each save is a commit; GitHub Pages republishes in about a minute
   when the edited branch is the published one.
4. Leaders are invited by email and do not need GitHub accounts. Only the
   fields in `.pages.yml` are visible to them.

## Publishing (Finni)

1. Review this branch locally or in a pull request.
2. Make sure the photos in `assets/uploads/` are present on the branch.
3. Merge `website-pages-cms` into `main`. This replaces the redirect
   `index.html` and `404.html` with the website. `CNAME` stays as is, so
   wadaikonewark.org keeps working with HTTPS.
4. Wait a minute, then check https://wadaikonewark.org and
   https://www.wadaikonewark.org.
5. Invite leaders in Pages CMS by email and walk through one practice edit
   using `LEADER-INSTRUCTIONS.md`.

To undo publishing, revert the merge commit on `main`; the redirect returns.

## Ownership

Built under Finni's accounts for now. When everything is done, ownership
migrates to wadaikoweb@gmail.com: this repository, the wadaikonewark.org
domain, and Pages CMS manager access, after verifying who controls that
account. Finni stays on as a collaborator until leaders confirm they can
sign in and edit.
