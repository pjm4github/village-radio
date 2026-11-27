# Village Radio pilot: accounts, costs and owner setup

Last researched: 2026-11-27. The founder chose a **$25/month AWS alert threshold**. This is not a guaranteed maximum bill. No AWS resources or paid services are provisioned by this document.

## Decisions recommended for review

- **AWS:** Begin by inspecting the existing account and its billing. If it supports AWS Organizations, prefer a separate Village Radio member account for isolation and cost attribution, paid by the existing management account. Creating an organization has consequences for existing billing and access; review before enabling it. For a tiny voice-only experiment a separately tagged workload in the existing account is simpler, but isolates less. A completely independent AWS account is an alternative if separate billing is required; account eligibility, free tier and card requirements must be checked in the console.
- **YouTube:** Use the existing Google login and consider creating a separate Village Radio channel under it, rather than changing or transferring the production channel. This keeps the channel identity distinct. Verify channel and live-stream eligibility before any test. A second channel can still have public-facing identity; do not create it until the founder chooses.
- **GitHub:** Keep the existing private repository private. Prepare a sanitized, separate collaboration repository only if the founder chooses its visibility and access. See [collaboration](COLLABORATION.md).

Sources: [AWS Organizations and consolidated billing](https://docs.aws.amazon.com/us_en/awsaccountbilling/latest/aboutv2/useconsolidatedbilling-procedure.html), [create a YouTube channel](https://support.google.com/youtube/answer/1646861), [GitHub personal repository permissions](https://docs.github.com/en/account-and-profile/reference/permission-levels-for-a-personal-account-repository).

## What the founder can do now

1. Sign into the [AWS console](https://console.aws.amazon.com/). In **Billing and Cost Management → Payment preferences / Payment methods**, inspect the existing payment method. Add or change a card yourself only if necessary. Never paste card details, access keys or passwords into an issue or chat.
2. Review **Bills**, **Cost Explorer**, current account type and whether an organization already exists. Do not change the billing owner or create a member account until its impact is understood.
3. In **Billing and Cost Management → Budgets**, create a monthly cost budget with an intended $25 threshold and email alerts at 50%, 80%, 100% actual and 100% forecast where available. Use an account filter for a dedicated member account; tag-filtered views depend on activating cost allocation tags. Record the configuration and confirm the email subscription.
4. Use [Amazon Polly console](https://console.aws.amazon.com/polly/) in a region supporting the selected voice and engine. Review prices before pressing Listen or downloading; requests can be chargeable. For the first audition use only the invented script in [voice audition](VOICE_AUDITION.md).
5. In [YouTube Studio](https://studio.youtube.com/), inspect the current channel and live eligibility. Choose whether to create a separate channel before changing anything. There is no need to share a channel password or stream key to discuss the pilot.

## Cost guardrails

- $25 is a notification threshold, **not a hard cap**. AWS billing and alerts may lag; costs can continue and exceed $25. [AWS warning](https://docs.aws.amazon.com/cost-management/latest/userguide/bcm-lite-view-budget.html).
- Require an explicit founder-set per-run character limit and explicit approval for paid experiments. Start with three short synthetic auditions, then stop; do not run unattended loops.
- Record region, voice, engine, characters, number of requests, estimate, owner and date before each batch. Check actual bills after tests.
- Avoid an always-on server for the first recording. Stop/terminate only resources you created and have identified; storage, static IPs, data transfer and logs may continue to cost money. Confirm in Billing.
- AWS Budgets actions and quotas may mitigate some spend but cannot guarantee a cap; design tested, service-specific controls and a manual stop. Never assume that budget alerts shut down usage.
- If creating an Organizations member account, the management account generally pays its charges; a separate credit card is not inherently required. Check actual billing setup in your account.

## Polly indicative usage estimate

[AWS Polly pricing](https://aws.amazon.com/polly/pricing/) lists, outside applicable free tiers, Standard $4, Neural $16, Generative $30 and Long-Form $100 per million characters for the listed rates; region and current pricing must be verified. This is usage pricing, not a quote.

Illustration: three voices × 400 billed characters = 1,200 characters. Neural speech alone: 1,200 / 1,000,000 × $16 = **$0.0192**. Re-synthesis, separate speech-mark requests, storage, requests, tax and other services add costs. Do not assume a free tier applies to an existing account. Credits or eligibility must be checked in that account.

## Gates

1. Founder selects account/channel and confirms $25 alert.
2. Verify actual billing and set spending alerts before paid requests.
3. Generate synthetic voice samples; no Terminator2 source material until operator permission.
4. For Terminator2, obtain explicit permission for selected material, storage, TTS processing and private sharing. Public use needs separate permission.
5. Build and review a private recording; only later plan a synthetic test stream.
6. No partner gets AWS, YouTube, GitHub or payment access unless the founder explicitly chooses and authorizes scope.
