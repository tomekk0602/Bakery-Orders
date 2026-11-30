# Questions for the bakery owner

These are decisions that belong to the owner, not to the code. Each one has the options, what they
cost, a recommendation and what changes in the app once it is decided. Questions 1 and 2 block
further work; the rest decide what comes after them.

## 1. Phone number or the browser call only?

Today a customer "calls" with the **Zavolat** button on the website: the call runs in the browser
and costs nothing per minute ([ADR-0006](adr/0006-browser-call-is-the-primary-way-to-try-it.md)).
The bakery's own phone number is not connected yet (README, Known limits).

**Question:** do your customers phone the shop, or would they order from a link on the website or a
QR code at the counter?

| Option                                                             | Cost                                                                                                       | What the customer gets                                                                       |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Browser call only                                                  | Nothing extra                                                                                              | Works for people who open the website; older customers who simply dial the shop are left out |
| Add the bakery's number through a telephony provider (e.g. Twilio) | A Czech number per month, a fee per minute, a little more delay on the line, audio quality of a phone call | Customers dial the number they already know                                                  |
| Both                                                               | The phone costs above                                                                                      | Each customer uses what suits them                                                           |

**Recommendation:** keep the browser call as the free channel and add the phone number if most
orders today come by phone. Before that, measure Czech recognition over a phone-quality line — it has
no repeated eval yet.

**What changes:** a telephony bridge that streams the call audio to the same assistant; the order
rules stay the same.

## 2. How many of one product can one order take, and which orders need your approval?

Today every product has a **daily limit** for all orders together, but **one order has no maximum**:
a single caller can reserve the whole day's limit, or up to 200 per line in the form.

**Question A:** what is the most of each product one customer may order? (e.g. at most 20 loaves)

**Question B:** should large orders below that maximum wait for your approval? From what amount?

| Option                                               | Cost            | Note                                                                                                           |
| ---------------------------------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------- |
| A — a maximum per product, set in Settings           | About 2–3 hours | The assistant says "nejvýš 20 chlebů" and the order is refused above it                                        |
| B — large orders wait for approval                   | A day or two    | A new "waiting for approval" state; open questions below                                                       |
| Cheaper B — a large order becomes a callback request | Hours           | The assistant says "Takovou objednávku musí potvrdit majitel, ozve se vám." and the request lands in Požadavky |

Open questions for B: does a waiting order hold its bread against the daily limit? Does it count in
the baking plan? How does the customer learn the answer (see question 4)? What happens if you have not
decided by the order deadline?

**Recommendation:** A now; for large orders start with the cheaper callback request and build the
approval state only if those requests turn out to be common.

## 3. Customers who do not come

**Question:** how often does someone reserve and not pick up? Is it a real loss?

| Option                          | Cost                                                  |
| ------------------------------- | ----------------------------------------------------- |
| Do nothing                      | —                                                     |
| A reminder the day before (SMS) | A fee per message; needs the channel from question 4  |
| A deposit for large orders      | A payment provider; payments are not in the app today |

**Recommendation:** count the uncollected orders for a few weeks first; decide after.

## 4. Telling the customer something after the call

Today the customer hears the order number in the call and nothing after it. Neither a confirmation
nor a change or a cancellation reaches them.

**Question:** should customers get a confirmation and news of changes? By SMS or e-mail? Who pays for
the messages?

**Recommendation:** SMS, because every phone order already has a phone number. This channel is also
what questions 2B and 3 need.

## 5. What customers wanted and did not get

The assistant already refuses with a fixed reason (after the order deadline, over the daily limit,
closed day, unknown product …), but the reasons are **not stored**; the owner sees only how many calls
ended in an order.

**Question:** do you want a weekly overview of refusals? For example: many orders after 14:00 → move
the deadline (you can change it in Settings); many over the limit for one product → bake more of it.

**Cost:** storing the reason with the call and one screen in the statistics — a few hours.

## 6. Regular orders from businesses

**Question:** do you have customers — a café, a shop, an office — who take the same thing every day
or every week? Today they would have to call each time.

**Recommendation:** if yes, a standing order that creates the day's order automatically and shows up
in the baking plan. If there are only one or two such customers, staff can keep entering them by hand.

## Smaller questions

- **Different deadlines per product** — e.g. cakes two days ahead; today one deadline applies to
  everything.
- **Seasonal products** — e.g. vánočka only in December; today a product is on or off.
- **Customers cancelling themselves** before the deadline; today they ask and staff cancel it.
