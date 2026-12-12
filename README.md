# ID reader .NET — Remote onboarding check

Verifies a new user during a fully remote sign-up. This repo is the ID reader .NET version (C#).

The user uploads an ID, takes a selfie, and we match the two before the account is created.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## See also

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Small PRs welcome. Nothing here is set in stone.
