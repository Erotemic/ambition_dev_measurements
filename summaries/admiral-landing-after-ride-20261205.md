# Admiral landing after ride release

2026-12-05. The fighter brain uses the `Released` phase after the shark's
native lease ends. It steers the rider toward the visible floor while the
rider can still descend onto it. It reads current ground contact before it
resumes ordinary combat. Hitstun or a missed descent returns control to the
shared fighter decision.

The focused test with no visible opponent failed on `70be57bb00` with
`None` at the first airborne tick after release. The same test passed with
the landing change. The fighter test filter passed 143 tests and skipped
2 opt-in tests.

In the campaign executable's Smash test, the shipped CPU started below
the main platform. The two normal runs started on opposite sides. The
third run shortened the native lease while the rider was above and outside
the left lip. Each run observed an expired lease, more than one airborne
tick after release with no attack, jump or burst input, contact on the
main floor and a return to ordinary fighter input. The CPU kept its stock
in all three runs. The headless test took 41.45 s in this VM.

The brain observes current ground contact. The live test also checks the
contact against the main floor's geometry. Contact identity and the carried
route forecast remain open under REC1.
