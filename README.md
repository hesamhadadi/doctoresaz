# Doctor Saz

Doctor Saz is a Persian-language shop and learning platform for musicians. Visitors can explore instruments, browse books and musical pieces, and move from a product page through the cart and checkout. The account area brings orders, courses and saved items together.

## Explore the implementation

- [Storefront](webapp/src/app/%28site%29) contains the instrument catalog, learning pages and checkout flow.
- [Customer account](webapp/src/app/account) includes addresses, orders and wishlists.
- [Admin area](webapp/src/app/admin) includes catalog and order management.

## Local development

Run these commands from a fresh checkout. Configure the local services described in the environment template before starting the app.

```sh
cd webapp
npm ci
cp .env.example .env.local
# Set the local environment values in .env.local.
npm run dev
```

Open the local URL printed by Next.js. From `webapp/`, run `npm run typecheck` to check TypeScript or `npm run build` to create a production build.

## Demonstrate an instrument purchase

Use a development database with a test customer and an in-stock physical product. The seed script deletes existing records across the application collections, so run it only against a disposable database. Keep SMS credentials unset for this local walkthrough.

1. Open the shop, choose an instrument product and add it to the cart. Review the quantity and price on the cart page.
2. Sign in as the test customer, open checkout, and select or add a delivery address. Choose a shipping method and review the total.
3. Submit the order. The checkout page creates a pending order and calls the payment endpoint. The current payment implementation immediately marks it paid and generates a mock reference.
4. On the success page, confirm the order details. Check the customer's order history and verify that the cart has emptied.

For a portfolio demonstration, capture the product page, cart summary and success page with fictional customer details. This walkthrough has been checked against source code; no recorded end-to-end run or screenshots are included yet.

### Follow the implementation

- [Checkout screen](webapp/src/app/%28site%29/checkout/page.tsx) coordinates order creation and payment.
- [Order creation](webapp/src/app/api/orders/checkout/route.ts) checks the cart, stock and delivery address.
- [Payment simulation](webapp/src/app/api/orders/%5Bid%5D/pay/route.ts) marks the order paid, updates stock and empties the cart.
