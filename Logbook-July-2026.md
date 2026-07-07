## Tuesday 7th

### Project rename and public release (PV)

- Renamed the project from cardano-aid to cardano-keri, including the
  Haskell namespace (`Cardano.KERI.AID.*`), the Aiken package, and the
  value-write signing domain with regenerated test vectors
  ([#51][i51], [#52][52]).
- Published the repository. Meeting material stays out of the public
  tree and history; issues and milestones were carried over with their
  original numbers.
- Docs now deploy to [GitHub Pages](https://lambdasistemi.github.io/cardano-keri/)
  on main, with PR previews on the shared preview host; README refreshed
  ([#53][i53], [#54][i54], [#55][55]).
- Repo-quality audit against the org standard: ruleset + topics applied;
  CI hardening, dev-shell cabal, release pipeline, and constitution
  tracked as [#56][i56], [#57][i57], [#58][i58], [#59][i59].

[51]: https://github.com/lambdasistemi/cardano-keri/issues/51
[52]: https://github.com/lambdasistemi/cardano-keri/issues/52
[i51]: https://github.com/lambdasistemi/cardano-keri/issues/51
[55]: https://github.com/lambdasistemi/cardano-keri/pull/55
[i53]: https://github.com/lambdasistemi/cardano-keri/issues/53
[i54]: https://github.com/lambdasistemi/cardano-keri/issues/54
[i56]: https://github.com/lambdasistemi/cardano-keri/issues/56
[i57]: https://github.com/lambdasistemi/cardano-keri/issues/57
[i58]: https://github.com/lambdasistemi/cardano-keri/issues/58
[i59]: https://github.com/lambdasistemi/cardano-keri/issues/59
