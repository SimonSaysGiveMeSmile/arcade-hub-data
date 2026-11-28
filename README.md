# arcade-hub-data

arcade-hub-data is a GitHub-backed JSON datastore that holds the Cat Run global leaderboard and the game ratings and community submissions for the Arcade Hub / Game Lab browser-games site.

There is no app in this repo: it is data only. Serverless API routes in the game repos read and write these files through the GitHub contents API, so a new score or rating is a commit here and never triggers a redeploy of the games themselves.

## Files

| File | Written by | Contents |
| --- | --- | --- |
| `catrun.json` | [cozy-cat-cafe](https://github.com/SimonSaysGiveMeSmile/cozy-cat-cafe) (`api/_store.js`, `api/scores.js`) | Cat Run leaderboard: `{v, runs, days, total}`. Each run has an id, player name, character emoji, score, a sampled track (`samples`, used for ghost replays) and a timestamp. |
| `community.json` | [arcade-hub](https://github.com/SimonSaysGiveMeSmile/arcade-hub) (Game Lab) | Star ratings per game keyed by anonymous voter id (`ratings`), plus `pending` and `published` community game submissions. |

## How it works

- A game's serverless function (on Vercel) reads the file with the GitHub contents API, updates it, and commits it back. Commit messages describe the write, for example `run cat-xxxx 82m` or `rate SCP-3008 = 4`.
- Writers need two environment variables on their Vercel project: `GH_TOKEN` (contents write on this repo) and `GH_DATA_REPO` (defaults to `arcade-hub-data`). No token is stored here.
- The Cat Run writer caps stored runs, samples and days, so `catrun.json` stays small.

## Related

- Arcade Hub / Game Lab: https://github.com/SimonSaysGiveMeSmile/arcade-hub (live: https://arcade-hub-gilt.vercel.app)
- Cozy Cat Cafe / Cat Run: https://github.com/SimonSaysGiveMeSmile/cozy-cat-cafe
