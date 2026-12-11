# Dataset dictionary
All 8 datasets are synthetic, 360 rows each, fixed seed 42. No personal data. Relationships are deliberately simplified; results cannot establish real-world performance.

## churn.csv
Features: tenure_months, monthly_fee, support_calls, late_payments

Target/identifier: `churn`. 1 = cancelled subscription; 0 = retained.

## tickets.csv
Features: password_signals, network_signals, billing_signals, message_length

Target/identifier: `category`. Synthetic counts of keyword signals; target is routing department.

## cars.csv
Features: age_years, odometer_km, engine_litres_x10

Target/identifier: `price_cad`. Used car asking price in CAD; engine size in tenths of a litre.

## houses.csv
Features: area_sqft, bedrooms, age_years

Target/identifier: `price_cad`. Synthetic home price in CAD, not market data.

## salary.csv
Features: experience_years

Target/identifier: `salary_cad`. Illustrative salary, not compensation guidance.

## delivery.csv
Features: distance_km, items, traffic_index

Target/identifier: `minutes`. Delivery duration in minutes.

## fraud.csv
Features: amount_cad, attempts, new_device

Target/identifier: `fraud`. Rare simulated fraud flag; not a production detector.

## retail.csv
Features: visits_month, basket_cad, days_since_visit

Target/identifier: `customer_id`. Unlabeled segmentation exercise; customer_id is an identifier, not a target.
