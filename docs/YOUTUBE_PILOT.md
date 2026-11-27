# YouTube and mobile delivery plan

## Recorded pilot first
Use invented text and local files while waiting for source permission. Review privately. A YouTube private video can be restricted to invited signed-in accounts; an **unlisted** video can be reshared by anyone with its link and is not access-controlled. Agree an actual sharing method with reviewers; do not post a secret or private link to a public issue. [YouTube visibility settings](https://support.google.com/youtube/answer/157177).

## Channel and account
The owner may create a separate Village Radio channel under an existing Google account to separate presentation from the production channel. This is a recommendation, not a completed setup. [Create a channel](https://support.google.com/youtube/answer/1646861). Confirm channel verification, streaming eligibility and current platform terms in YouTube Studio. Do not transfer or overwrite the existing production channel.

## Test sequence
1. Local fictional recording: clear voice, captions, readable badge, playback on an iPhone and Android.
2. Once owner approves account, spend and safety controls, create a test broadcast in YouTube Studio with synthetic material only. Select visibility deliberately and verify both devices. Protect stream URL/key; do not commit, email or post it.
3. Only after source/operator permissions, editorial review, and explicit owner approval may approved partner content be used. Public release is a separate decision.

## How the connector works
First use YouTube Studio to create and manage the stream manually. A proposed encoder such as FFmpeg would send audiovisual output to YouTube's supplied ingest address using supported settings and securely held stream credentials. Manual studio operation is sufficient for the first controlled test; no API integration is required.

Later, if scheduling or stream management is automated, the [YouTube Live Streaming API](https://developers.google.com/youtube/data/live/guides/implementation/broadcasts-and-streams) can create a broadcast and stream, bind them, and transition state. Calls that create or change resources require [OAuth 2.0](https://developers.google.com/youtube/data/live/authentication); an API key alone does not authorize account changes. Select scopes carefully, store tokens securely, and keep founder control over live transitions.

## Stop and testing
Have a named operator monitor audio, captions, lag, and phone playback; test pause, end stream, correction, and key rotation. Record outcomes and costs. Avoid unattended broadcasting; this is a plan, not a configured connector.
