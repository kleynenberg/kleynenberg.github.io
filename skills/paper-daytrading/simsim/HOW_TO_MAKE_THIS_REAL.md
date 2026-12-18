# HOW TO MAKE THIS REAL

Motivatie van <DURFAL>: dit wereldje is voor veel mensen hartstikke ondoorzichtig. <DURFAL> wil het, zeker voor zichzelf, transparant maken op deze manier. Intended audience: iedereen die wil zien wat er echt gebeurt, zonder rookgordijn, zonder rendement belofte, paper eerst, real alleen met expliciete GO.

Paper nu. Real later alleen met expliciete GO van <DURFAL>. Geen ombouw van de strategie: alleen de executor wisselt.

## Bierviltje

1. Bankrekening op naam van <DURFAL>, geld dat verloren mag worden. Voorbeeld: https://www.abnamro.nl/nl/prive/betalen/betaalrekening/index.html
2. Brokeraccount met API, paper/sandbox eerst, daarna live. Voorbeeld: https://www.interactivebrokers.com/en/trading/ib-api.php
3. API keys in secure vault, nooit in chat, code of git. Voorbeeld: https://1password.com/developers
4. Databron met 5-minuten bars, volume, spread, events, FX, timestamp. Voorbeeld: https://twelvedata.com/docs
5. Executor adapter: `PaperExecutor` vervangen door `BrokerExecutor`, zelfde interface. Voorbeeld: https://alpaca.markets/docs/api-references/trading-api/
6. Kill switch, daglimiet, max positie, audit log, alert naar <DURFAL>. Voorbeeld: https://ntfy.sh/
7. Eerste live test mini size, handmatige bevestiging per order, daarna pas automatiseren. Voorbeeld: https://www.interactivebrokers.com/en/accounts/paper-trading.php

## Wat niet verandert

State machine, 12 gates, risico 1% per idee, 2% open, dag stop -2%, NO TRADE bij ONBEKEND, dashboard, master log, traceability <DURFAL>/Muse/Manus.

## Wat wel nodig is

- KYC broker, belasting, valuta EUR/USD, kostenmodel echt.
- Order types market/limit/stop, partial fills, rejects, halts, corporate actions.
- Reconciliatie broker positie versus log, elke sessie.
- Creditcard alleen funding, geen strategie, geen limiet verhogen zonder GO.

## Flip of a switch

`MODE=paper` naar `MODE=live`, keys uit vault, broker endpoint live, size cap laag, kill switch getest. Zonder die vijf: geen flip.

## Niet doen

Geen leverage, opties, futures, crypto, short, overnight in MVP. Geen rendement beloven. Geen live zonder paper maand, review, en <DURFAL> zegt letterlijk: Muse make it so, make it REAL.
