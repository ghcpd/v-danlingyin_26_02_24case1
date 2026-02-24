# Retry Handler

A small utility library that makes it easy to perform retries
for asynchronous operations using configurable delays and
exponential backoff. It exposes a handful of types and
functions that can be imported from `retryHandler.ts`.

## Install

```bash
npm install retry-handler
```

## Public API

All of the examples below assume you import symbols from the
source file:

```ts
import {
  RetryConfig,
  RetryResult,
  RetryableCheck,
  createRetryConfig,
  executeWithRetry,
  isRetryable,
  calculateBackoff,
} from "./retryHandler"; // or "retry-handler"
```

### Interfaces & Types

#### `RetryConfig`

Configuration options that control how many times an operation
is attempted and how long to wait between attempts.

- `maxRetries` *(number)* – maximum number of additional
  attempts after the first invocation. Defaults to `3`.
- `delayMs` *(number)* – base delay in milliseconds between
  retries. Defaults to `1000` (1 second).
- `backoffMultiplier` *(number)* – multiplier applied to the
  delay for each subsequent attempt (exponential backoff).
  Defaults to `2`.

#### `RetryResult<T>`

The result of calling `executeWithRetry`.

- `success` *(boolean)* – whether the operation eventually
  succeeded.
- `data` *(T, optional)* – the value returned from the
  successful call if `success` is `true`.
- `attempts` *(number)* – number of times the function was
  invoked (including the initial attempt).
- `errors` *(Error[])* – list of errors thrown by each failed
  attempt.

#### `RetryableCheck`

A predicate type `(error: Error) => boolean` used to determine
whether a particular error should be retried. See the
`isRetryable` helper below for a built-in implementation.

### Factory

#### `createRetryConfig(overrides?: Partial<RetryConfig>): RetryConfig`

Merges any provided overrides with the default configuration and
returns a fully populated `RetryConfig` object. Handy when you
only need to change one or two values:

```ts
const cfg = createRetryConfig({ maxRetries: 5, delayMs: 500 });
```

### Core Functions

#### `executeWithRetry<T>(fn: () => Promise<T>, config: RetryConfig = DEFAULT_CONFIG): Promise<RetryResult<T>>`

Attempts to execute the asynchronous function `fn`. If `fn`
throws, it will be called again according to `config`. The
returned promise resolves with a `RetryResult` describing the
final state.

The function uses `delayMs` and `backoffMultiplier` from the
config to sleep between retries. The number of attempts equals
`maxRetries + 1` at most.

#### `isRetryable(error: Error): boolean`

A simple helper that inspects the message of an `Error` and
returns `true` if it contains one of several common network
failure codes (e.g. `ECONNRESET`, `ETIMEDOUT`, etc.). This
function matches the `RetryableCheck` signature and can be used
by callers who want to decide when to retry.

#### `calculateBackoff(attempt: number, config: RetryConfig): number`

Returns the delay (in milliseconds) that will be used for the
given attempt index. It applies the exponential backoff formula
`delayMs * backoffMultiplier^(attempt-1)`.

### Usage Example

```ts
import {
  executeWithRetry,
  createRetryConfig,
  isRetryable,
} from "retry-handler";

async function fetchWithRetry(url: string) {
  const cfg = createRetryConfig({ maxRetries: 4, delayMs: 500 });

  const result = await executeWithRetry(
    async () => {
      const res = await fetch(url);
      if (!res.ok) {
        throw new Error(`HTTP ${res.status}`);
      }
      return res.json();
    },
    cfg
  );

  if (!result.success) {
    // you could inspect result.errors and decide what to do
    throw result.errors[result.errors.length - 1];
  }
  return result.data;
}
```

> **Note:** all of the above functions and types are defined in
> `retryHandler.ts`, which is the module you should import from.

