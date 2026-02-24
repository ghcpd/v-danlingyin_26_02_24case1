# Retry Handler

A utility for retrying async operations with configurable retries and exponential backoff.

> Source: `retryHandler.ts`

## Install

```bash
npm install retry-handler
```

## Quickstart

```ts
import {
  executeWithRetry,
  createRetryConfig,
  isRetryable,
  calculateBackoff,
  RetryResult,
} from "retry-handler";

const config = createRetryConfig({
  maxRetries: 5,
  delayMs: 500,
  backoffMultiplier: 2,
});

async function fetchData() {
  // your async call (e.g., fetch/axios/db)
}

const result: RetryResult<string> = await executeWithRetry(fetchData, config);

if (result.success) {
  console.log("Data: ", result.data);
} else {
  console.error("Failed after", result.attempts, "attempts", result.errors);
}
```

## API Reference

### Interfaces & Types

#### `RetryConfig`
Configuration options for retries:
- `maxRetries` (**number**) — maximum number of retry attempts (not counting the initial attempt). **Default:** `3`.
- `delayMs` (**number**) — initial delay (in milliseconds) before the first retry. **Default:** `1000`.
- `backoffMultiplier` (**number**) — multiplier applied per attempt for exponential backoff. **Default:** `2`.

#### `RetryResult<T = any>`
Shape of the result returned by `executeWithRetry`:
- `success` (**boolean**) — `true` if the function eventually succeeded.
- `data?` (**T**) — the resolved value when successful.
- `attempts` (**number**) — total attempts made (initial attempt + retries).
- `errors` (**Error[]**) — collected errors from failed attempts.

#### `RetryableCheck`
A function signature used to decide if an error is retryable: `(error: Error) => boolean`.

### Functions

#### `createRetryConfig(overrides?: Partial<RetryConfig>): RetryConfig`
- Merges user-provided overrides with sensible defaults (`maxRetries`, `delayMs`, `backoffMultiplier`).
- Use this to centralize configuration and avoid rebuilding config objects.

#### `executeWithRetry<T>(fn: () => Promise<T>, config?: RetryConfig): Promise<RetryResult<T>>`
- Executes `fn` once, and on failure retries up to `config.maxRetries` times.
- Uses exponential backoff: `delay = delayMs * Math.pow(backoffMultiplier, attempt - 1)`.
- Accumulates errors in `RetryResult.errors` for diagnostics.
- Returns early upon first success with `{ success: true, data, attempts, errors }`; otherwise returns `{ success: false, attempts, errors }` after exhausting retries.

#### `isRetryable(error: Error): boolean`
- Helper that checks common transient network error codes (`ECONNRESET`, `ETIMEDOUT`, `ECONNREFUSED`, `EPIPE`, `EAI_AGAIN`).
- Use it within custom retry strategies or when deciding whether to rethrow.

#### `calculateBackoff(attempt: number, config: RetryConfig): number`
- Pure function to compute delay for a specific attempt using the same exponential backoff formula used by `executeWithRetry`.
- Helpful for logging, testing, or custom schedulers.

## Notes & Best Practices
- Consider supplying a custom `RetryableCheck` to skip retries on permanent errors (HTTP 4xx, validation errors, etc.).
- Keep `maxRetries` reasonable to avoid prolonged waits; tune `delayMs`/`backoffMultiplier` based on SLAs.
- Wrap `executeWithRetry` calls with your own logging/metrics to track `attempts` and error trends.
