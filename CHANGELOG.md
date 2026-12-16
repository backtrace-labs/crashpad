# Backtrace Crashpad Release Notes

## Version 0.3.1

Improvements
- Android: Updated the bundled OpenSSL from 1.1.1o to 3.5.10 (LTS). TLS 1.3 uploads now offer the hybrid post-quantum key exchange `X25519MLKEM768` and fall back to a classical key exchange when the server does not support it.
- Android: OpenSSL symbols are no longer exported by the library that links Crashpad, which avoids clashes with another OpenSSL or BoringSSL in the same process.

Note
- Android: Uploads to Backtrace-hosted endpoints are not affected. The bundled OpenSSL is now a TLS 1.2 / 1.3 client build without legacy algorithms, a self-hosted server can no longer be reached if it presents a DSA or SHA-1-signed certificate, or only offers Camellia, ARIA, SEED or IDEA cipher suites.
- Android: The distribution zip no longer contains curl headers. Crashpad does not use curl on Android, and no curl library was ever shipped with them.

Bugfixes
- Android, and any build that selects the socket HTTP transport (`CRASHPAD_HTTPS_TRANSPORT=OPENSSL` or `NONE`): minidump uploads now send a `Host` header (the URL's authority, default port omitted), hostname-routed edges, load balancers and proxies no longer reject them.
- Socket HTTP transport: upload failures are logged (`HTTP status N`, `malformed HTTP status line`) instead of failing silently, a status-line length check that could index past the end of a 12-byte line is fixed.
- macOS: Universal builds (`CMAKE_OSX_ARCHITECTURES=x86_64;arm64`) no longer fail, the Mach interface generator now runs for every requested architecture.

## Version 0.3.0

Improvements
- Windows: Added `crashpad_handler.pdb` and `crashpad_handler.sym` to the zip.
- Windows: `client.lib` now embeds debug information.
- All platforms: Binaries are now optimized Release builds.
- Linux, Android: Attachments can be added after initialization.

Bugfixes
- Android: Pending reports are no longer dropped when an upload asks for a retry.

Note
- Windows: The handler executable is now `crashpad_handler.exe` (was `handler.exe`).
