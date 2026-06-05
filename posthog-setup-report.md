<wizard-report>
# PostHog post-wizard report

The wizard has completed a deep integration of PostHog analytics into the COPA AI Access Grantor FastAPI application. Three bugs in the existing integration were fixed, three new events were added for operator login/logout tracking, environment variables were verified, and a new dashboard with five insights was created.

**Fixes applied to `app.py`:**

- **`_capture` API bug** — the function mixed the module-level context API (`new_context`, `identify_context`) with the Posthog instance API, passing the event name as `distinct_id` so no events were correctly attributed. Fixed to call `posthog_client.capture(distinct_id, event, ...)` directly.
- **Duplicate `app = FastAPI(...)` instantiation** — the app was created twice; the second call (without `lifespan=lifespan`) overwrote the first, preventing `posthog_client.flush()` from running on shutdown. Fixed by keeping one instantiation with the lifespan.
- **Unused imports** — removed `identify_context` and `new_context` which were no longer needed.

**Events tracked:**

| Event | Description | File |
|---|---|---|
| `access granted` | Full grant workflow completed: Auth0 account, 1Password item, share link, and welcome email sent. Properties: `connection`, `country`, `organisation`. | `app.py` |
| `access grant failed` | Grant workflow failed at a specific step. Properties: `failed_step` (password / 1password / share / auth0 / email), `connection`, `country`, `organisation`. | `app.py` |
| `access revoked` | Access revocation completed (Auth0 and 1Password removed). Properties: `connection`. | `app.py` |
| `access revoke failed` | Revocation workflow failed. Properties: `failed_step` (auth0 / 1password), `connection`. | `app.py` |
| `user_logged_in` | Staff operator authenticated successfully. Distinct ID is the operator's username. | `app.py` |
| `user_login_failed` | Login attempt failed due to invalid credentials. | `app.py` |
| `user_logged_out` | Staff operator logged out. Distinct ID recovered from session cookie. | `app.py` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- [Analytics basics (wizard) — Dashboard](https://eu.posthog.com/project/182672/dashboard/726823)
- [Access grants over time](https://eu.posthog.com/project/182672/insights/63CvgmXv)
- [Access grant failures by step](https://eu.posthog.com/project/182672/insights/9rPWHrZD)
- [Access revocations over time](https://eu.posthog.com/project/182672/insights/H5hL9qHh)
- [Staff login activity](https://eu.posthog.com/project/182672/insights/Zhd0jIwm)
- [Grant success rate](https://eu.posthog.com/project/182672/insights/3gfdhvhX)

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
