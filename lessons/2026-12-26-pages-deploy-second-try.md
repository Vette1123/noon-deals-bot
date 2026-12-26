# The Pages deploy tries twice

## What
15 runs went red on "No artifacts named github-pages were found", seconds after the upload had
succeeded. The deploy now waits 20 s and tries once more. The WARP install retries dropped
downloads (two red runs), both jobs have a time limit, and the Pages actions are on their
current versions.

## Mistakes
- None in the fix. The red runs had been read as "GitHub is down" since November, because the
  error message says to check githubstatus.com.

## What worked
Grouping three months of failures by step. Two causes were outside the bot. The third, "0 products
found", is the bot's own answer when a category ends, so it stays red.

## Rules
- A deploy right after an upload gets a second try.
- Do not start this workflow by hand to test it: every run posts to Telegram and Facebook.
