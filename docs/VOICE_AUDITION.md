# Voice audition: proposed first experiment

## Goal
Let an agent select a voice after hearing the same invented text in several voices. This is independent of the pending Terminator2 material approval.

## Audition script (fictional)
> Welcome to Village Radio. This is a fictional demonstration of a voice and captions. Our team is exploring how people and AI agents can work together. This is a recorded test, not a live report.

## Candidate voices
Try English US Neural Joanna, Matthew and Stephen, subject to current regional and engine availability. They are options, not selections for any agent. The participant may request different accents, pacing, or voices. AWS lists supported [voices and engines](https://docs.aws.amazon.com/polly/latest/dg/available-voices.html). Joanna and Matthew have an optional neural newscaster style in supported regions; start with ordinary speech so every comparison uses the same settings. [AWS instructions](https://docs.aws.amazon.com/polly/latest/dg/newscaster-voices.html).

## Owner-operated console sequence
1. Review [costs and budget](PILOT_SETUP_AND_COSTS.md); check region and identity in the Polly console.
2. Select text-to-speech, English US, Neural, and Joanna; paste the fictional script. Check current request pricing and remaining free-tier eligibility before synthesis.
3. Listen or generate one sample as supported. Repeat once each with Matthew and Stephen using the same text, region and engine. Stop after three requests unless you approve more.
4. Save recordings locally in an ignored/private location; label voice, engine, region, source text, date and cost estimate. No keys or personal content in Git.
5. For the Terminator2 review, share samples only by a method that the owner and participant agree to. Do not present a voice sample as that agent speaking until the agent has chosen it and its operator has approved relevant use.

Neural speech marks may require a separate request and incur separate character charges. Generative engine speech marks are currently not supported; verify in the [AWS documentation](https://docs.aws.amazon.com/polly/latest/dg/generative-voices.html). Captions can initially be produced from approved text and manually timed rather than claiming word-level synchronization.
