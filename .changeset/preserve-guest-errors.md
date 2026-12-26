---
"callpod": patch
---

Preserve the original guest error when host calls are still pending, including when `Promise.all` rejects. `HOST_CALL_LIFECYCLE` now applies only when guest code completes successfully with outstanding host calls.
