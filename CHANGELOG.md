# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-16

### Changed

- The OAuth client now uses `oauth4webapi` 3.8.9 or later in the 3.x line. The published package still supports Node.js 20 and the existing Vue peer range.

## [1.0.3] - 2026-11-16

### Fixed

- `logout()` bound directly to a click (`@click="logout"`) no longer sends the click event as the logout hint. Vue passes the event as the first argument, so the end-session request carried `logout_hint=[object PointerEvent]`; a hint that is not a string is now ignored. The README example used that binding and now calls `logout()`.

## [1.0.2] - 2026-11-16

### Added

- CommonJS code can `require()` the package and its subpaths. The package still ships ES modules only, which Node loads through `require()` from 20.19 and 22.12 on; until now `exports` had no condition for `require()` to resolve, so it failed with `ERR_PACKAGE_PATH_NOT_EXPORTED`. CommonJS projects type-checking with TypeScript need `module: "nodenext"`, since `"node16"` models a Node version that cannot `require()` an ES module. Bundled code should keep using `import`: with `require()`, a bundler such as webpack resolves `vue` to its CommonJS build in your code and to its ES module build in this package, so the app runs two copies of Vue and `useOAuthClient()` cannot find the client.

### Changed

- The TypeScript sources published under `src/` import each other with a `.js` extension, as TypeScript expects in ES modules. A bundler that compiles them directly through the `@volverjs/auth-vue/src/*` export has to map `.js` to `.ts`: Vite does it on its own, webpack needs `resolve.extensionAlias`.

### Fixed

- The type declarations now resolve under `moduleResolution: "node16"` and `"nodenext"`. They imported each other without a file extension (`'./OAuthClient'`, `'./Storage'`), which those modes do not resolve in an ES module package, so the types behind them were lost. From the root entry, `createOAuthClient()` returned a client without `initialize()` and the other `OAuthClient` methods, and `OAuthClient`, `LocalStorage`, `SessionStorage` and `Storage` were typed `any`; the `local-storage`, `session-storage` and `oauth-client` subpaths lost the `Storage` type, so the methods `LocalStorage` and `SessionStorage` inherit from it and the `storage` option went unchecked ([#66](https://github.com/volverjs/auth-vue/issues/66)). The built JavaScript in `dist` is unchanged.

## [1.0.1] - 2026-10-26

### Fixed

- The Claude Code plugin now passes strict marketplace validation and follows the latest release, so installed copies receive skill updates instead of staying pinned to 1.0.0.

### Security

- Updated the development toolchain (Vite, Vitest, happy-dom and their transitive packages) to fix the vulnerabilities reported by `pnpm audit`. The published package and its runtime dependency `oauth4webapi` were not affected.

## [1.0.0] - 2026-09-24

First stable release.

### Added

- `storageType` option (`'local' | 'session'`) to choose where the refresh token, code verifier and `state`/`nonce` are persisted, without instantiating a storage manually.
- CSRF protection: a random `state` is now generated, sent and validated during the authorization code flow.
- OpenID Connect `nonce`: generated, sent and validated against the returned `id_token` when the `openid` scope is requested.
- Type augmentation for `this.$vvAuth` (Vue Options API) when the plugin is installed with `{ global: true }`.
- SSR-safe construction: no access to `document`/`window` at import or server-side rendering time.
- OIDC RP-Initiated Logout hints: `logout()` now sends the last id token as `id_token_hint`, together with `client_id`, on the end-session redirect. Both parameters are optional per spec, but many authorization servers require the hint to identify the session to terminate.
- `idToken` getter: the OpenID Connect id token as a readonly reactive ref. It is persisted next to the refresh token, so the logout hint survives a page reload.
- Resource indicators (RFC 8707): the new `resource` option (string or array) is sent on the authorization request and on both token requests. `handleCodeResponse()` and `initialize()` now accept request options with `additionalParameters`, like `refreshToken()` already did; a `resource` passed per call overrides the configured one.

### Changed

- **Breaking:** upgraded `oauth4webapi` to 3.x.
- **Breaking:** removed the `tokenEndpointAuthMethod` option from the `OAuthClient` constructor; use `clientAuthentication` instead.
- `initialize()` now completes an authorization code redirect (a `code` present in the URL) before attempting a token refresh.
- A failed token refresh now clears the stored refresh token instead of retrying a doomed refresh on every `initialize()`.
- `loggedIn` and `accessToken` now return stable reactive references instead of a new one on every access.
- Storage persistence is now synchronous, so values are written before a navigation (`logout`/`authorize`).
- Migrated the type generation from `vite-plugin-dts` to `unplugin-dts`.
- Set `moduleResolution` to `bundler` and the `vue` peer dependency to `^3.5.0`.
- Dependencies update.

### Fixed

- Storage keys are now scoped using a prefix match, preventing collisions for keys that contain the base key as a substring.
- `Storage.clear()` no longer skips entries (keys are collected before deletion) and is a no-op when no base key is set, so it never wipes unrelated storage.
- `Storage.has()` no longer reads the value twice.
- Fixed `OauthClient` casing to `OAuthClient` in `exports` and `typesVersions`.
- Corrected the README and JSDoc examples (composable import, storage support typo, `get()` returning `undefined` for a missing key).

## [0.0.3] - 2025-10-02

### Added

- `refreshToken()` options parameter.

### Fixed

- Dependencies update.

## [0.0.2] - 2023-05-15

### Added

- Test with Vitest.

## [0.0.1] - 2023-03-29

### Added

- `LocalStorage` a class to store data in the browser's local storage;
- `SessionStorage` a class to store data in the browser's session storage;
- `OAuthClient` a class to handle OAuth2 authentication.

[1.0.4]: https://github.com/volverjs/auth-vue/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/volverjs/auth-vue/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/volverjs/auth-vue/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/volverjs/auth-vue/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/volverjs/auth-vue/compare/v0.0.3...v1.0.0
[0.0.3]: https://github.com/volverjs/auth-vue/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/volverjs/auth-vue/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/volverjs/auth-vue/releases/tag/v0.0.1
