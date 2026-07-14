# ChthonicRealm — Extending

## What it reaches into

**Hades** gains `abduct`, `judge_shade` and `gate`. **Demeter** gains `mourn` — nothing grows,
anywhere, on the entire server, until she gets her daughter back. It is the most destructive power in the
plugin and it does not hurt a single person directly.

**Cancels `PlayerReincarnatingEvent`** until you have crossed the river — which is not a mercy, it's Lethe.
And the **Golden Bough** is granted as a key into *OlympianOrder's* underworld via `realms.grant`.

## The hole it opens in itself

**`chthonic:retrieval`** → contribute a `Retrieval`.

A way back from the dead. Orpheus is only the first — Odysseus will dig a trench; Heracles just walks in and takes what he came for.

```kotlin
compileOnly("net.crewco:chthonicrealm:0.1.0")   // for the type
// addon.yml:  depends: [ ChthonicRealm ]

mythos.extensions.contribute(Retrieval.POINT, ...)
```

**Load order does not matter.** `consume` replays every contribution already posted and receives
every one posted afterwards — so your jar may load before or after this one, and neither cares.
