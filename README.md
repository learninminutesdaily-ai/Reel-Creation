# Daily Instagram Reel

## 1. Upload to GitHub
Create a **private** repository and upload everything here, including the hidden `.github` folder.

## 2. Instagram access
1. Link your Instagram Business account to a Facebook Page.
2. At developers.facebook.com create a Business app and add Instagram API (with Facebook Login).
3. Generate a token with `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`.
   For unattended use, get a long-lived Page token or a Business system user token.
4. Get your Instagram user ID: call `me/accounts?fields=instagram_business_account` in Graph API Explorer.

## 3. GitHub settings (Settings > Secrets and variables > Actions)
- Secrets: `IG_TOKEN`, `IG_USER_ID`
- Variables: `AUTO_PUBLISH` = `true` (only after testing); optional `GRAPH_VERSION`

Never put the token in a file.

## 4. Test
Actions > Daily Reel > Run workflow, topic `examples/part1`, publish off.
Download the `reel` artifact and watch it.

## 5. Add topics
Create `queue/002-part2/` with images `01.png`, `02.png`... and `topic.json`
(copy the format in `examples/part1`; one script line per image). Folders post in name order.

If a run fails, check Instagram before rerunning, so you don't post twice.
