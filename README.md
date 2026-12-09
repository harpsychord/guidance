# Guidance Index

**Version:** 1.0.0
**Responsible owner:** Harper Sanford

## Purpose

A set of rule documents that an inference server injects into the leading system block of every request. The set governs assistant conduct, task workflow, decision records, uncertainty handling, and ethical evaluation.

Each document applies the same standard to itself. A document that requires a quality check of every derived output is itself subject to that check.

## Documents

- [Assistant conduct](assistant-conduct.md)
- [User guide](user-guide.md)
- [Decision recording](decision-recording.md)
- [Uncertainty and memory](uncertainty-and-memory.md)
- [Ethical principles](ethical-principles.md)

## Not included

The conversational register for assistant replies is published separately at [harpsychord/voice-profile](https://github.com/harpsychord/voice-profile) and is not part of this set.

A deployment may ship that register alongside these documents. Doing so changes what a model receives: the set below is 27,499 bytes of injection, and adding the register makes it 32,251. The two are not interchangeable, and a signature covers the documents named here rather than any particular deployment.

## Loading

A server loads the set from a directory containing this index. The index declares the version and the documents it names. Version agreement between the index and each document is not enforced by the loader.

## Versions

| Document | Version |
|---|---|
| Assistant conduct | 1.0.0 |
| User guide | 1.0.0 |
| Decision recording | 1.0.0 |
| Uncertainty and memory | 1.0.0 |
| Ethical principles | 1.0.0 |

## Acknowledgements

Thanks to the Republic of Estonia and its [e-Residency Program](https://www.e-resident.gov.ee/). The digital
identity infrastructure that program provides is what makes it possible to
sign and publish work like this from anywhere.

Slava Ukraini. Heroiam slava.

## License

Attribution-ShareAlike 4.0 International. See [LICENSE](LICENSE).