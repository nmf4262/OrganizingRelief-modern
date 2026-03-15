# Open Questions and Parity Gaps

## Confirmed Gaps to Track

- The intended role-branching behavior of `/search` is clear from UI flow, but the current implementation likely miscomputes `isCitizen`.
- The urgency label mapping is inconsistent for value `2`:
  - forms show `Medium`
  - controller display logic can show `Major`
- "Sign Out" is presented in the UI, but there is no logout controller that clears session state.
- Resolved calls are deleted, so some historical parity data may already be unrecoverable in the legacy database.
- `session['municipality']` defaults to `Adjuntas` for providers after sign-up/login, which may be placeholder behavior rather than a real business rule.

## Recommended Parity Defaults for Rebuild

- Treat the numeric urgency values and status transition effects as the behavioral source of truth.
- Treat citizen routing as municipality hubs and provider routing as municipality calls.
- Treat provider municipality chat as a supported feature, but not the exact session-driven implementation.
- Treat "resolved" as a terminal visible state in the new system rather than deletion.

## Follow-Up Validation Targets

- Verify the live legacy app behavior of `/search` against both citizen and provider accounts.
- Verify whether providers are intentionally allowed to submit their own calls or whether this is just shared form reuse.
- Check whether any legacy data uses urgency value `0` outside provider-response workflows.
- Inspect seeded organization records to understand real provider onboarding expectations.
