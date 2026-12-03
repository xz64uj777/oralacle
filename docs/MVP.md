# Oracle — Investor Forecasting Platform

## Product vision
Help users improve investment decisions by recording forecasts, reasoning, outcomes, and reflections. Oracle is a learning and personal intelligence tool, not a prediction game, social network, signal service, or financial advisor. The primary success metric is the percentage of forecast creators who return to review or resolve a forecast.

## Existing prototype
The root index.html is the Bitcoin Weather prototype. Preserve it as an optional historical context tool, not a trading signal. Calendar-matched prior-year normalized price paths provide a median scenario and historical spread, not a calibrated probability. The journal is the core product. Backtest the seasonal baseline out of sample before claiming predictive value.

## MVP flow
1. Ask "What are you wondering about?" Examples: BTC price target, inflation threshold, equity valuation.
2. First release supports BTC USD price targets; general questions and other assets are later additions until objective settlement sources exist.
3. Record asset, target price, target date, confidence, reasoning, optional why it matters, creation price and source, creation timestamp, and an explicit settlement rule. Lock original fields after submission.
4. Active dashboard shows latest available price and timestamp, distance from target, time remaining, and original confidence.
5. Resolve automatically when the specified reference price becomes available; store source, timestamp, actual price and scores. Never infer missing prices. A forecast awaiting a delayed quote stays pending; EXPIRED is reserved for a documented inability to resolve. Resolutions are idempotent.
6. Invite reflection: What happened? What did I learn? Would I forecast differently? Append reflections without changing the initial reasoning.
7. Show personal analytics only with adequate sample sizes and visible counts: short vs long horizons, bullish vs bearish bias, asset/category accuracy and confidence calibration.

## Scoring — proposed implementation clarifications
- Direction: 100 if the sign of target minus creation price matches the sign of actual minus creation price, otherwise 0. Handle flat direction explicitly.
- Target: retain the supplied example convention, error = 100 * abs(actual - target) / target, with target > 0. Label this target-relative error (not conventional actual-relative APE). Target score = max(0, 100 - error).
- Confidence: define a binary success event before recording confidence. For an initial price target, use the UTC reference price at the deadline reaching or exceeding an upward target (or at/below a downward target). A touch-anytime forecast is a separate future type requiring intraperiod data. Do not conflate a point estimate with an event probability.
- Track Brier score (p - outcome)^2, lower is better, per event. Assess calibration across many forecasts using confidence bins, actual observed success frequencies, and sample counts. Do not claim single-event calibration. Proposed composite is 40% direction, 40% target, 20% calibration, with the last component pending until its sample threshold and scaling are validated. Show the two available component scores meanwhile.
- Example: creation 100000, target 150000, actual 132500: direction 100, target error 11.67%, target score 88.33. An illustrative calibration score of 70 yields a composite of 89.33 with unrounded components (89.2 if target score is rounded to 88 first).
- Proposed grades: A+ >=95, A >=90, B >=80, C >=70, D >=60, F <60; use unrounded composite. Grades are private learning feedback, not competition.

## Screens
Home / new question; create forecast; active forecasts; forecast detail; outcome and reflection; personal analytics. Bitcoin Weather remains an optional context screen.

## Data and security
Suggested relational entities:
- users: id UUID, email, created_at
- forecasts: id, user_id, question, asset, forecast_type, target_price numeric, target_date, confidence integer 0–100, reasoning, why_it_matters, creation_price, creation_price_source, creation_price_at, settlement_rule, status, created_at
- outcomes: id, unique forecast_id, actual_price, price_source, price_at, event_success, direction_score, target_relative_error, target_score, brier_score, resolved_at, scoring_version
- reflections: id, forecast_id, notes, created_at
- price_observations: asset, source, observed_at, price; unique asset/source/time
Use positive numeric prices and validated dates, per-user row-level security, server-authoritative forecast locking and settlement, no client-supplied outcomes, and account deletion/export. Keep actual journal entries private; this repo is public and must never contain user records or secrets.

## Delivery phases
- MVP 1: private authenticated journal, BTC target forecasts, immutable original record, current reference prices, settlement, scoring and reflections.
- MVP 2: analytics and time-based return-to-review reminders with opt-in.
- V2: linked paper trades, starting simulated balance $5,000 (custom premium balance is a proposed idea, not implemented). Track side, entry price, position size and linked forecast.
- Future: read-only real portfolios, CSV imports, exchange/broker/wallet integration; no real order execution initially. AI coach identifies patterns in reasoning and calibration without buy/sell signals.

## Suggested architecture
Owner's proposed stack: Next.js/React/Tailwind, Node/NestJS, PostgreSQL, Supabase Auth, Vercel/Supabase hosting. Implementation suggestion: begin with Next.js and Supabase (Postgres, Auth, row-level security) rather than a separate NestJS service; add NestJS when background processing or integration complexity warrants it. Scheduled settlement must run server-side with a protected service identity and retry handling. No infrastructure has been provisioned by this document.

## Acceptance criteria
- User creates a valid forecast and sees the locked original; another user cannot read it.
- Historical forecasts cannot use data observed after creation.
- Settlement uses the specified date/source, is repeatable and does not duplicate outcomes.
- Missing/stale data is clearly identified and never replaced with fabricated prices.
- Scores reproduce documented examples, including extreme errors and flat moves.
- Reflection persists separately; original forecast never changes.
- Analytics show sample size and distinguish accuracy, calibration and probabilistic scoring.
- Track cohort return-to-review rate, not raw engagement.
