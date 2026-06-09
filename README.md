# Rockefeller Habits Checklist

An online assessment of the ten Rockefeller Habits. You score twenty practices from 1 to 10, and the tool shows where you are strong, where the work is, and the one habit worth starting on.

Built for the Scaling Up Masterclass by Performance Coaching & Consulting. Adapted from Scaling Up by Verne Harnish.

## What is in this repo

- `index.html` is the whole assessment. Everything lives in this one file: the questions, the scoring, and the results. No build step, no dependencies to install.
- `.nojekyll` tells GitHub Pages to serve the file exactly as it is.
- `README.md` is this file.

The only thing the page loads from the outside is the DM Serif Display font from Google Fonts. If that ever fails to load, the page falls back to a standard serif and still works.

## Put it on GitHub Pages

1. Create a new repository. A name like `Scaling-Up-Rockefeller-Habits` keeps it in line with the diagnostic tool.
2. Upload the three files in this folder to the repository. You can drag them straight into the GitHub upload screen.
3. In the repository, go to `Settings`, then `Pages`.
4. Under `Build and deployment`, set the source to `Deploy from a branch`. Pick the `main` branch and the `/ (root)` folder. Save.
5. Give it a minute. GitHub will show the live address at the top of the Pages screen.

With the suggested name, the tool will be at:

`https://ohikal26.github.io/Scaling-Up-Rockefeller-Habits/`

## Use your own domain, if you want one

1. In `Settings` then `Pages`, type your domain into the `Custom domain` box and save. GitHub writes a `CNAME` file into the repo for you.
2. At your DNS provider, add a `CNAME` record that points your domain (or subdomain) to `ohikal26.github.io`.
3. DNS can take a while to spread. Check progress at dnschecker.org by looking up your domain. Once it resolves to GitHub, tick `Enforce HTTPS` on the Pages screen.

If you hit the same snag as before, the usual cause is a proxy sitting in front of the record. Turn off any orange-cloud proxying so the CNAME points straight at GitHub.

## How the scoring works

Each of the ten habits has two practices. You score each practice from 1 to 10. A habit's score is the average of its two practices, and your overall score is the average across everything you have scored.

Every score falls into one of five levels:

- 1 to 2, Not in place
- 3 to 4, Getting started
- 5 to 6, Taking shape
- 7 to 8, Working well
- 9 to 10, Fully embedded

The results point you to your lowest habit, because the discipline here is focus. Pick one habit to work on this quarter, not ten.

## Saving and sharing a result

There are no accounts and nothing is stored on a server. As you score, the answers are written into the page link. Copy the link to come back later or to send a result to a coach. The `Copy link to my results` button does this, and `Print / save PDF` produces a clean summary.

## Editing it later

Open `index.html` in any text editor. The questions live in the `HABITS` list near the top of the script. The colors and fonts are set in the `:root` block at the top of the style section. Change a question or a color, save, and re-upload the file.
