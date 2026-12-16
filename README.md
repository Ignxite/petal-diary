# Petal Diary 🌸

A cute, pastel daily journal and to-do list that saves to **your own private GitHub repository**.

## Each day
- ⭐ Rate your day (1–5 stars)
- ☀️ Pick the weather
- 💭 Today's thought, 🏆 biggest win and a new little question every day
- 🎀 Decorate the page with stickers

Also: a scrapbook-style diary, a colour-coded **monthly report**, and little to-dos.

## Use it
1. Create a **private** repo on GitHub (tick "Add a README").
2. Make a **fine-grained token**: Settings → Developer settings → Personal access tokens → Fine-grained tokens. Give it access to only that repo, with **Contents: Read and write**.
3. Open the app, go to the 🎀 **Me** tab, and enter your username, repo name and token.

Your token is stored only in your own browser and is sent only to GitHub. Your entries are saved as `data/journal.json` and `data/tasks.json` in your private repo.

## Host your own copy
Upload `index.html` to a public repo, then go to Settings → Pages → Branch: `main` → Save.
