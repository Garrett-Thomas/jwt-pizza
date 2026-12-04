# Incident: 2026-12-03 22-00-00

## Summary
Between 3:00 and 4:45 PM (22:00 to 23:45 UTC) on 12/3, 10 users trying to order
pizza received errors. The pizza factory began returning HTTP 500 for every
order request, and JWT Pizza Service passed this on to clients as
`500 Failed to fulfill order at factory`. The event was triggered by failures
injected at the pizza factory, not by a change to our service. It was detected
through Grafana, and it was resolved by visiting the report link included in the
factory's response. This was a low-severity incident that affected 10 users.

## Detection
This incident was detected when the 500 response alert was triggered and the
DevOps team was paged.

In the future, we should set a lower threshold so that the alert comes sooner.

## Impact
For 1 hour 45 minutes, between 3:00 PM and 4:45 PM (22:00 and 23:45 UTC) on
12/3, users trying to order pizza experienced failed orders.

This incident affected 10 users, who received a 500 error
(`Failed to fulfill order at factory`) when they tried to place an order.

## Timeline
All times are UTC.

- _22:00_ - The pizza factory begins returning 500 errors for pizza orders
- _23:45_ - After 1 hour 45 minutes, elevated error rates are seen on Grafana
- _Shortly after_ - We check the pizza factory and see that it is responding
  with 500
- _Shortly after_ - We follow the link in the factory response and the pizza
  factory service is restored

## Response
After seeing the elevated error rates on Grafana, I responded and checked the
pizza factory, where I saw that it was returning 500. I then went to the link
included in the pizza factory's response to resolve the incident.

## Root cause
The root cause of this failure was an external service, the pizza factory, which
began returning 500 errors for pizza orders.

In the future, we should have better observability on external services so that
we know sooner when they go down.

## Resolution
Service was restored when I visited the link in the pizza factory's response,
which restored the pizza factory service. I then tested the ordering
functionality to verify that orders were working again.

## Prevention
No other incidents had this same root cause.

## Action items
1. Add better observability to external services
2. Lower the alert threshold so that the alert comes sooner
