# Rocket Income Snapshots (RAW)

A Rocket MAY delegate income reporting to a signed, addressable NIP-78 event
(kind `30078`). The event reports amounts earned in sats and describes how they
were calculated. It is display metadata, not MSB consensus state, a treasury
balance, proof of payment, or a statement about merit-holder entitlements.

## Pointer on the Rocket head

The current kind `31108` head MAY carry one uppercase `A` tag marked `income`:

```json
["A", "30078:<income-publisher-pubkey>:<d>", "<relay hint or empty string>", "income"]
```

The coordinate, not an event ID, authorizes the income publisher. That signer
MAY be the Rocket's state publisher or a separate key. An income publisher
updates the snapshot by keeping the same `d` and signing a newer event. Only a
Rocket head revision can change or remove its income pointer. A missing pointer
on the current head is not inherited, and a client MUST NOT pick between
multiple `income` pointers. Rovers do not inherit the carrier's pointer.

## Snapshot event

The kind `30078` event MUST have exactly one nonempty `d` and exactly one lowercase
`a` tag marked `rocket` pointing back to the Rocket:

```json
["a", "31108:<rocket-pubkey>:<rocket-d>", "<relay hint or empty string>", "rocket"]
```

The event's `content` is JSON. This illustrative example uses 5 million sats
of reported 30-day volume; it is not a live income report:

```json
{
  "schema": "rocket-income/v1",
  "as_of": "2026-11-25T00:00:00Z",
  "income_sats": {
    "all_time": null,
    "last_30_days": 105000,
    "daily_average_30d": 3500,
    "yesterday": null
  },
  "coverage": {
    "all_time": "unavailable",
    "last_30_days": "complete",
    "daily_average_30d": "complete",
    "yesterday": "unavailable"
  },
  "method": {
    "id": "routstr-reported-volume-share/v1",
    "description": "Apply 2.1% to reported Routstr volume across all providers, after the Routstr Stats filters. Convert millisats to sats and round to the nearest whole sat after calculating each figure.",
    "estimated": true,
    "rate_basis_points": 210,
    "source_event_kind": 38422
  }
}
```

- `as_of` is the exclusive end of the reporting periods, at midnight UTC.
  `yesterday` covers the completed UTC day immediately before it. `last_30_days`
  covers the 30 completed UTC days ending at it, and `daily_average_30d` uses
  that same 30-day period (divide the amount before rounding by 30 calendar days).
- `all_time` covers inception through `as_of`. If reporting only starts later
  or inception cannot be established, use `null` rather than labelling a shorter
  total all-time income.
- All four keys are required. Amounts are nonnegative safe JSON integers in
  sats, or `null` if unavailable. Coverage per figure is `complete`, `partial`,
  or `unavailable`; `unavailable` pairs with `null`, never with zero. A partially
  observed daily average still divides by 30, not the number of reporting days.
- `method.id`, `method.description`, and the Boolean `method.estimated` are
  required. The description explains the source and the calculation. The
  rate and source kind above are Routstr-specific, not requirements for other
  publishers. Clients display the published amounts; they do not apply the rate
  a second time.

## Reading and display

Read by exact `kind`, author, and `#d`, using the `A` tag relay hint when supplied.
Verify the event signature and match the Rocket's pointer. Select the latest
signed revision at that address under NIP-01 replacement rules (`created_at`,
then lowest event ID on ties), then validate its schema and backlink. If the
selected revision is invalid or unavailable, show unavailable rather than
accepting a different publisher or silently falling back to an older snapshot.
Display the reporting date, mark partial coverage, and visibly prefix estimated
figures with `≈` (or label them **Estimated**), even for complete coverage.

## Initial Routstr publisher

Use the red napplets public key
`4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd` with the
stable `d` value `rocket-income:Routstr`. This is an initial deployment choice,
not a key clients should hardcode. The corresponding Rocket head pointer is:

```json
["A", "30078:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:rocket-income:Routstr", "wss://relay.routstr.com", "income"]
```
