# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Kaweerattana Chanapayuck_ |
| **Nickname** | _King_ |
| **Student ID** | _692115003_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| `GET /api/orders` | |
| `GET /api/orders` | 200, the shop |
| `POST /api/orders` | 201, the shop |
| `DELETE /api/orders/1` | 204, the shop |
| `GET /api/orders` | 304, the shop |
| `POST /try.html` | 400, the shop |
| `POST /api/menu/F01` | 404, the shop |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Learned how to do api and some differences between 400 and 404_

## AI-use statement

_I use AI to explain the things I don't understand to help me learn about them_
