# Ticketing

A marketplace for buying and selling event tickets, built as small services that talk to each other through events instead of direct calls.

When someone starts buying a ticket, it's reserved for 15 minutes. If they don't pay in time, the order cancels itself and the ticket goes back on sale.

## How it fits together

```mermaid
flowchart LR
  client[Next.js client] --> ingress[Ingress NGINX]
  ingress --> auth & tickets & orders & payments
  tickets <--> nats{{NATS Streaming}}
  orders <--> nats
  payments <--> nats
  expiration <--> nats
  auth --- m1[(MongoDB)]
  tickets --- m2[(MongoDB)]
  orders --- m3[(MongoDB)]
  payments --- m4[(MongoDB)]
  expiration --- redis[(Redis)]
  payments --> stripe[Stripe]
```

| Service | What it does |
|---|---|
| `auth` | Sign up, sign in and sign out. Hashes passwords with scrypt and keeps the session as a JWT in a cookie. |
| `tickets` | Creates and edits tickets. A reserved ticket can't be edited. |
| `orders` | Reserves tickets, and cancels or completes orders. |
| `payments` | Checks that the order is yours and still open, then creates a Stripe checkout session. |
| `expiration` | Holds a delayed Redis job for each order and announces when its time is up. |
| `client` | The storefront, rendered on the server with Next.js. |

## What happens to an order

1. `orders` saves the order and publishes `OrderCreated`.
2. `tickets` marks the ticket as reserved, `payments` keeps its own copy of the order, and `expiration` starts a 15-minute timer.
3. If a payment comes in, `payments` publishes `PaymentCreated` and the order is completed.
4. If the timer ends first, `expiration` publishes `ExpirationComplete`. `orders` cancels the order, and `tickets` frees the ticket.

## Decisions worth a look

- **Each service owns its data.** `orders` keeps its own copy of ticket prices, so it still works when `tickets` is down.
- **Events can arrive out of order.** Records carry a version number. An update is only applied if it's the next version, otherwise it isn't acknowledged and NATS sends it again.
- **Shared code lives in one package.** Event types, error classes and middleware are published as [`@curator-ticketing/common`](https://www.npmjs.com/package/@curator-ticketing/common), so services can't disagree about the shape of an event.

## Run it

You need Docker, a local Kubernetes cluster, [Skaffold](https://skaffold.dev) and [Ingress NGINX](https://kubernetes.github.io/ingress-nginx/deploy/).

```bash
kubectl create secret generic jwt-secret --from-literal=JWT_KEY=any-long-random-string
kubectl create secret generic stripe-secret --from-literal=STRIPE_KEY=your-stripe-test-key
```

`skaffold.yaml` builds on Google Cloud. To build on your machine, replace the `googleCloudBuild` block with:

```yaml
  local:
    push: false
```

Then point `ticketing.dev` to your machine by adding `127.0.0.1 ticketing.dev` to `/etc/hosts`, and start everything:

```bash
skaffold dev
```

Open https://ticketing.dev. Your browser will warn about the local certificate.

## Tests

`auth`, `tickets`, `orders` and `payments` have Jest tests that send real requests to each service, backed by an in-memory MongoDB. Stripe and NATS are replaced with stand-ins, so you don't need any keys. Use Node 22, because an older library doesn't work on Node 25.

```bash
cd orders && npm install && npx jest
```

GitHub Actions runs the `auth` tests on every pull request.

## What I'd improve

- **Confirm payments with a Stripe webhook.** An order is currently completed when the checkout session is created, not when Stripe confirms the money.
- **Save the event with the data.** If a service crashes between saving and publishing, the event is lost. An outbox table would fix that.
- **Move off NATS Streaming**, which has been replaced by JetStream.

## Credits

Built while following Stephen Grider's course *Microservices with Node JS and React*.
