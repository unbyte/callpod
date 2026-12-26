# callpod

## 0.1.1

### Patch Changes

- [`634bf3b`](https://github.com/unbyte/callpod/commit/634bf3b1819add0d4e399311249005e9cc79ea76) - Preserve the original guest error when host calls are still pending, including when `Promise.all` rejects. `HOST_CALL_LIFECYCLE` now applies only when guest code completes successfully with outstanding host calls.

## 0.1.0

### Minor Changes

- [`5767aac`](https://github.com/unbyte/callpod/commit/5767aac061cbef9616dbdbb91d3c0575eff37673) - Add `queueTimeoutMs` to `createSandbox` to control how long a call waits for an available worker.

  The default (`0`) rejects immediately with `CAPACITY`. A positive integer sets the maximum wait in milliseconds, and `Infinity` waits indefinitely.

  The execution deadline (`timeoutMs`) starts when the call gets a worker.
