# JOO IN WORLD — Guide Desk

A small chat page that answers the four questions visitors ask most from [JOO IN WORLD](https://jjangga6113-kopae.wordpress.com/),
then takes a guide request or a note about a page that is wrong or out of date.

- **Live page:** https://jjangga6113-ui.github.io/joo-in-world-bot/
- **Answers:** rule-based, from the published guides (no paid LLM API)
- **Storage:** Supabase `visitor_feedback` table; the public page can only add a note, never read one
- **Sources & admin tooling:** the `work/joo-in-world-bot` folder of the Pickle workspace

Link it from WordPress with a button labelled **💬 Ask a question / Request a guide**.

This repository holds only the static page (`index.html`). Nothing here is edited by visitors.
