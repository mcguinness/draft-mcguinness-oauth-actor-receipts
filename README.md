<!-- regenerate: off (set to off if you edit this file) -->

# OAuth Actor Receipts for Delegation Provenance

This is the working area for the individual Internet-Draft, "OAuth Actor Receipts for Delegation Provenance".

Companion profile for issuer-signed provenance.  Each authorization server that adds a visible actor hop signs a receipt JWT for that hop; receipts travel with the token in the `actor_receipts` array, linked by previous-receipt hashes and preserved byte-for-byte, so recipients validate every prior hop against the issuer that created it rather than trusting the current issuer's retelling.  Supports progressive deployment through partial coverage, opaque tokens through introspection delivery, and completeness attestation through `actor_receipts_complete`.

* [Editor's Copy](https://mcguinness.github.io/draft-mcguinness-oauth-actor-receipts/#go.draft-mcguinness-oauth-actor-receipts.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-actor-receipts)
* [Individual Draft](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-actor-receipts)
* [Compare Editor's Copy to Individual Draft](https://mcguinness.github.io/draft-mcguinness-oauth-actor-receipts/#go.draft-mcguinness-oauth-actor-receipts.diff)

It builds on the [OAuth Actor Profile for Delegation](https://github.com/mcguinness/draft-mcguinness-oauth-actor-profile), which the OAuth Working Group has adopted.  This draft's history was moved here from that repository.

## Companion Sketches

Early-stage architectural sketches for further companions (transparency logging, capability-token alternatives) live in [proposals/](proposals/README.md).

## Contributing

See the
[guidelines for contributions](https://github.com/mcguinness/draft-mcguinness-oauth-actor-receipts/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
