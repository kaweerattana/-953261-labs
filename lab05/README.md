# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Kaweeratana Chanapauck_ |
| **Nickname** | _King_ |
| **Student ID** | _692115003_ |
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
| `/menu (also ?category=drink)` | `menu.ejs` | `title, items` |
| `/menu/:id` | `item.ejs` | `title, item` |
| `/menu/:id with an unknown id (status 404)` | `404.ejs` | `title` |
| `/about` | `about.ejs` | `title, shop` |
| `any other address (status 404)	` | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Learn how to use partial; the reason is to decrease the unnecessary lines _

## AI-use statement

_I use AI to point out where I erorr and let it explain the reason to me and also help me understand more _
