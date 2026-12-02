# BioHarmony: a Ukrainian store with its own checkout and a manager's desk

[Українською](README.md) · English

A demo of a real Ukrainian health-products store, rebuilt on Shopify with my own theme
([Loyalty](https://github.com/OlehPavlushenko/loyalty-showcase)). Ukrainian buyers expect things that Shopify's
standard checkout can't do on a regular plan: a Nova Poshta branch picked from a list, cash on delivery, local card
payments, a bank transfer by QR. So the store has **its own checkout** and a **dashboard** where a manager handles the
orders and wins back the buyers who didn't finish.

**Try it:** [the store](https://loyalty-open.onrender.com/bioharmony) ·
[the manager's dashboard, demo mode](https://bioharmony-api.onrender.com/admin/demo)

The store and the dashboard are in Ukrainian. The dashboard's demo shows made-up orders with masked contacts and
can't change anything. Both run on free hosting, so the first visit can take up to a minute to wake up.

[![Video: the store, the checkout and the dashboard in a minute and a half](media/teaser.gif)](media/walkthrough.mp4)

**[Video, 1:28](media/walkthrough.mp4)** (Ukrainian captions): a product, the checkout with Nova Poshta, "call me back", the manager's dashboard.

> The source code is private. It is available on request for a review: get in touch on
> [LinkedIn](https://www.linkedin.com/in/oleh-pavlushenko-415a5115b/).

![The store](images/store.png)

## The checkout

The whole checkout sits on the cart page: contacts, delivery, payment and a confirm button, no separate steps.

- **Delivery the Ukrainian way.** Nova Poshta, Ukrposhta, Meest and Delivery. Nova Poshta branches and parcel
  lockers come live from its API: type a city, then a branch number or a street. Courier delivery takes an address.
- **Payment.** Card online through WayForPay, cash on delivery, or a bank transfer: the thank-you page shows the
  shop's details with copy buttons and a payment QR code in the National Bank of Ukraine's format.
- **The order lands in Shopify** as a normal order, with its payment method, delivery, promo codes and the buyer's
  source (UTM tags, ad click ids, the first and last visit), so reports and stock stay in one place.
- **Free delivery** from one threshold the manager sets; courier delivery is always paid.
- **Nothing gets lost.** The form is saved as the buyer types, so a closed tab or a declined card still leaves the
  manager a name, a phone and the cart.

![Nova Poshta branches, live](images/checkout.png)

## "Call me back"

A buyer who gets stuck asks for a call in one tap. The cart is already there, so the manager only has to call.
The manager gets the request in Telegram at once.

![Call me back](images/callback.png)

## The manager's dashboard

Everything a manager needs to do happens here, without opening Shopify's admin.

- **Overview.** Revenue against the period before, the checkout funnel, sources (ads, email, Telegram, search),
  payments, cities, top products, and the money the shop won back.

![Overview](images/dashboard.png)

- **Winning buyers back.** Everyone who started a checkout and didn't finish, the urgent ones first: asked for a
  call, card declined, didn't confirm. On a computer, "Call" shows a QR code the manager's phone scans to dial, links
  to Viber, Telegram and WhatsApp, and a ready message with a link that opens the buyer's cart with the form
  filled in. Then the manager notes how the call went: no answer, call later (hidden until then), agreed or declined.

![Unfinished checkouts](images/recovery.png)

![Getting in touch](images/contact.png)

- **Orders.** Search, filters and sorting run on Shopify's side, so a store with thousands of orders loads as
  fast as one with ten. Each row shows where the buyer came from, the delivery and the parcel's live status.

![Orders](images/orders.png)

- **A Nova Poshta waybill in one click.** The order's card makes the waybill from the order itself: the shop's
  branch, weight, cash on delivery, who pays for the delivery (the shop, when delivery is free), and Nova
  Poshta's price before it is made. Then the label PDF, and the parcel's status in the list.

![The order's card and its waybill](images/waybill.png)

- **Order stages, the way Ukrainian shops work.** New → Confirmed → Shipped → Received, or Returned, with a tab and
  a count for each. A waybill ships the order; Nova Poshta's statuses mark it received (cash on delivery then
  counts as paid) or returned, and the shipment shows in Shopify as fulfilled, then delivered.
- **Working with orders, not just reading them.** Change an order's items or its recipient and branch before it
  ships, see the buyer's earlier orders and returns, tick several orders to confirm them, make their waybills,
  print all their labels in one PDF or mark them paid, and take an order by phone in the same form.

It works on a phone too.

<p><img src="images/dashboard-phone.png" width="300" alt="The dashboard on a phone"> <img src="images/checkout-phone.png" width="300" alt="The checkout on a phone"></p>

## How it's built

- **Theme:** my Shopify theme Loyalty, with the store's own sections (checkout, thank-you page, product landing,
  spin-to-win wheel, product FAQ) as separate files, so theme updates don't touch them.
- **Server:** Node.js and Express on Render. It talks to the Shopify Admin GraphQL API, Nova Poshta's API,
  WayForPay and Telegram's Bot API. The keys stay on the server; every link it gives the browser (a thank-you page,
  a resume link, a dashboard session) is signed.
- **Dashboard:** React and Vite, charts with Recharts. It opens inside Shopify's admin as an app, or by its own link.
- **Built with AI:** written solo with [Claude Code](https://claude.com/claude-code) as the pair programmer.

## A note on Shopify's rules

Shopify's terms don't allow taking orders outside Shopify's own checkout, and payment providers outside its list
need its approval. That makes this setup a demo, not something to sell to stores as it is. The checkout, the
recovery flow and the dashboard are the parts worth keeping, and they don't depend on Shopify.
