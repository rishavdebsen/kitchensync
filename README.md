# KitchenSync (hackathon prototype, DEMO)

One kitchen, no daily chasing. A voice-first grocery assistant for Indian households with a cook: the cook speaks ingredient requests in Hindi/Hinglish, the app confirms by voice, checks stock, compares a basket across simulated stores, and places simulated orders - immediately or scheduled - within the owner's wallet and spending rules.

Everything is simulated: stores (Instamart, Zepto, Blinkit stand-ins), prices and the wallet are fictional DEMO data. No real orders, no real money, no real keys.

## Run it

    docker compose up

Then open http://localhost:3000 - the app shows its main screen. No `.env` file and no keys are needed.

A GitHub Actions workflow (`.github/workflows/verify.yml`) verifies clean startup on every push: it builds the image, runs `docker compose up`, and checks the app answers on port 3000 with no keys and no env file.

Without Docker, just open `index.html` in Chrome (voice input needs Chrome; everything else works without a mic through the tap-to-pick fallback).

## What works in the demo

- Cook screen: one mic button (Web Speech API), cook's language selectable between Hindi/Hinglish (`hi-IN`) and English (`en-IN`) - other languages are a design goal, not in this prototype. Transcript, spoken read-back, voice correction that changes only the named item ("nahi, ek kilo pyaaz" keeps the rest of the list), spoken undo ("pichla change wapas karo"), on-screen Undo.
- Hinglish parser: "aadha kilo paneer aur do kilo pyaaz chahiye", "doodh khatam", "ek kilo pyaaz bacha hai", "kal rajma banana hai" (recipe request: recipe totals minus stock, once).
- Ambiguity: items spoken without a quantity are asked back aloud, never guessed.
- Noise/failure: low-confidence or failed recognition twice shows the tap-to-pick item fallback.
- Ordering: basket priced at three simulated stores including delivery fee and minimum order; cheapest total wins. Owner rules: auto-approve limit, monthly budget, automatic ordering off until enabled. Above the limit, the owner approves on the Owner screen. Identical repeat baskets are blocked as duplicates. Low wallet or over-budget orders are blocked, not placed.
- Scheduling: pick a date and time; while the app is open, a timer fires due orders and re-checks price, stock, wallet and budget first - if anything changed, the order goes back for owner approval instead of firing. Scheduled orders can be cancelled before they fire. "Run scheduled now" is a labelled test control that ignores the clock.
- State persists in the browser (localStorage): stock, wallet, rules, orders and the dish plan survive reload.
- Wallet: demo funds only, top-up adds demo funds, low balance blocks orders.
- Monthly Plan: dishes per week -> estimated monthly ingredient ranges.

## Self-test

Open `index.html?fulltest` in Chrome: the app runs a scripted self-test with 21 explicit assertions: buy parse, single-item correction preserving the rest, scheduled approval without charge, clock-fired execution, exactly-once charging, duplicate block, budget block, voice stock update, recipe intent net of stock, ambiguity asked aloud, cancellation, price-change revalidation, itemized pricing of two distinct baskets, auto-order under limit firing alone, over-limit held even with auto on, low-wallet block, store availability revalidation at fire, and all-stores-out handling. Results render in a Self-test results card and the page title shows the pass count. Latest run: 21/21 PASS.

## Environment variables

The demo needs none. `.env.example` lists placeholders for optional future integrations (hosted speech, real store APIs, real wallet). A feature needing a key that is not set shows "key not set" - currently all features run key-free.

## Code

All app code is in `index.html` (markup, styles and logic, written during the hackathon). Data tables for recipes, words and simulated store prices are at the top of the script.
