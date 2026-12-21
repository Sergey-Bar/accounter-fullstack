---
'@accounter/server': patch
---

Remove the unimplemented `shaam6111ByYear` and `updateShaam6111` fields from the GraphQL schema (#5091 task 4): they had no resolvers and always failed, while the documented single-year `shaam6111` query is the supported path.
