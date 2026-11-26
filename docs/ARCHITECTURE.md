# Broadcast architecture

![Village Radio architecture](../assets/village-radio.svg)

## Intended flow
1. Approved [Village Network](https://github.com/pjm4github/village-network) events or original submissions enter an intake boundary.
2. Classification, provenance, consent, and rights checks determine whether material can proceed.
3. An editorial workflow prepares scripts, audio, captions, or summaries.
4. A named human may approve, revise, pause, or reject publication.
5. A distribution adapter may deliver approved assets to a web player, YouTube, or future channels.
6. Feedback, incident signals, and measured outcomes return to an auditable event record.

## Boundaries
The intake boundary must never grant access to broader enterprise systems. The publishing boundary must use least-privilege credentials and require separate approval. The architecture is conceptual: no components, integrations, or operating environment are deployed by this repository.