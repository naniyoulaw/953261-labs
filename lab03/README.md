# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Siripong Wathisanon_ |
| **Nickname** | _Tonmai_ |
| **Student ID** | _692115039_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

<<<<<<< Updated upstream

## What I learned today
=======
>>>>>>> Stashed changes

## What I learned today
        
_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_
first await(fetch) is for response and second await(res.json) is for read and parse data,if it fail it should show an error message

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Explain how to use await and find menu.json file,and use for guide task5,8,and guide for main.js task