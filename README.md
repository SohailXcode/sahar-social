# Sahar Azan: Instagram queue

Posts in `posts/YYYY-MM-DD/HHMM/` (India time) go out on their own: `1.jpg`, `2.jpg` ... and `caption.txt`.
Several images make one carousel post. A folder with an empty `story` file posts its one 9:16 image as a story (no caption). `.github/workflows/post.yml` checks every 15 minutes and posts what is due
(one per run; more than 3 hours late is skipped). `refresh-token.yml` keeps the Instagram token alive every Monday.

Secrets: `IG_TOKEN` (Instagram token from the Meta app dashboard), `IG_USER_ID` (Instagram account ID),
`GH_PAT` (a GitHub token allowed to update this repo's secrets).
Posts are made in the app repo (tool/film/promo/src/posts) and reviewed before they are queued here.
