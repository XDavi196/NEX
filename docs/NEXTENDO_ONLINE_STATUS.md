# NEX — Nextendo online and BAAS integration status

Updated: 7 December 2026.

This file is the current status snapshot. Older BAAS/JWKS implementation notes in previous revisions are superseded by the explicit fail-closed boundary below. A successful build or protocol unit test is not proof of live BAAS, LoginEx, matchmaking or multiplayer.

## Source and build checkpoint

- Development branch: `nex/eden-v0.2.0-rc1-nextendo`
- Code baseline used by the latest verified build: `17560c73c2e5997ff8061c2b2c3ba6f1f3587317`.
- The BAAS/JWKS follow-up after that build changed documentation only; it did not alter application or native code.
- Latest verified Android build on this branch: Actions build #424, run [43593733232](https://github.com/XDavi196/NEX/actions/runs/43593733232), completed successfully.
- Published preview: [NEX v0.1.0-alpha.424](https://github.com/XDavi196/NEX/releases/tag/v0.1.0-alpha.424).
- The build confirms compilation and the checks reported by that workflow. It does not confirm live BAAS or multiplayer.

## Current official Nextendo contract

The [Nextendo Developer Documentation](https://wiki.nextendo.network/developers) currently documents these distinct credentials and steps:

1. NEX is a public OAuth application and must use Authorization Code + PKCE (S256). No client secret belongs in the Android package.
2. The player authorizes the `game.matchmaking` scope.
3. NEX exchanges its OAuth access token at `GET /api/nex-token` for a separate server-issued `nx2.` game token. The documented lifetime is 24 hours. The OAuth access token must not be substituted for this token.
4. The `nx2.` value is placed as the string-valued `nnex` claim inside the BAAS `id_token` that the game sends in NEX `LoginEx.extraData`.
5. Nextendo validates the BAAS signature, expiry and the player PID bound by the game token. A bare PID, OAuth token or empty `nnex` claim is not equivalent.

The documentation describes the emulator-side BAAS id_token profile (RS256, `iss`, `aud`, `typ=id_token`, `sub`, `jti`, device-related claims, `hm`, optional title version `tv`, and `nnex`). The public [nextendo-nex authbinding implementation](https://github.com/NextendoNetwork/nextendo-nex/blob/main/authbinding.go) confirms that the server extracts `nnex` from the JWT embedded in LoginEx extraData. That parser alone does not define the full trust/enrollment policy for a third-party signing key.

The public [baas-jwks service](https://github.com/NextendoNetwork/baas-jwks) describes serving a public JWK for RS256 BAAS id_token verification. Its public README does not specify a third-party client enrollment procedure, an NEX-specific accepted `jku`, key-registration authorization, or a complete client-attestation contract. Its published [`main.go`](https://github.com/NextendoNetwork/baas-jwks/blob/main/main.go) further says the JWKS is derived from the same fixed RSA private key used by `Ryujinx-Nextendo`'s `ManagerServer.GenerateIdToken()`, with the default `kid` `nextendo-baas-key-1`. This is not an NEX-issued key or permission to copy/reuse that private key.

## NEX implementation boundary

- NEX uses its own public Client ID and OAuth PKCE identity. It does not reuse credentials, tokens, private keys, JWKs or attestation material from another emulator.
- The OAuth access token and the server-issued `nx2.` game token are stored and handled as separate credential types.
- `GET /api/nex-token` remains the only supported source of the `nx2.` token; NEX treats it as opaque and does not synthesize or extend it.
- `NextendoBaasRuntime` intentionally has no installed token provider. Its provider resolver returns `null`, it clears the legacy BAAS signing-key material, and it clears the native ACC BAAS token cache.
- The native cache's compact-JWS shape check is only a bounded input check. It is not signature verification and must not be treated as proof of a valid BAAS token.
- The retired `NEXTENDO_BAAS_REGISTRATION_REQUEST.md` records the direct Nextendo response that third-party client-generated RS256 BAAS tokens and per-installation JWK registrations are not accepted. No later written authorization specific to NEX is recorded in this repository.

**Result: BAAS/ACC remains disabled (fail-closed).** NEX must not generate a client-signed BAAS JWT, publish or register an installation JWK, guess a `jku`, import a PEM, reuse another emulator's signer, or forward the OAuth/`nx2.` token as though it were a BAAS id_token.

## What is required to resume implementation

NEX needs explicit, current, written authorization from Nextendo that supersedes the earlier rejection and defines:

- Whether this NEX public Client ID may issue a client-generated RS256 BAAS id_token at all.
- The approved key enrollment/publication process, trusted HTTPS JWKS URL (`jku`), accepted `kid`, key rotation and revocation behavior.
- Exact accepted `iss`, `aud`, `sub`/PID binding, `typ`, `hm`, device claims, `tv`, time claims and token lifetime.
- Whether client attestation applies to NEX and, if so, its NEX-issued credential and exact signing/verification contract.
- The supported ACC/LoginEx handoff and a live test procedure for NEX.

Until those points are confirmed, keep the provider absent and the ACC cache empty. A successful OAuth sign-in, a valid `nx2.` token, an account-admission `allow: true` result, or a passing APK build does not waive this requirement.

## Multiplayer status

The SMM2 PRUDP/WSS client and networking changes remain client-side plumbing and test harnesses. The guest's complete BAAS-backed LoginEx, server-issued secure StationURL, secure PRUDP handshake, live matchmaking, peer signaling and two-device gameplay have not been demonstrated. Nextendo's public compatibility tracker must be checked for the current title/version state before making any compatibility claim.

See [NEXTENDO_EXTERNAL_BLOCKERS.md](NEXTENDO_EXTERNAL_BLOCKERS.md), [NEXTENDO_ANDROID.md](NEXTENDO_ANDROID.md), and [NEXTENDO_MULTIPLAYER_INTEGRATION.md](NEXTENDO_MULTIPLAYER_INTEGRATION.md) for implementation details and service-side blockers.
