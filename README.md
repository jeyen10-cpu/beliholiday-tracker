# Beli Holiday: Road to 1,000 vendors

A one-page tracker for signing up 1,000 vendors in six months. Log each day's calls and signups, and the page works out progress and revenue.

## Files

- `index.html`: the whole page (layout, styles and code)
- `logo.png`: the Beli Holiday logo

Keep both files in the same folder. There is nothing to install or build.

## Put it online with GitHub Pages

1. Upload the files to the top level of a repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder.
4. Save. GitHub shows the page's address after a minute or two.

## Where the data is saved

Entries are saved in the browser they were typed in. They are not uploaded to GitHub, and they do not appear on other phones or computers. Clearing the browser's site data deletes them.

To share one log between people, replace `localStore()` in `index.html` with a hosted database.

## Change the plan

Edit the `DEF` line near the top of the script in `index.html`:

| Setting | Meaning | Now |
|---|---|---|
| `start` | First day of the plan | `2027-01-04` |
| `months` | New vendors to sign each month | `167, 167, 167, 167, 166, 166` |
| `days` | Working days a week | `5` |
| `p1` | Monthly price for a vendor's first two months (RM) | `150` |
| `p2` | Monthly price from a vendor's third month (RM) | `500` |

The main goal and the "What each vendor pays" section are plain text in the page, so change those by hand too.
