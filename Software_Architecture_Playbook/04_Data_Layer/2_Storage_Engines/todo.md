### Why care how storage engines work?
<details><summary>Show answer</summary>

You won't write a storage engine (the part of the database that writes data to disk and reads it back), but you will
pick one and configure it. Both need a rough picture of what it does on disk:

- **Pick** — each engine is built for a different kind of load (mostly writes vs mostly reads); you match it to yours.
- **Configure** — a setting only makes sense if you know what it changes inside the engine.

</details>

