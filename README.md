# noutgo

The software behind [noutgo.uz](https://noutgo.uz), a used-laptop shop in Tashkent. Customers browse, order and ask questions in Telegram or on the website, and most of the daily routine runs by itself.

![noutgo.uz home page](home.png)

This repository is an overview of the project and does not include the source code.

## What it does

- **Mini App:** a catalog inside Telegram with laptop comparison, orders and referral rewards
- **Website:** the same stock on noutgo.uz in Uzbek, Russian and English, with sign-in through Telegram
- **Channel automation:** a pinned table of laptops on sale that updates when stock or prices change
- **AI assistant:** answers customer questions from the live product list and passes buying, delivery and warranty questions to a person
- **Owner tools:** orders, price offers, reports and errors sorted into topics in one Telegram group

## Built with

- TypeScript on Supabase Edge Functions
- Supabase Postgres
- Telegram Bot API and Mini Apps
- HTML, CSS and JavaScript for the Mini App
- Cloudflare Workers for the website
- Gemini and Claude for the assistant

## Try it

- Website: [noutgo.uz](https://noutgo.uz)
- Bot and Mini App: [@noutgo_robot](https://t.me/noutgo_robot)
- Channel: [@noutgo_uz](https://t.me/noutgo_uz)
