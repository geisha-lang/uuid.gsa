# uuid.gsa (`geisha-lang/uuid.gsa`)

Pure-Geisha [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) UUID v4 and v7 library with strict parsing, canonical formatting, byte conversion, and monotonic sub-millisecond ordering.

## Features

- **`Uuid` value type**: immutable 128-bit identifier (`MkUuid { hi: Int64, lo: Int64 }`) with `Eq`, unsigned big-endian 128-bit `Ord`, `Show`, and `std.codec.Encode` instances.
- **UUID v4 (Random)**:
  - `v4(): Result Uuid UuidError`: uses two independent `std.rand.fromEntropy()` calls for 122 bits of random payload with version `4` and RFC 4122/9562 variant (`10xx`); **fails closed** with `Err(EntropyUnavailable)` on runtimes whose `fromEntropy()` is detected as a deterministic constant-step stub (such as Geisha `v0.3.0` JS / Wasm32).
  - `v4WithRng(rng)` / `v4FromI64(hi, lo)`: deterministic / caller-seeded generation, available on all targets (Native & JS).
- **UUID v7 (Unix Epoch Time-Ordered)**:
  - `v7(): Result Uuid UuidError`: monotonic UUID v7 backed by `sys.time.nowMs()` and a lazy module-level monotonic generator; **fails closed** with `Err(EntropyUnavailable)` on deterministic stub runtimes or `Err(TimestampExhausted)` at the 48-bit ceiling.
  - `V7Generator` (`v7GeneratorNew`, `v7GeneratorFromRng`, `v7Next`, `v7NextAt`, `v7FromParts`): implements RFC 9562 §6.2 Method 1 (12-bit dedicated monotonic counter in `rand_a` seeded with 11 random bits on each new millisecond, counter rollover timestamp advancement beyond 4096 UUIDs/ms, clock-rollback protection, and explicit `Err(TimestampExhausted)` at `maxV7TimestampMs = 281474976710655` ms so timestamps never wrap to `0`).
  - `timestampMs(u)`: extracts the 48-bit Unix millisecond timestamp from v7 UUIDs.
- **Constants & Inspection**: `nilUuid`, `maxUuid`, `maxV7TimestampMs`, `supportsDefaultEntropy`, `isNil`, `isMax`, `version`, `variant` (`VariantNcs`, `VariantRfc4122`, `VariantMicrosoft`, `VariantFuture`), `compareUuid`, `fromParts`, `uuidHi`, `uuidLo`.
- **Strict Parsing (`parseUuid`)**: returns `Result Uuid UuidError` (`InvalidLength`, `InvalidHexChar`, `InvalidSeparator`, `InvalidFormat`, `InvalidByteLength`, `InvalidByteValue`, `TimestampExhausted`, `EntropyUnavailable`). Accepts case-insensitive:
  - 36-char canonical hyphenated (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
  - 32-char simple hex (`xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`)
  - 38-char braced (`{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`)
  - 45-char URN (`urn:uuid:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
- **Formatting & Bytes**: `toString` (canonical lowercase 8-4-4-4-12), `toUpperString`, `toSimpleHex`, `toUrn`, `toBraced`, `toBytes` (16-element big-endian `MutArray Int`), `fromBytes`.

## Entropy & Target Notes (Fail-Closed on Deterministic Stub Runtimes)

- **Native targets (`linux-x86_64`, `darwin-arm64`, Windows)**: `std.rand.fromEntropy()` normally reads OS randomness (`arc4random_buf`, `/dev/urandom`, `BCryptGenRandom`), so `supportsDefaultEntropy()` returns `true` and `v4()`, `v7()`, and `v7GeneratorNew()` return `Ok(...)`.
- **JS & Wasm32 targets (Geisha `v0.3.0`)**: `std.rand.fromEntropy()` currently advances a fixed-step deterministic counter (`+ 0x9e3779b97f4a7c15`), so independent processes would otherwise produce identical UUID sequences. `supportsDefaultEntropy()` detects this deterministic constant-step stub (`false`) and `v4()`, `v7()`, and `v7GeneratorNew()` **fail closed** with `Err(EntropyUnavailable)`. On JS/Wasm32, inject host/WebCrypto randomness via `v4FromI64`, `v4WithRng`, or `v7GeneratorFromRng` (paired with `v7Next` / `v7NextAt`).
- **Scope limitation**: `supportsDefaultEntropy()` is specifically a guard against deterministic constant-step/constant `fromEntropy()` stubs (Geisha `v0.3.0` JS / Wasm32), **not** a cryptographic proof of OS CSPRNG health. On Native targets, if Linux `/dev/urandom` or Windows `BCryptGenRandom` fails, Geisha's C runtime silently falls back to a monotonic-clock + PID mix whose consecutive deltas are non-constant; `supportsDefaultEntropy()` cannot detect that degraded Native fallback.

## Usage

Add to your `geisha.toml`:

```toml
[deps]
uuid = { git = "github.com/geisha-lang/uuid.gsa", version = "0.1.0" }
```

```geisha
use uuid.{v4, v7, parseUuid, toString, toUrn, timestampMs, formatUuidError}
use std.option.{Some, None}
use std.result.{Ok, Err}
use std.str.{i64ToStr}

def main(): Void = {
    match v4() {
        Ok(id4) -> printLn("v4: " + toString(id4)),
        Err(e) -> printLn("v4 error: " + formatUuidError(e)),
    };
    match v7() {
        Ok(id7) -> {
            printLn("v7: " + toUrn(id7));
            match timestampMs(id7) {
                Some(ms) -> printLn("v7 timestamp (ms): " + i64ToStr(ms)),
                None -> (),
            }
        },
        Err(e) -> printLn("v7 error: " + formatUuidError(e)),
    };
    match parseUuid("550e8400-e29b-41d4-a716-446655440000") {
        Ok(u) -> printLn("parsed: " + toString(u)),
        Err(e) -> printLn("error: " + formatUuidError(e)),
    }
}
```

## Development

```sh
geisha check
geisha doc uuid
geisha test
```
