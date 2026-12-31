# blood-webtransport

Standalone HTTP/3 WebTransport server written in Blood `v0.0.28`, extracted from [rhage](https://github.com/Zingzy/rhage).

The protocol stack runs in pure Blood with no Go runtime, no OpenSSL, and no `quiche` or `ngtcp2`. A single 572-line C11 file (`c/udp_batch.c`) handles batched non-blocking UDP socket I/O.

## What is included

- **TLS 1.3, QUIC v1, and HTTP/3 WebTransport.** In-tree `vtls` TLS 1.3, RFC 9000 QUIC v1 with RFC 9221 unreliable datagrams, RFC 9114 HTTP/3 with QPACK, and RFC 9297/WebTransport Extended CONNECT sessions supporting bidirectional streams, unidirectional streams, and unreliable datagrams.
- **In-process 13-day ECDSA P-256 certificates.** `src/cert.blood` mints self-signed `CA:FALSE` leaf certificates valid for 13 days with DNS and IP SANs (`localhost`, `127.0.0.1`, `::1`, plus caller-supplied hosts) and computes the raw DER SHA-256 hash in hex and base64 for Chrome `WebTransport` `serverCertificateHashes`.
- **Dual-stack batched UDP.** `src/udp.blood` and `c/udp_batch.c` bind IPv4 and IPv6 sockets on the same port and send or receive up to 64 datagrams per syscall via `sendmsg_x`/`recvmsg_x` on macOS and `sendmmsg`/`recvmmsg` on Linux, falling back to `sendto`/`recvfrom` elsewhere.
- **STUN demux and NAT hole-punching.** `src/stun_ice.blood` demultiplexes RFC 5389 STUN packets on the QUIC UDP socket via RFC 7983 first-byte framing, classifies NAT behavior, and exposes a rate-limited `POST /wt-punch` endpoint to send punch probes to a peer address.
- **DoS limits and low-latency datagram floor.** Stateless QUIC Retry token issuance kicks in when half-open handshakes reach `retry_after`, unvalidated peers stay bounded by the RFC 9000 section 8.1 3x anti-amplification cap, and `min_cwnd` (default 32 KiB) keeps real-time datagrams flowing instead of collapsing the congestion window. Verified live against Chrome 159 under 20% bursty UDP packet loss.

## Package layout

```text
package.blood          Blood v0.0.28 manifest and C11 FFI link config
c/udp_batch.c          Batched UDP shim (sendmsg_x on macOS, sendmmsg on Linux)
src/
  server.blood         RhageWTServer event loop, Extended CONNECT, /wt-punch
  cert.blood           13-day ECDSA P-256 self-signed leaf generator
  udp.blood            DualStackUdp wrapper and batch buffers
  stun_ice.blood       RFC 5389/7983 STUN codec, demux, and NAT probe helper
  wt_smoke_main.blood  Standalone echo/smoke entrypoint
  rhage_wt_tests.blood Unit and loopback integration tests
  vtls/                Pure-Blood TLS 1.3 and X.509 stack
  quic/                Pure-Blood QUIC v1 transport, router, and CUBIC pacing
  h3/                  Pure-Blood HTTP/3 and QPACK codec
  h3link/              QUIC-to-HTTP/3 session bridge
```

## Using as a Blood dependency

Add `blood_webtransport` to your `package.blood` with `allow_ffi: true` and import `blood_webtransport`:

```blood
Dep {
    name: "blood_webtransport",
    source: .Path { path: "../blood-webtransport" },
    caps: [.Fs, .Net, .Clock, .Random, .Stdio, .Env],
    allow_ffi: true,
}
```

`RhageWTServer.new(cfg)` binds the dual-stack UDP sockets, mints the 13-day P-256 certificate, and exposes `cert_info_json(host)` with the base64 and hex SHA-256 fingerprint for browser `WebTransport` clients. Drive the server with `wake_at(now)`, `step(now, wall)`, and `next_event()`.

## Verification

Requires Blood `v0.0.28` and `clang`:

```sh
clang -std=c11 -Wall -Wextra -Werror -pedantic -c c/udp_batch.c -o /tmp/bwt_check.o && rm -f /tmp/bwt_check.o
blood check --all-errors
blood lint
blood test
```

## Attribution and license

- Extracted from [rhage](https://github.com/Zingzy/rhage).
- Vendors and extends pure-Blood protocol packages from `CapacityLove/blood-net` and `vtls`. Upstream MIT license files remain in `src/vtls/LICENSE`, `src/quic/LICENSE`, and `src/h3/LICENSE-BLOOD`.
- Repository license: MIT (`LICENSE`).
