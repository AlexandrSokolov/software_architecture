### Data store write bottleneck — how to run the solution discussion?
<details><summary>Show details</summary>

Worked example, to study when we get to databases:
Book 1 (Liu), Chapter 2 → Step 6: Deep Dive Design → How to Frame a Solution Discussion →
Example Flow of a Solution Discussion.

Ridesharing: driver location updates at 500k QPS, one database handles ~20–30k QPS. Options discussed:
- update location less often;
- store locations in memory instead of on disk;
- shard the database.

To understand first: what 500k QPS means, how many QPS one database handles, and how each option's trade-offs follow.

</details>