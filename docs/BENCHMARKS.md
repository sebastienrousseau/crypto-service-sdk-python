<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->
<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->

# Benchmarks

Client-side serialization, response decoding, RFC 9457 problem parsing,
and loopback round-trip latency measured with `pytest-benchmark`
(`make bench`).

## Scenarios

The same names in every Crypto Service SDK:

| Scenario | Measures | Network |
| :--- | :--- | :--- |
| `encode_request` | A `/v2/hash` body as JSON bytes and the request headers | None |
| `decode_response` | A recorded `/v2/hash` 200 response to its `data` | None |
| `decode_problem` | A recorded `validation-failed` 400 to a `Problem` | None |
| `round_trip_hash` | `Client.hash` against a local crypto-server, connection warm | Loopback |

The recorded responses are in `benchmarks/responses/`, captured from
crypto-server at the commit in `ci/server.ref`.

## Results

Measured on 2026-11-30 with `make bench`:

- **Hardware**: Apple A18 Pro (6 cores, arm64, 8 GiB RAM)
- **OS**: macOS 27.2.1 (Darwin 27.2.0)
- **Python**: CPython 3.14.10 (`pytest-benchmark` 5.3.1)
- **Server**: `crypto-server` `0.0.41` at `a80399ea43a0f526e23bfb451e679a3ad45586d6` (Node.js v26.13.1, loopback HTTP/1.1)

| Scenario | Min (µs) | Median (µs) | Mean (µs) | Max (µs) | Rounds |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `encode_request` | 2.00 | 2.46 | 2.58 | 51.46 | 48,291 |
| `decode_response` | 1.87 | 2.13 | 2.27 | 104.87 | 40,956 |
| `decode_problem` | 4.54 | 5.04 | 5.44 | 263.75 | 29,925 |
| `round_trip_hash` | 793.79 | 1,263.00 | 1,510.59 | 4,542.46 | 20 |

## Method

pytest-benchmark (`make bench`), on an idle machine, with the default
calibration for the client-side scenarios and a fixed number of rounds
(`CRYPTO_SERVICE_BENCH_ROUNDS`, default 20) for the round trip, which
runs only when `CRYPTO_SERVICE_URL` is set. The server meters each
principal (60 requests a minute by default), so the round trip retries
429 answers; a run long enough to hit the quota measures the quota, not
the client. CI smoke-runs every scenario and asserts nothing about
speed.
