# Changelog

### 0.4.2 (2026-05-18)

* [PLT-3581] Add configurable sign-out URL via `--sign-out-url` / `OAUTH2_PROXY_SIGN_OUT_URL` to support non-standard IdP logout flows (e.g. Autentica/REDSARA)

### 0.4.1 (2026-03-25)

* [PLT-3959] Fix CVE-2026-25679: Bump Go stdlib from 1.25.3 to 1.25.8

### 0.4.0 (2026-02-25)

* [PLT-3428] Bump oauth2 proxy upstream version to 7.13.0
* [PLT-2291] Fix: Handle missing JWT cookie on oauth2-proxy logout
* [PLT-2674] Bump oauth2 proxy upstream version to 7.12.0
* [PLT-3777] Feature: Adaptate to Semantic Versioning

* Oauth2 proxy upstream version: 7.13.0

### 7.5.1-0.3.0 (2023-11-24)

* [EOS-12032] Use jwt session store

## Previous development

### 7.4.0-0.2.0 (2023-07-12)

### 7.1.2-0.1.1 (2023-02-01)

* [EOS-10808] Clear extra cookies with same domain as session cookie

### 7.1.2-0.1.0 (2022-07-21)

* Use new versioning schema
* Adapt repo to new CICD
* Bump alpine version to fix vulnerabilities
* [EOS-5416] Make sis path configurable
* [EOS-5112] Clear extra cookies whenever session cookie is removed
* [EOS-5112] Use extra cookies info from request
* Clear extra cookies on sign out
* Redirect to provider specific URL on sign out
* Add jwt session store
* Add sis provider
* Adapt repo to Stratio CICD flow
* Use https://github.com/oauth2-proxy/oauth2-proxy/releases/tag/v7.1.2 as base

### Branched to branch-6.1 (2020-12-09)

* Add tenant and groups to userinfo
* Add SIS provider and JWT session support
* Adapt repo to Stratio CICD flow
