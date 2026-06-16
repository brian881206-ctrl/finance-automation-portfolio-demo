# TXF Signal Telegram Monitor

## Overview

This project demonstrates the design of a Python-based signal monitoring workflow for Taiwan Index Futures (TXF). The system concept converts intraday market data into strategy-condition alerts and sends those alerts through a Telegram-style notification flow.

This public demo focuses on system design, alert structure, and portfolio presentation. It does not include broker credentials, real order execution, or full proprietary trading parameters.

## Use Case

Intraday futures signals can be missed when monitored manually. A signal monitor helps convert market conditions into timely alerts so that strategy behavior can be reviewed consistently.

## Core Workflow

```text
Market data
  -> Bar/indicator calculation
  -> Strategy-condition checks
  -> Risk and state filters
  -> Telegram-style alert
  -> Log and performance review
```

## Example Alert

```text
[TXF Signal]
Time: 09:42
Strategy: VWAP Pullback
Direction: Long Watch
Price: 18850
Reason: Price reclaimed VWAP with pullback confirmation
Risk: Stop below recent swing low
```

## Technical Highlights

- Python-based market monitoring workflow
- TXF intraday data processing
- Strategy-condition checks such as VWAP, ORB, and pullback logic
- Telegram notification design
- Backtest-to-monitoring workflow concept

## Skills Demonstrated

- Financial market data processing
- Trading signal system design
- Alerting and automation workflow
- Risk-control awareness
- Separation of public demo code and private production trading logic

## Risk Controls and Limitations

- This project is for portfolio demonstration only.
- It is not investment advice.
- The public version does not include order execution.
- Any real trading version should include logging, error alerts, position controls, slippage assumptions, and maximum drawdown tracking.

## Possible Extensions

- Sample CSV-based demo runner
- Strategy performance dashboard
- Trade log and alert history
- Docker deployment
- Cloud scheduler integration

## Public Demo Notice

This repository is a sanitized portfolio version. It intentionally excludes API tokens, account credentials, real execution code, complete strategy parameters, and private trading records.

