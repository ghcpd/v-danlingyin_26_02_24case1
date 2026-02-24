# Retry Handler

A utility for retrying async operations.

## Install

```bash
npm install retry-handler
```

> Source: `retryHandler.ts`

## Public API Overview

- `createRetryConfig(overrides?: Partial<RetryConfig>): RetryConfig`
- `executeWithRetry<T>(fn: () => Promise<T>, config?: RetryConfig): Promise<RetryResult<T>>`
- `isRetryable(error: Error): boolean`
- `calculateBackoff(attempt: number, config: RetryConfig): number`
- Types: `RetryConfig`, `RetryResult<T>`, `RetryableCheck`

## Types

### `RetryConfig`
| Field | Type | Description |
|-------|------|-------------|
| `maxRetries` | `number` | Max number of retry **attempts** (not counting the first try). |
| `delayMs` | `number` | Base delay in milliseconds before the first retry. |
| `backoffMultiplier` | `number` | Multiplier applied for exponential backoff per attempt. |

> Default config: `{ maxRetries: 3, delayMs: 1000, backoffMultiplier: 2 }`

### `RetryResult<T>`
| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Whether the function eventually succeeded. |
| `data?` | `T` | The resolved data (when `success === true`). |
| `attempts` | `number` | How many attempts were made (initial try + retries). |
| `errors` | `Error[]` | Collected errors from failed attempts. |

### `RetryableCheck`
- Type alias: `(error: Error) => boolean`
- For custom retry rules; `isRetryable` provides a default heuristic.

## Functions

### `createRetryConfig`
Creates a `RetryConfig` by merging overrides with defaults. Useful to centralize retry policy.

### `executeWithRetry`
Wraps an async function with automatic retry and exponential backoff.
- Uses `maxRetries`, `delayMs`, and `backoffMultiplier` from `RetryConfig`.
- Returns a `RetryResult<T>` summarizing attempts and collected errors.

### `isRetryable`
Determines whether an error is worth retrying based on common network codes (`ECONNRESET`, `ETIMEDOUT`, `ECONNREFUSED`, `EPIPE`, `EAI_AGAIN`).

### `calculateBackoff`
Calculates the delay for a given attempt using exponential backoff: `delayMs * (backoffMultiplier)^(attempt - 1)`.

## Usage Example

```ts
import {
  createRetryConfig,
  executeWithRetry,
  isRetryable,
  calculateBackoff,
  RetryResult,
} from "retry-handler";

const config = createRetryConfig({ maxRetries: 5, delayMs: 500, backoffMultiplier: 1.5 });

async function fetchWithRetry(url: string): Promise<RetryResult<Response>> {
  return executeWithRetry(async () => {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res;
  }, config);
}

// Custom retry check example
function myRetryableCheck(err: Error) {
  return isRetryable(err) || err.message.includes("HTTP 503");
}

// Calculate backoff for logging/metrics
const delayFor3rdAttempt = calculateBackoff(3, config); // uses delayMs and backoffMultiplier
```

## Notes & Recommendations
- Reuse a single `RetryConfig` across calls to keep behavior consistent.
- Check `RetryResult.errors` for diagnostics when `success` is false.
- Combine `isRetryable` or your own `RetryableCheck` to short-circuit non-retryable errors.
- Tune `maxRetries`, `delayMs`, and `backoffMultiplier` for your workload to avoid hammering downstream services.
