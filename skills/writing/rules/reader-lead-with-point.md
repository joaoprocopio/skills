---
title: Lead with the point and earn every detail
impact: CRITICAL
tags: [reader, structure, concision]
---

The reader reads the top and skims the rest. Put the conclusion first, then the reasons, then the detail, so the top carries the point on its own. Give each paragraph one idea in two to four sentences, and put the common case before the exceptions.

**Incorrect** (the reader digs for the point):

```md
We looked at several options for caching, including Redis and an in-memory LRU, and after some benchmarking we found trade-offs, so we went with the LRU.
```

**Correct:**

```md
We cache in an in-memory LRU. Redis added 4 ms per request, and the cache fits in 64 MB.
```

Name the mechanism, not the feeling: "types that follow your schema" becomes "a column rename fails the build". Say why, because the reason is the part the reader cannot infer from the code. Cut a number, name, or detail when a more general phrasing leaves the reader's next action unchanged.
