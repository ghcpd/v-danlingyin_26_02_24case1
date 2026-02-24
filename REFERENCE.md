# Retry Handler

A utility for retrying async operations with exponential backoff support.

## Install

```bash
npm install retry-handler
```

## API Reference

### Interfaces

#### `RetryConfig`

Configuration object for retry behavior.

**Properties:**
- `maxRetries: number` — Maximum number of retry attempts (default: 3)
- `delayMs: number` — Initial delay in milliseconds between attempts (default: 1000)
- `backoffMultiplier: number` — Exponential backoff multiplier for subsequent delays (default: 2)

**Example:**
```typescript
const config: RetryConfig = {
  maxRetries: 5,
  delayMs: 500,
  backoffMultiplier: 2,
};
```

#### `RetryResult<T>`

Result object returned after retry execution.

**Properties:**
- `success: boolean` — Whether the operation succeeded
- `data?: T` — The return value from the function (only set if successful)
- `attempts: number` — Total number of attempts made
- `errors: Error[]` — Array of all errors encountered during retries

**Example:**
```typescript
const result: RetryResult<string> = {
  success: true,
  data: "Hello",
  attempts: 2,
  errors: [/* previous error */],
};
```

### Types

#### `RetryableCheck`

A function type for determining whether an error should be retried.

**Signature:** `(error: Error) => boolean`

**Example:**
```typescript
const isNetworkError: RetryableCheck = (error) => {
  return error.message.includes("ECONNRESET");
};
```

### Functions

#### `executeWithRetry<T>()`

Core function that executes an async operation with automatic retry and exponential backoff.

**Signature:**
```typescript
executeWithRetry<T>(
  fn: () => Promise<T>,
  config?: RetryConfig
): Promise<RetryResult<T>>
```

**Parameters:**
- `fn` — Async function to execute
- `config` — Optional RetryConfig object (uses defaults if not provided)

**Returns:** Promise resolving to a RetryResult object

**Example:**
```typescript
const result = await executeWithRetry(
  async () => await fetch("https://api.example.com/data"),
  { maxRetries: 3, delayMs: 1000, backoffMultiplier: 2 }
);

if (result.success) {
  console.log("Success:", result.data);
} else {
  console.log("Failed after", result.attempts, "attempts");
  console.log("Errors:", result.errors);
}
```

#### `createRetryConfig()`

Creates a RetryConfig by merging provided overrides with defaults.

**Signature:**
```typescript
createRetryConfig(overrides?: Partial<RetryConfig>): RetryConfig
```

**Parameters:**
- `overrides` — Optional partial config to override defaults

**Returns:** Complete RetryConfig object

**Default Values:**
- `maxRetries: 3`
- `delayMs: 1000`
- `backoffMultiplier: 2`

**Example:**
```typescript
const config = createRetryConfig({ maxRetries: 5 });
// Results in: { maxRetries: 5, delayMs: 1000, backoffMultiplier: 2 }
```

#### `isRetryable()`

Determines whether an error is retryable based on common network error codes.

**Signature:**
```typescript
isRetryable(error: Error): boolean
```

**Parameters:**
- `error` — Error object to check

**Returns:** `true` if the error is retryable, `false` otherwise

**Retryable Error Codes:**
- `ECONNRESET` — Connection reset
- `ETIMEDOUT` — Operation timed out
- `ECONNREFUSED` — Connection refused
- `EPIPE` — Broken pipe
- `EAI_AGAIN` — DNS lookup failure

**Example:**
```typescript
try {
  await fetch("https://api.example.com");
} catch (error) {
  if (isRetryable(error)) {
    // Retry the operation
  }
}
```

#### `calculateBackoff()`

Calculates the delay for a specific attempt using exponential backoff formula.

**Signature:**
```typescript
calculateBackoff(attempt: number, config: RetryConfig): number
```

**Parameters:**
- `attempt` — The attempt number (1-indexed)
- `config` — RetryConfig with delayMs and backoffMultiplier

**Returns:** Delay in milliseconds

**Formula:** `delayMs × (backoffMultiplier ^ (attempt - 1))`

**Example:**
```typescript
const config = { delayMs: 1000, backoffMultiplier: 2, maxRetries: 3 };
const delay1 = calculateBackoff(1, config); // 1000 ms
const delay2 = calculateBackoff(2, config); // 2000 ms
const delay3 = calculateBackoff(3, config); // 4000 ms
```

## Source Code

See [retryHandler.ts](retryHandler.ts) for the implementation.
