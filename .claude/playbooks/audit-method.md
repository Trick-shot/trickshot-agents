# How to audit an app before changing it

1. **State check.** List what the owner believes (branches, pull requests, what is live). Open each one and write true, false or could not check, with the proof.
2. **A safe copy.** Run the app from a separate checkout with a fresh sample database. Never use the live server or real people's data.
3. **Split by area.** One pass each for: people's pages, admin, website, phone apps, server and permissions, messages, words and claims, old names, server set-up.
4. **Walk every page** at 1440 and 390 wide, in every language, with normal, empty and slow data. One picture per page.
5. **Read the server code for three things:** who may open or change each record, what money totals are made of, and what is scheduled but never runs.
6. **Write each gap once** in the table below. A gap with no proof is a question, not a gap.
7. **Join repeats.** Several passes find the same fault. Group them before counting.
8. **Rank:** blocks launch (money wrong, data open, cannot finish the main job), hurts users, polish.
9. **Say what was not checked.**

Cheaper model for walking and sorting. Strong model for judging the gaps.

## Empty gap list

| Id | What is wrong | Who it hurts | Rank | Proof (file and line, or picture) | Fix | Needs design |
|---|---|---|---|---|---|---|
| | | | | | | |
