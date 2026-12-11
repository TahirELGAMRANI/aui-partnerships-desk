# AUI Partnerships Desk

B2B partnerships tracker for the AUI Athletics Department: clubs, federations, agencies, universities and suppliers, tracked from prospect to booked camp.

## Open it

**Live version:** https://tahirelgamrani.github.io/aui-partnerships-desk/ (opens in any browser, no account needed)

Or run it from your own copy:

Clone the repo and open `index.html` in any browser. It needs no install and no server.

```bash
git clone https://github.com/TahirELGAMRANI/aui-partnerships-desk.git
cd aui-partnerships-desk
open index.html                 # macOS
# start index.html              # Windows (Command Prompt)
```

## Where data is saved

- **Opened from this folder:** partners are saved in that browser on that laptop only.
- **Opened from the claude.ai artifact link:** partners are saved to a shared database that collaborators see live.

Data does not sync between the two.

## Demo data

The first time the desk opens in a browser, it loads 14 **fictional** Moroccan partners (clubs, federations, agencies, universities, suppliers) so you can try it right away. The demo is set in **July 2026**: all follow-up and camp dates fall in July, and while demo partners are loaded the desk counts follow-ups as of 15 July 2026. They are marked "Demo". Use **Clear demo data** at the top to remove them and start with your own.

## Features

- Summary: open pipeline (MAD), booked camps, win rate, follow-ups due
- 7-stage pipeline, click a stage to filter
- Partner list with search and type/stage filters
- Follow-ups list, overdue in red
- Add, edit and delete partners
- "Preview with example data" when the desk is empty (never saved)
