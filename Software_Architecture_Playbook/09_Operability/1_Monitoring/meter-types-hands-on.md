# Meter types — hands-on with Prometheus and Grafana

**Purpose:** learn the meter types with the tools in hand, on the running `micrometer-prometheus` case. This is a
learning walkthrough, not a deck for regular repetition (that is `Meter_Type_Practice`).

**How to work through it:**

- Each task gives only a goal: find the metric, write the query, choose the view yourself — no hints on queries or
  tabs.
- Say out loud the type in Prometheus and which Micrometer meter it comes from (e.g. "`_count` of a timer").
- Stages go in order: which metric type → Prometheus → Grafana → follow-up questions.

### Task 1 — heap memory

1. Heap the service uses — which metric type?
2. In Prometheus: how much is used now, and how did it change over the last 15 minutes?
3. The same in Grafana.
4. How to view it not in bytes but, e.g., in megabytes?

### Task 2 — log records

1. Log records per second by level (INFO, WARN, ERROR…) — which metric type?
2. In Prometheus: records per second by each level over the last 15 minutes.
3. The same in Grafana.

### Task 3 — request duration

1. Average duration of one `GET /orders/{id}` request — which metric type?
2. In Prometheus: the average duration over the last 15 minutes.
3. The same in Grafana.
