# Guardian Static Security Checklist for Declarative MCP Connectors

> Adapted from **Prefy Connector Mint** ([prefy.com/guides/connector-mint-custom-apis](https://prefy.com/guides/connector-mint-custom-apis)). Use this checklist to audit any declarative OpenAPI/REST → MCP connector before enabling it for AI agents.

## 1. Zero-LLM Vault (Credential Isolation)
- [ ] Zero raw API keys, OAuth secrets, cookies, or passwords appear anywhere in the manifest JSON.
- [ ] Credentials are referenced exclusively via an opaque vault URI (`vault://...`) resolved only by the transport runner.
- [ ] Outbound error messages and HTTP debug logs strip `Authorization`, `Cookie`, and `X-API-Key` headers before returning responses to the LLM.
- [ ] Least-privilege scopes are used (for example, Stripe restricted read-only keys for reporting workflows).

## 2. SSRF & Network Boundary Checks
- [ ] `baseUrl` uses `https://` only (no plaintext `http://`, `file://`, `gopher://`, or `ftp://`).
- [ ] `allowedHosts` lists exact FQDNs (no `*` wildcards and no user/LLM-controlled hostname interpolation).
- [ ] `followRedirects` is set to `false` (prevents open-redirect SSRF pivots into internal metadata services).
- [ ] DNS resolution blocks loopback (`127.0.0.0/8`, `::1`), link-local / cloud metadata (`169.254.169.254`), and private RFC 1918 ranges unless explicitly authorized for an internal corporate gateway.
- [ ] Path parameters are strictly URL-encoded and validated against regex patterns (blocks `../` path traversal).

## 3. Destructive Route & Approval Gate Policy
- [ ] Every endpoint is explicitly classified as `read` or `write`.
- [ ] `DELETE`, bulk-update, payment, payout, email-sending, and permission-changing routes are either omitted or marked `"approvalRequired": true`.
- [ ] Read-only REST audit connectors omit all non-`GET` methods entirely (for fixed-operation GraphQL endpoints over `POST`, only allowlisted read queries with no mutations may be marked `read`).
- [ ] Approval cards display the exact target host, action summary, and key parameters bound to the request payload.

## 4. Payload & Context Hygiene
- [ ] Maximum response size and timeout (`timeoutMs`) are bounded to protect agent context windows and prevent hangs.
- [ ] Untrusted API response bodies are treated strictly as data (never trusted as system instructions).
- [ ] Every tool call writes an immutable entry to the workspace audit log (timestamp, tool name, status code, approval reference — never secret values).
