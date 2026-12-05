# Nano Motion — Measurement Pixel Demo

A responsive, fictional premium activewear storefront built for the Solutions Engineer take-home exercise.

## Live demo
After enabling GitHub Pages: https://kaylavizcarra-eng.github.io/nano-motion/

## Run locally
Open `index.html` in a browser. No build step or dependencies are required.

## Pixel implementation
- Pixel ID: `E8vVEbPzBDdCWf9rSGrrbC`
- Official SDK loader is installed in the document head.
- Measurement consent is explicitly set to false before Pixel initialization, then enabled only after opt-in.
- Events: `page_viewed`, `contents_viewed`, `items_added`, `checkout_started`, `order_created`, `trial_started`, `subscription_created`.
- Event amounts are integer minor units (cents); currency is ISO 4217.
- Commerce uses `type: "contents"`; subscription/trial events use `type: "plan_enrollment"`.
- The debug panel shows consent and locally attempted event names.

## Important demo limitations
This is a front-end-only concept. Checkout, purchase, and membership are simulated; no payment is collected and no real order or subscription is created. In production, emit `order_created` and `subscription_created` from the backend only after authoritative confirmation. If the same conversion is sent from browser and server, generate one event ID and reuse it for deduplication. Never expose a Conversions API key in browser code.

## Measurement plan
| Funnel step | Event | Business question |
|---|---|---|
| Landing | `page_viewed` | Which landing experiences attract qualified visits? |
| Product interest | `contents_viewed` | Which products/categories earn consideration? |
| Add to bag | `items_added` | What creative and product mix drives intent? |
| Checkout | `checkout_started` | Where does purchase friction emerge? |
| Purchase | `order_created` | What is the attributed revenue and CPA? |
| Trial | `trial_started` | Which campaigns acquire trial members? |
| Paid member | `subscription_created` | Which campaigns generate recurring revenue? |

## International and subscription considerations
Use the transaction's actual currency and integer minor-unit amount, retain product IDs across locales, and send ISO country codes where supported. Evaluate membership on paid conversion, retention, churn, and cohort LTV—not trial starts alone. Localize consent language and apply regional privacy requirements with a CMP.

## QA
1. Deploy the site and open it in a clean browser session.
2. Keep consent declined; verify no measurement events are sent.
3. Accept consent and exercise product, cart, checkout, and membership interactions.
4. In Ads Manager, use Conversions → Data Source → Pixel menu → Test, then inspect Event Stream.
5. Confirm event names, payload shapes, currency, and values.
6. Test consent withdrawal and repeat in a second browser/device.
