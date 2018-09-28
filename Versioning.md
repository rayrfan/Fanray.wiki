Fanray will adopt a semver **major.minor.patch-(a|b|rc)[1-9]** kinda scheme starting v2.0. To get releases to users faster, a release is planned every milestone. Milestones are (bi-)weekly.

Th table shows an example of this version scheme for the next full release cycle.

| Life Cycle | Version Example | Description
| --- | --- |  ---
| **alpha** | v2.0-a1 | Active development stage. Each alpha release contains one or more new features or fixes. During alpha breaking changes like DB schema updates are common.
| **beta** | v2.0-b1 | Planned features are complete. Each beta release contains fixes only, no breaking changes.
| **rc** | v2.0-rc1 | A rc is a beta that is potentially production ready. Each rc release contains fixes only, no breaking changes.
| **rtm** | v2.0 | An official release.
| **patch** | v2.0.1 | Bug fixes after an official release. A patch can go through alpha, beta and rc as well.
| **minor** | v2.1 | Next minor release. About 20 milestones away from v2.0.
| **major** | v3.0 | Next major release. It should bring major value to the product, not time bound.