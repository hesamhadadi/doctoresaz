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
