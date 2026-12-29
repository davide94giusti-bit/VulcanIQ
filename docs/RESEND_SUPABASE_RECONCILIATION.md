# Resend / Supabase production reconciliation

This document records a code-alignment gap found during a read-only comparison of Supabase Production and GitHub `main`.

## Production-only function restored to source control

The deployed Supabase function `send-participant-terms-invitation` was active (version 5) but absent from the repository. Its deployed source and its email-template dependency have been added here:

- `supabase/functions/send-participant-terms-invitation/index.ts`
- `supabase/functions/_shared/participantTermsInvitationEmail.ts`

The function uses a one-time, hashed participant-terms token, issues it through database RPC, sends the invitation via the shared Resend helper, and revokes the invitation if email delivery fails.

## Existing booking notification discrepancy

The deployed `notify-new-request` function (version 24) is older than the repository implementation. The repository implementation includes:
- fetching the authoritative booking/gift-card row from the database;
- origin allowlisting for browser requests;
- admin notification ingestion.

Do not deploy older production code over the repository version. Review the repository implementation and deploy it only after required environment variables and behavior have been verified.

## Required configuration review before deployment

Never commit secret values. Verify these names and values in Supabase Edge Function secrets:
- `RESEND_API_KEY`
- `REQUEST_NOTIFICATION_WEBHOOK_SECRET`
- `REQUEST_NOTIFICATION_RECIPIENTS`
- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY` or the supported legacy service-role credential
- `PARTICIPANT_TERMS_DELIVERY_SECRET`
- `PARTICIPANT_TERMS_ACCEPTANCE_BASE_URL`
- Optional: `PARTICIPANT_TERMS_FROM_EMAIL`

The weekly recap has its own sender/recipient and schedule configuration; verify those separately before deploying it.

## Safety

This change only restores the deployed participant invitation source to GitHub. It does not deploy Edge Functions, change Supabase secrets, alter database objects, or send emails.
