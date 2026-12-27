---
name: find-uk-consumers
description: Finds, counts and prices lists of UK consumers for telephone or postal marketing. Use when the user wants consumer data, B2C leads or a consumer calling or mailing list, such as homeowners, tenants, over 55s or people in a UK area.
---

# Find UK consumers

Uses the DataMembership tools: `list_targeting_filters`, `count_audience`, `get_quote`, `create_order`, `get_order`.

## Steps

1. **Work out who they want to reach.** Take the kind of person, the area and how they will make contact from what the user said. If nothing narrows it down, ask one short question. Do not ask about anything they have already told you.
2. **Choose the filters.** Call `list_targeting_filters` if you are unsure which filter fits. Turn towns and counties into postcode areas, for example Leeds is LS, and say which areas you used.
3. **Count.** Call `count_audience` with the filters, the postcode areas and whether they want mobile or landline numbers.
4. **Price.** If they gave a number of records, call `get_quote` for that volume.
5. **Report back** in a few lines: how many people match, how many can be ordered, the price and what each record contains.
6. **Adjust if needed.** Too few: widen the area or drop a filter. Say what you changed.

## Ordering

- Only call `create_order` when the user says they want to buy. Repeat the filters, the areas, the number of records and the total first.
- Give the user the payment page it returns. No account is needed: they enter their details, pay by card on the DataMembership website and choose a password. Nothing is charged in the chat.
- Mobile files arrive in their login within 24 hours. Landline files are cleaned and delivered there automatically. Use `get_order` when they ask how it is going.

## Accuracy

- Quote counts and prices exactly as the tool returns them. Counts are rounded down and are before TPS and CTPS screening.
- Do not ask for names, emails or phone numbers in the chat. They are entered on the order page.
- Mention once that the data is for the user's own marketing, and that they need to identify themselves and honour opt-outs.
