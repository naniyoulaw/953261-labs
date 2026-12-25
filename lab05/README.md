# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Siripong Wathisanon_ |
| **Nickname** | _Tonmai_ |
| **Student ID** | _692115039_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| /menu | menu.ejs|titl,home |
| /menu/:id | item.ejs | title,item|
| /about | about.ejs | title,shop
|other route | 404.ejs | title 

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_
<% %> code run but not showing suit for do things like if,else
<%= %> for display value as text
<%- %> can only ue for include,best use for want to make the same layout in every page

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
guide task6 and task3
