# Project Plan: Hotel Booking Cancellation Analysis

## Business question
Hotels lose money when a booked room ends up empty. If a hotel knows which kinds of bookings are canceled more often, it can plan its deposit rules, pricing and overbooking policy better. This project looks for such patterns in historical booking data.

## Data
- Source: Hotel Booking Demand (Kaggle, jessemostipak). Antonio, Almeida, Nunes (2019), Data in Brief, vol. 22.
- License: CC BY 4.0
- 119,390 bookings, 32 columns, two hotels in Portugal (Resort Hotel and City Hotel), 2015-2017.
- Scope limit: results describe these two hotels in this period, not all hotels or today.

## Definitions
- Booking: one row. There is no customer ID.
- Canceled booking: is_canceled = 1 (includes No-Show, 1,207 rows).
- Cancel rate of a group: canceled bookings / all bookings in the group.
- Group size n is always reported next to a rate. Groups with n < 100 are flagged as small.
- Month order: calendar order, defined manually.
- Lead time groups: to be finalized after checking group sizes (candidate: 0-3, 4-18, 19-69, 70-100, 101-365, 366+ days).
- Excluded columns: reservation_status, reservation_status_date (data leakage).
- Every key number is computed in two tools (Python and SQL) and must match.

## Questions
Q1. How high is the overall cancel rate, and how does it differ between the Resort Hotel and the City Hotel? (is_canceled, hotel)
Q2. How is the cancel rate related to lead time, the number of days between booking and arrival? (lead_time, is_canceled)
Q3. How is the cancel rate related to deposit type and market segment? (deposit_type, market_segment, is_canceled)
Q4. Is there a seasonal pattern in the number of bookings and in the cancel rate across arrival months? (arrival_date_month, arrival_date_year, hotel, is_canceled)
Q5. How does the average daily rate (adr) differ between the two hotels and across months? (adr, hotel, arrival_date_month)

## Optional questions (only if time allows)
- Is the cancel rate related to previous_cancellations?
- Is the cancel rate related to days_in_waiting_list?
- Is the cancel rate related to the number of week nights booked?

## Out of scope
- Machine learning and prediction: the questions above can be answered with descriptive analysis, and a simple, correct analysis is better than a model I cannot fully explain.
- Causal claims: the data shows associations between columns, not the reasons guests cancel.
- Guest-level analysis: there is no customer ID.
- Other hotels or the current period.

## Known limitations (to be extended)
- No customer ID.
- Two hotels only.
- Historical data.
- adr has negative and extreme values (to be handled on day 10).
- Small groups (e.g. Refundable deposits, 162 rows) give unstable rates.
- Lead time groups: 0-3, 4-18, 19-69, 70-160, 161-365, 366+ days. Chosen by group size and meaning, before looking at cancel rates. No group has fewer than 100 bookings.