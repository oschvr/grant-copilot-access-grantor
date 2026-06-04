<wizard-report>
# PostHog post-wizard report

The wizard has completed a deep integration of PostHog analytics into the COPA AI Access Grantor FastAPI application. The app is a server-side admin tool with no user authentication — operators use it to provision and revoke COPA AI accounts by orchestrating Auth0, 1Password, and Resend. PostHog is initialized at module level via the `Posthog()` constructor with `enable_exception_autocapture=True`, registered for clean shutdown via `atexit` and a FastAPI lifespan context manager. A `_capture()` helper wraps every event in a `new_context()` + `identify_context()` block, using the stable server identity `copa_ai_access_grantor` as the distinct ID. No PII (email addresses) appears in any event properties.

| Event | Description | File |
|---|---|---|
| `access granted` | Fired when a new user's access has been fully provisioned: Auth0 account created, 1Password item stored with a share link, and welcome email sent. | `app.py` |
| `access grant failed` | Fired when the access grant flow fails at any step before full completion. Properties: `failed_step` (password / 1password / share / auth0 / email), `connection`, `country`, `organisation`. | `app.py` |
| `access revoked` | Fired when a user's access has been fully revoked: Auth0 account and 1Password item removed (or confirmed absent). Properties: `connection`. | `app.py` |
| `access revoke failed` | Fired when the access revoke flow fails at any step. Properties: `failed_step` (auth0 / 1password), `connection`. | `app.py` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- [Analytics basics dashboard](https://eu.posthog.com/project/182672/dashboard/725399)
- [Access grants over time](https://eu.posthog.com/project/182672/insights/CRZt9I3s)
- [Access revocations over time](https://eu.posthog.com/project/182672/insights/swPmawmz)
- [Grants vs revocations](https://eu.posthog.com/project/182672/insights/I8z2VD0Z)
- [Failed grants by step](https://eu.posthog.com/project/182672/insights/6YEA0mkr)
- [Grants by country](https://eu.posthog.com/project/182672/insights/Td383u4p)

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
