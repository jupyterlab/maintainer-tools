# Changelog

<!-- <START NEW CHANGELOG ENTRY> -->

## 1.3.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e4b747b72b95be24110daf9bf2981615ca7b5ec6))

### Bugs fixed

- Retry on network error of yarn setup, do not drop yarn cache output [#317](https://github.com/jupyterlab/maintainer-tools/pull/317) ([@krassowski](https://github.com/krassowski), [@MUFFANUJ](https://github.com/MUFFANUJ))

### Maintenance and upkeep improvements

- Bump releaser pin [#325](https://github.com/jupyterlab/maintainer-tools/pull/325) ([@krassowski](https://github.com/krassowski), [@brichet](https://github.com/brichet))
- Fix `base-setup` failing on Ubuntu runners, drop `pipx` [#323](https://github.com/jupyterlab/maintainer-tools/pull/323) ([@krassowski](https://github.com/krassowski), [@Yann-P](https://github.com/Yann-P))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-11-30&to=2026-12-07&type=c))

@brichet ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Abrichet+updated%3A2026-11-30..2026-12-07&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-11-30..2026-12-07&type=Issues)) | @MUFFANUJ ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AMUFFANUJ+updated%3A2026-11-30..2026-12-07&type=Issues)) | @Yann-P ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AYann-P+updated%3A2026-11-30..2026-12-07&type=Issues))

<!-- <END NEW CHANGELOG ENTRY> -->

## 1.2.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1530cabdfcf312660a8ac0809a51d813f9111988))

### Bugs fixed

- Avoid excessive time spent on hashing twice for cache [#321](https://github.com/jupyterlab/maintainer-tools/pull/321) ([@krassowski](https://github.com/krassowski), [@jasongrout](https://github.com/jasongrout))

### Maintenance and upkeep improvements

- Bump Python versions: min 3.11, max 3.15 [#319](https://github.com/jupyterlab/maintainer-tools/pull/319) ([@Darshan808](https://github.com/Darshan808), [@krassowski](https://github.com/krassowski))
- Fix CI failing on `downstream_overrides` jobs [#318](https://github.com/jupyterlab/maintainer-tools/pull/318) ([@krassowski](https://github.com/krassowski), [@Yann-P](https://github.com/Yann-P))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-10-27&to=2026-11-30&type=c))

@Darshan808 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ADarshan808+updated%3A2026-10-27..2026-11-30&type=Issues)) | @jasongrout ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajasongrout+updated%3A2026-10-27..2026-11-30&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-10-27..2026-11-30&type=Issues)) | @Yann-P ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AYann-P+updated%3A2026-10-27..2026-11-30&type=Issues))

## 1.1.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...22ec9cf644b79483aca018ee41167c11e9783109))

### Bugs fixed

- Fix sniffing for global cache to properly set `restore-key` [#315](https://github.com/jupyterlab/maintainer-tools/pull/315) ([@krassowski](https://github.com/krassowski), [@Darshan808](https://github.com/Darshan808))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-10-26&to=2026-10-27&type=c))

@Darshan808 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ADarshan808+updated%3A2026-10-26..2026-10-27&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-10-26..2026-10-27&type=Issues))

## 1.1.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...da5d6f9d87319901b4f6a3226fe82dc327fb0841))

### Bugs fixed

- Do not set `restore-keys` when using global yarn cache in `base-setup` [#313](https://github.com/jupyterlab/maintainer-tools/pull/313) ([@Darshan808](https://github.com/Darshan808), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-10-19&to=2026-10-26&type=c))

@Darshan808 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ADarshan808+updated%3A2026-10-19..2026-10-26&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-10-19..2026-10-26&type=Issues))

## 1.1.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6ac6c6eb65f2d67c8b8973cc40ee3c004d24bae4))

### Enhancements made

- base-setup: install hatch with `uv pip` when uv is the package manager [#307](https://github.com/jupyterlab/maintainer-tools/pull/307) ([@Carreau](https://github.com/Carreau), [@krassowski](https://github.com/krassowski))

### Bugs fixed

- Remove `restore-keys` from the Python package manager cache [#312](https://github.com/jupyterlab/maintainer-tools/pull/312) ([@Darshan808](https://github.com/Darshan808), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-09-03&to=2026-10-19&type=c))

@Carreau ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ACarreau+updated%3A2026-09-03..2026-10-19&type=Issues)) | @Darshan808 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ADarshan808+updated%3A2026-09-03..2026-10-19&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-09-03..2026-10-19&type=Issues))

## 1.0.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6a2505f32b2605bd1c22260f48c78efea37b602e))

### Enhancements made

- Add reusable UI test report comment workflow [#301](https://github.com/jupyterlab/maintainer-tools/pull/301) ([@MUFFANUJ](https://github.com/MUFFANUJ), [@krassowski](https://github.com/krassowski), [@mfisher87](https://github.com/mfisher87))

### Bugs fixed

- Fix same-second timing vulnerability in update-snapshot-checkout [#310](https://github.com/jupyterlab/maintainer-tools/pull/310) ([@Yann-P](https://github.com/Yann-P), [@Carreau](https://github.com/Carreau), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-07-24&to=2026-09-03&type=c))

@Carreau ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ACarreau+updated%3A2026-07-24..2026-09-03&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-07-24..2026-09-03&type=Issues)) | @mfisher87 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amfisher87+updated%3A2026-07-24..2026-09-03&type=Issues)) | @MUFFANUJ ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AMUFFANUJ+updated%3A2026-07-24..2026-09-03&type=Issues)) | @Yann-P ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AYann-P+updated%3A2026-07-24..2026-09-03&type=Issues))

## 0.35.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...4ada2338339f16282b883dad3a463bfa7dd69c66))

### Enhancements made

- Allow skipping node setup in base-setup [#303](https://github.com/jupyterlab/maintainer-tools/pull/303) ([@Carreau](https://github.com/Carreau), [@claude](https://github.com/claude), [@jtpio](https://github.com/jtpio), [@krassowski](https://github.com/krassowski))

### Maintenance and upkeep improvements

- Bump hash pins for jupyter-releaser [#306](https://github.com/jupyterlab/maintainer-tools/pull/306) ([@krassowski](https://github.com/krassowski), [@mfisher87](https://github.com/mfisher87))
- Upgrade pnpm setup action to support modern `devEngines.packageManager` spec [#304](https://github.com/jupyterlab/maintainer-tools/pull/304) ([@mfisher87](https://github.com/mfisher87), [@krassowski](https://github.com/krassowski))
- Fix CI failures following `ghapi` 2.0 release [#302](https://github.com/jupyterlab/maintainer-tools/pull/302) ([@krassowski](https://github.com/krassowski), [@MUFFANUJ](https://github.com/MUFFANUJ))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-07-02&to=2026-07-24&type=c))

@Carreau ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ACarreau+updated%3A2026-07-02..2026-07-24&type=Issues)) | @claude ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aclaude+updated%3A2026-07-02..2026-07-24&type=Issues)) | @jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-07-02..2026-07-24&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-07-02..2026-07-24&type=Issues)) | @mfisher87 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amfisher87+updated%3A2026-07-02..2026-07-24&type=Issues)) | @MUFFANUJ ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AMUFFANUJ+updated%3A2026-07-02..2026-07-24&type=Issues))

## 0.34.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1a971f775c35294fef231cdb2a803679c28a9e70))

### Bugs fixed

- Fixup bash string envvar string interpolation [#300](https://github.com/jupyterlab/maintainer-tools/pull/300) ([@mfisher87](https://github.com/mfisher87), [@krassowski](https://github.com/krassowski))

### Maintenance and upkeep improvements

- Stop testing Python 3.9 on CI [#295](https://github.com/jupyterlab/maintainer-tools/pull/295) ([@krassowski](https://github.com/krassowski), [@Yann-P](https://github.com/Yann-P))
- Add zizmor security linter [#294](https://github.com/jupyterlab/maintainer-tools/pull/294) ([@krassowski](https://github.com/krassowski), [@Yann-P](https://github.com/Yann-P))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-05-05&to=2026-07-02&type=c))

@krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-05-05..2026-07-02&type=Issues)) | @mfisher87 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amfisher87+updated%3A2026-05-05..2026-07-02&type=Issues)) | @Yann-P ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AYann-P+updated%3A2026-05-05..2026-07-02&type=Issues))

## 0.34.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...46e31540b3719158c13dc3ebeaff993e690bdf18))

### Bugs fixed

- Restore functionality to `update-snapshots-checkout` action [#290](https://github.com/jupyterlab/maintainer-tools/pull/290) ([@mfisher87](https://github.com/mfisher87), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-04-02&to=2026-05-05&type=c))

@krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-04-02..2026-05-05&type=Issues)) | @mfisher87 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amfisher87+updated%3A2026-04-02..2026-05-05&type=Issues))

## 0.34.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...96aead14912dca7b17c7c7cde50eae49bdedd46e))

### Enhancements made

- Add `python_cache_key_suffix`, respect `depedency_type` [#287](https://github.com/jupyterlab/maintainer-tools/pull/287) ([@krassowski](https://github.com/krassowski), [@jtpio](https://github.com/jtpio))

### Bugs fixed

- Fix `base-setup` on Python 3.9 with old cache (force pin of `virtualenv` in `hatching`) [#288](https://github.com/jupyterlab/maintainer-tools/pull/288) ([@krassowski](https://github.com/krassowski), [@jtpio](https://github.com/jtpio))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-04-01&to=2026-04-02&type=c))

@jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-04-01..2026-04-02&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-04-01..2026-04-02&type=Issues))

## 0.33.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6b251fb63b982c287d2f7f7777ccd5e5d9d3bc83))

### Maintenance and upkeep improvements

- Fix inlining for latest playwright version [#285](https://github.com/jupyterlab/maintainer-tools/pull/285) ([@krassowski](https://github.com/krassowski), [@jtpio](https://github.com/jtpio))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-03-30&to=2026-04-01&type=c))

@jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-03-30..2026-04-01&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-03-30..2026-04-01&type=Issues))

## 0.33.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...ce648f318d4d164df17e8d2f1fcc7a5654cf1f73))

### Enhancements made

- Add support for `uv pip` over `pip` [#282](https://github.com/jupyterlab/maintainer-tools/pull/282) ([@krassowski](https://github.com/krassowski), [@Carreau](https://github.com/Carreau))
- Support pnpm [#273](https://github.com/jupyterlab/maintainer-tools/pull/273) ([@jtpio](https://github.com/jtpio), [@krassowski](https://github.com/krassowski))

### Maintenance and upkeep improvements

- Fix hatch install on Python 3.9 [#284](https://github.com/jupyterlab/maintainer-tools/pull/284) ([@krassowski](https://github.com/krassowski), [@jtpio](https://github.com/jtpio))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-03-12&to=2026-03-30&type=c))

@Carreau ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ACarreau+updated%3A2026-03-12..2026-03-30&type=Issues)) | @jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-03-12..2026-03-30&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-03-12..2026-03-30&type=Issues))

## 0.32.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...05a7fa473d4343f7224dbac42c34a403d2e85014))

### Bugs fixed

- Fix syntax for `pipx install` command in base setup [#280](https://github.com/jupyterlab/maintainer-tools/pull/280) ([@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-03-12&to=2026-03-12&type=c))

@krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-03-12..2026-03-12&type=Issues))

## 0.32.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1a2310027566d48d622e122d1f22a4ef2c121008))

### Enhancements made

- Add action to inline playwright reports [#279](https://github.com/jupyterlab/maintainer-tools/pull/279) ([@krassowski](https://github.com/krassowski), [@jtpio](https://github.com/jtpio))
- enforce-label: add 'dependencies' as an approved triage label [#276](https://github.com/jupyterlab/maintainer-tools/pull/276) ([@blink1073](https://github.com/blink1073), [@jasongrout](https://github.com/jasongrout), [@krassowski](https://github.com/krassowski))

### Maintenance and upkeep improvements

- Require at least version 1.16.5 for hatch [#277](https://github.com/jupyterlab/maintainer-tools/pull/277) ([@ojarjur](https://github.com/ojarjur), [@krassowski](https://github.com/krassowski))
- Bump and pin all GitHub Actions to their SHAs [#275](https://github.com/jupyterlab/maintainer-tools/pull/275) ([@agriyakhetarpal](https://github.com/agriyakhetarpal), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-02-06&to=2026-03-12&type=c))

@agriyakhetarpal ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aagriyakhetarpal+updated%3A2026-02-06..2026-03-12&type=Issues)) | @blink1073 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2026-02-06..2026-03-12&type=Issues)) | @jasongrout ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajasongrout+updated%3A2026-02-06..2026-03-12&type=Issues)) | @jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-02-06..2026-03-12&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2026-02-06..2026-03-12&type=Issues)) | @ojarjur ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aojarjur+updated%3A2026-02-06..2026-03-12&type=Issues))

## 0.31.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...37fe114b3671d848bf06702a79a10b0e6dec42ab))

### Maintenance and upkeep improvements

- Revert "base-setup: simplify caching and support pnpm" [#272](https://github.com/jupyterlab/maintainer-tools/pull/272) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2026-02-06&to=2026-02-06&type=c))

@jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2026-02-06..2026-02-06&type=Issues))

## 0.31.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...c0c2ec8952ef046d11b52b7b24d08612f3899641))

### Enhancements made

- Add composite workflow action for checking user permissions prior to updating snapshots [#268](https://github.com/jupyterlab/maintainer-tools/pull/268) ([@martinRenou](https://github.com/martinRenou), [@brichet](https://github.com/brichet), [@mfisher87](https://github.com/mfisher87))
- base-setup: simplify caching and support pnpm [#266](https://github.com/jupyterlab/maintainer-tools/pull/266) ([@jtpio](https://github.com/jtpio), [@fcollonval](https://github.com/fcollonval), [@krassowski](https://github.com/krassowski))

### Maintenance and upkeep improvements

- Fix parsing of `pushed_at` [#270](https://github.com/jupyterlab/maintainer-tools/pull/270) ([@krassowski](https://github.com/krassowski), [@martinRenou](https://github.com/martinRenou))
- Update README according to the new update-snapshots-checkout action [#269](https://github.com/jupyterlab/maintainer-tools/pull/269) ([@martinRenou](https://github.com/martinRenou), [@brichet](https://github.com/brichet), [@krassowski](https://github.com/krassowski))
- Drop Python 3.9, bump versions [#267](https://github.com/jupyterlab/maintainer-tools/pull/267) ([@jtpio](https://github.com/jtpio), [@krassowski](https://github.com/krassowski))

### Contributors to this release

The following people contributed discussions, new ideas, code and documentation contributions, and review.
See [our definition of contributors](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports).

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-12-01&to=2026-02-06&type=c))

@brichet ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Abrichet+updated%3A2025-12-01..2026-02-06&type=Issues)) | @fcollonval ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2025-12-01..2026-02-06&type=Issues)) | @jtpio ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2025-12-01..2026-02-06&type=Issues)) | @krassowski ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2025-12-01..2026-02-06&type=Issues)) | @martinRenou ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AmartinRenou+updated%3A2025-12-01..2026-02-06&type=Issues)) | @mfisher87 ([activity](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amfisher87+updated%3A2025-12-01..2026-02-06&type=Issues))

## 0.30.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...c54b87143e0d4f4a5d1b655f460bf98d88d6ce70))

### Maintenance and upkeep improvements

- Update default Node.js version to 24.x [#264](https://github.com/jupyterlab/maintainer-tools/pull/264) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-11-17&to=2025-12-01&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2025-11-17..2025-12-01&type=Issues)

## 0.29.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...38801a6dfb6ac731a8420b015251a724de749156))

### Maintenance and upkeep improvements

- ignore npmjs.com from link check [#263](https://github.com/jupyterlab/maintainer-tools/pull/263) ([@minrk](https://github.com/minrk))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-10-16&to=2025-11-17&type=c))

[@minrk](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aminrk+updated%3A2025-10-16..2025-11-17&type=Issues)

## 0.29.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f1835ba2af2da2c7e0e9c3c13861c9aa18140766))

### Maintenance and upkeep improvements

- Revert "Update default Node.js version to 24.x" [#262](https://github.com/jupyterlab/maintainer-tools/pull/262) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-10-16&to=2025-10-16&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2025-10-16..2025-10-16&type=Issues)

## 0.29.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...23ec8afcd93f969e7d6c5137a9972776d6f53ef0))

### Maintenance and upkeep improvements

- Fix `update-snapshots` tests [#261](https://github.com/jupyterlab/maintainer-tools/pull/261) ([@jtpio](https://github.com/jtpio))
- Update default Node.js version to 24.x [#259](https://github.com/jupyterlab/maintainer-tools/pull/259) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-06-25&to=2025-10-16&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2025-06-25..2025-10-16&type=Issues)

## 0.28.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...9f67d26b24df41f6a04b778bd2e09ce17b481e2b))

### Bugs fixed

- Handle the case when the Playwright config defines projects [#256](https://github.com/jupyterlab/maintainer-tools/pull/256) ([@jtpio](https://github.com/jtpio))
- make sure pipx is installed, up-to-date [#255](https://github.com/jupyterlab/maintainer-tools/pull/255) ([@minrk](https://github.com/minrk))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2025-03-04&to=2025-06-25&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2025-03-04..2025-06-25&type=Issues) | [@minrk](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aminrk+updated%3A2025-03-04..2025-06-25&type=Issues)

## 0.28.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6eea29856108263b3eb948ed3d1e4d9476667233))

### Enhancements made

- Support extracting minimum constraints for monorepo [#250](https://github.com/jupyterlab/maintainer-tools/pull/250) ([@krassowski](https://github.com/krassowski))

### Bugs fixed

- Encode branch name [#254](https://github.com/jupyterlab/maintainer-tools/pull/254) ([@fcollonval](https://github.com/fcollonval))

### Maintenance and upkeep improvements

- Update Snapshot Action: fix handling of the `browser` option [#183](https://github.com/jupyterlab/maintainer-tools/pull/183) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-12-17&to=2025-03-04&type=c))

[@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2024-12-17..2025-03-04&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2024-12-17..2025-03-04&type=Issues) | [@krassowski](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2024-12-17..2025-03-04&type=Issues)

## 0.27.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...7b3ab8eea942a1b297ba40bc1d0bc659a54fb81c))

### Maintenance and upkeep improvements

- Bump min Python to 3.9 [#253](https://github.com/jupyterlab/maintainer-tools/pull/253) ([@Carreau](https://github.com/Carreau))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-11-20&to=2024-12-17&type=c))

[@Carreau](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ACarreau+updated%3A2024-11-20..2024-12-17&type=Issues)

## 0.26.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...8caed5bdf3df5993f9bea9a078ae001ddb7600b1))

### Maintenance and upkeep improvements

- Bump to `actions/github-script@v7` [#252](https://github.com/jupyterlab/maintainer-tools/pull/252) ([@jtpio](https://github.com/jtpio))
- CI: Bump pre to Python 3.13, standard to 3.12 [#248](https://github.com/jupyterlab/maintainer-tools/pull/248) ([@EwoutH](https://github.com/EwoutH))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-09-10&to=2024-11-20&type=c))

[@EwoutH](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AEwoutH+updated%3A2024-09-10..2024-11-20&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2024-09-10..2024-11-20&type=Issues)

## 0.25.11

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...d14b6d20a2941b51e65eab627946816117f6760b))

### Bugs fixed

- Add `include-hidden-files: true` to `report-coverage` action [#246](https://github.com/jupyterlab/maintainer-tools/pull/246) ([@jtpio](https://github.com/jtpio))
- Enable `include-hidden-files` for `actions/upload-artifact@v4` [#245](https://github.com/jupyterlab/maintainer-tools/pull/245) ([@jtpio](https://github.com/jtpio))
- Include (potentially nested) `pyproject.toml` files in the pip hash key [#244](https://github.com/jupyterlab/maintainer-tools/pull/244) ([@krassowski](https://github.com/krassowski))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-06-18&to=2024-09-10&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2024-06-18..2024-09-10&type=Issues) | [@krassowski](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2024-06-18..2024-09-10&type=Issues)

## 0.25.10

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e255a87c7a0f12f975ff4ca546ab063960dce9bb))

### Bugs fixed

- Enable corepack if `packageManager` is defined [#241](https://github.com/jupyterlab/maintainer-tools/pull/241) ([@fcollonval](https://github.com/fcollonval))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-06-04&to=2024-06-18&type=c))

[@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2024-06-04..2024-06-18&type=Issues)

## 0.25.9

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...9b3f54587c1aeeb20e3fb5806dd1472317c9828f))

### Bugs fixed

- Revert "Use hatch install action" [#239](https://github.com/jupyterlab/maintainer-tools/pull/239) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-05-30&to=2024-06-04&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-05-30..2024-06-04&type=Issues)

## 0.25.8

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...a5a04cdd16f19c4f3c86e299b188293e7923a2b4))

### Bugs fixed

- Fix coverage report handling [#238](https://github.com/jupyterlab/maintainer-tools/pull/238) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-05-29&to=2024-05-30&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-05-29..2024-05-30&type=Issues)

## 0.25.7

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...7c6c120d97b33da4bb29b605a37720055821244e))

### Bugs fixed

- Use a random coverage artifact name if none is given [#237](https://github.com/jupyterlab/maintainer-tools/pull/237) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-05-27&to=2024-05-29&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-05-27..2024-05-29&type=Issues)

## 0.25.6

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...4c96ea39533bc6610e314fb90479dece766a9139))

### Maintenance and upkeep improvements

- Use hatch install action [#236](https://github.com/jupyterlab/maintainer-tools/pull/236) ([@blink1073](https://github.com/blink1073))
- Upgrade actions [#235](https://github.com/jupyterlab/maintainer-tools/pull/235) ([@fcollonval](https://github.com/fcollonval))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-04-04&to=2024-05-27&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-04-04..2024-05-27&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2024-04-04..2024-05-27&type=Issues)

## 0.25.5

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1b81acbb9ee60e99df37262f6f893ae3a81e21fe))

### Bugs fixed

- Fix preinstall check [#234](https://github.com/jupyterlab/maintainer-tools/pull/234) ([@blink1073](https://github.com/blink1073))
- Do not use constraints file for downstream test [#233](https://github.com/jupyterlab/maintainer-tools/pull/233) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-04-04&to=2024-04-04&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-04-04..2024-04-04&type=Issues)

## 0.25.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1da9e608cc0895c22d36dbc059f8936d5aad9c03))

### Bugs fixed

- Do not use constraints file for downstream test [#232](https://github.com/jupyterlab/maintainer-tools/pull/232) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Use test extra in resolution [#231](https://github.com/jupyterlab/maintainer-tools/pull/231) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-04-03&to=2024-04-04&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-04-03..2024-04-04&type=Issues)

## 0.25.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1a96514539154d427119253baa7d544ab8ca159b))

### Bugs fixed

- Do not try and handle deps on Windows [#229](https://github.com/jupyterlab/maintainer-tools/pull/229) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-04-03&to=2024-04-03&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-04-03..2024-04-03&type=Issues)

## 0.25.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e3d421997a2f6526351a0f889b05f185781575b9))

### Enhancements made

- Use uv for Package Constraints [#225](https://github.com/jupyterlab/maintainer-tools/pull/225) ([@blink1073](https://github.com/blink1073))

### Bugs fixed

- Skip github usernames in link check [#226](https://github.com/jupyterlab/maintainer-tools/pull/226) ([@blink1073](https://github.com/blink1073))

### Documentation improvements

- Fix `0.25.0` changelog [#224](https://github.com/jupyterlab/maintainer-tools/pull/224) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-03-19&to=2024-04-03&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2024-03-19..2024-04-03&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2024-03-19..2024-04-03&type=Issues)

## 0.25.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v0.24.5...65217969bdcabf66d2387b4c65d78edaddb8a05c))

### Maintenance and upkeep improvements

- Bump to Node.js 20 by default [#222](https://github.com/jupyterlab/maintainer-tools/pull/222) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2024-03-12&to=2024-03-19&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2024-03-12..2024-03-19&type=Issues)

## 0.24.5

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...d7bf1c9178bc23b305b72ae08d596fd2d6fee37a))

### Maintenance and upkeep improvements

- Update Release Scripts [#223](https://github.com/jupyterlab/maintainer-tools/pull/223) ([@blink1073](https://github.com/blink1073))
- chore: update pre-commit hooks [#220](https://github.com/jupyterlab/maintainer-tools/pull/220) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- chore: update pre-commit hooks [#219](https://github.com/jupyterlab/maintainer-tools/pull/219) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-12-21&to=2024-03-12&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-12-21..2024-03-12&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-12-21..2024-03-12&type=Issues)

## 0.24.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...ccd05630afa18952c92dd71d54bd2fc127376d95))

### Bugs fixed

- Fix base-setup bash syntax [#218](https://github.com/jupyterlab/maintainer-tools/pull/218) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-12-18&to=2023-12-21&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-12-18..2023-12-21&type=Issues)

## 0.24.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...512a51d1c9843762a0100ed9d7bb9ada14374ff0))

### Bugs fixed

- Install hatch with global python [#217](https://github.com/jupyterlab/maintainer-tools/pull/217) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Update ruff and typing [#213](https://github.com/jupyterlab/maintainer-tools/pull/213) ([@blink1073](https://github.com/blink1073))
- chore: update pre-commit hooks [#212](https://github.com/jupyterlab/maintainer-tools/pull/212) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-10-16&to=2023-12-18&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-10-16..2023-12-18&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-10-16..2023-12-18&type=Issues)

## 0.24.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...c454f13fc7a7746ccfc844b06f81856ead87b105))

### Bugs fixed

- Handle more coverage errors [#211](https://github.com/jupyterlab/maintainer-tools/pull/211) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-10-16&to=2023-10-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-10-16..2023-10-16&type=Issues)

## 0.24.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...afb8d5118eb0d8d81d4df718129c1a7311179cd1))

### Bugs fixed

- Ignore coverage combine errors [#210](https://github.com/jupyterlab/maintainer-tools/pull/210) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- chore: update pre-commit hooks [#209](https://github.com/jupyterlab/maintainer-tools/pull/209) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- Bump actions/checkout from 3 to 4 [#207](https://github.com/jupyterlab/maintainer-tools/pull/207) ([@dependabot](https://github.com/dependabot))
- Adopt sp-repo-review [#206](https://github.com/jupyterlab/maintainer-tools/pull/206) ([@blink1073](https://github.com/blink1073))

### Documentation improvements

- Update example workflow to include comment reaction (:+1:) [#208](https://github.com/jupyterlab/maintainer-tools/pull/208) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-05-31&to=2023-10-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-05-31..2023-10-16&type=Issues) | [@dependabot](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Adependabot+updated%3A2023-05-31..2023-10-16&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2023-05-31..2023-10-16&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-05-31..2023-10-16&type=Issues)

## 0.24.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...22867a7f8cc22ed01c29e764274af9dfce3482ac))

### Maintenance and upkeep improvements

- Support python 3.12 [#199](https://github.com/jupyterlab/maintainer-tools/pull/199) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-05-25&to=2023-05-31&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-05-25..2023-05-31&type=Issues)

## 0.23.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...5f178d665e0fe95de22c217356859f8e0323f024))

### Maintenance and upkeep improvements

- Allow pip debug to fail [#198](https://github.com/jupyterlab/maintainer-tools/pull/198) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-05-25&to=2023-05-25&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-05-25..2023-05-25&type=Issues)

## 0.23.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...b780ea92159db44b7393497c8994362fe36c17c5))

### Maintenance and upkeep improvements

- Allow pip list to fail [#197](https://github.com/jupyterlab/maintainer-tools/pull/197) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-05-25&to=2023-05-25&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-05-25..2023-05-25&type=Issues)

## 0.23.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...043b8763749e2b8111598361771a9223a9ae5724))

### Enhancements made

- Add input to configure the yarn command via `npm_client` [#196](https://github.com/jupyterlab/maintainer-tools/pull/196) ([@jtpio](https://github.com/jtpio))

### Maintenance and upkeep improvements

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-04-17&to=2023-05-25&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2023-04-17..2023-05-25&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-04-17..2023-05-25&type=Issues)

## 0.23.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...91d1deb06f85c09906f44ddcfa60ce660a929569))

### Enhancements made

- Add report upload [#193](https://github.com/jupyterlab/maintainer-tools/pull/193) ([@krassowski](https://github.com/krassowski))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-04-13&to=2023-04-17&type=c))

[@krassowski](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Akrassowski+updated%3A2023-04-13..2023-04-17&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2023-04-13..2023-04-17&type=Issues)

## 0.22.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...88d35b89a69f72832e3e1748bc926419b30bd86c))

### Bugs fixed

- Fix handling of cov files [#190](https://github.com/jupyterlab/maintainer-tools/pull/190) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-04-13&to=2023-04-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-04-13..2023-04-13&type=Issues)

## 0.22.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...11576ce36df374e9002ca86e528ac2b440053240))

### Enhancements made

- Add coverage report handling [#189](https://github.com/jupyterlab/maintainer-tools/pull/189) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-03-13&to=2023-04-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-03-13..2023-04-13&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-03-13..2023-04-13&type=Issues)

## 0.21.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...c47eba1d99983d24b2ebb7a4ffc9679d558b0dc4))

### Maintenance and upkeep improvements

- Print the constraints file to terminal [#187](https://github.com/jupyterlab/maintainer-tools/pull/187) ([@blink1073](https://github.com/blink1073))
- Print the pip list in base setup [#186](https://github.com/jupyterlab/maintainer-tools/pull/186) ([@blink1073](https://github.com/blink1073))
- Bump actions/checkout from 2 to 3 [#184](https://github.com/jupyterlab/maintainer-tools/pull/184) ([@dependabot](https://github.com/dependabot))
- Add more linting [#181](https://github.com/jupyterlab/maintainer-tools/pull/181) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-01-27&to=2023-03-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-01-27..2023-03-13&type=Issues) | [@dependabot](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Adependabot+updated%3A2023-01-27..2023-03-13&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2023-01-27..2023-03-13&type=Issues)

## 0.21.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...765cf7655a254572c56634c428e57df3810ed825))

### Bugs fixed

- Yarn cache dir action working for every version of yarn [#180](https://github.com/jupyterlab/maintainer-tools/pull/180) ([@brichet](https://github.com/brichet))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-01-26&to=2023-01-27&type=c))

[@brichet](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Abrichet+updated%3A2023-01-26..2023-01-27&type=Issues)

## 0.20.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f5bc554192d0d5bc19ba05e65d03f0ad03072edf))

### Enhancements made

- Update command to get cache directory with yarn3 [#179](https://github.com/jupyterlab/maintainer-tools/pull/179) ([@brichet](https://github.com/brichet))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-01-18&to=2023-01-26&type=c))

[@brichet](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Abrichet+updated%3A2023-01-18..2023-01-26&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2023-01-18..2023-01-26&type=Issues)

## 0.19.10

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...ca49609edf159317162bd6ef63e208b650cf16d4))

### Bugs fixed

- Fix `continue-on-error` configuration [#178](https://github.com/jupyterlab/maintainer-tools/pull/178) ([@fcollonval](https://github.com/fcollonval))

### Maintenance and upkeep improvements

- Add releaser workflows [#177](https://github.com/jupyterlab/maintainer-tools/pull/177) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-01-16&to=2023-01-18&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-01-16..2023-01-18&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2023-01-16..2023-01-18&type=Issues)

## 0.19.9

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...8478a3ae23f989e25e3332461fa4f09c254a5a81))

### Maintenance and upkeep improvements

- Updates default minimum node version from 16 to 18 [#174](https://github.com/jupyterlab/maintainer-tools/pull/174) ([@JasonWeill](https://github.com/JasonWeill))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2023-01-10&to=2023-01-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2023-01-10..2023-01-16&type=Issues) | [@JasonWeill](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AJasonWeill+updated%3A2023-01-10..2023-01-16&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2023-01-10..2023-01-16&type=Issues)

## 0.19.8

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6a7248ac96dab9da508e3bba6e458d2f3d07f0b7))

### Enhancements made

- Don't fail if errors occurred when updating snapshots [#175](https://github.com/jupyterlab/maintainer-tools/pull/175) ([@fcollonval](https://github.com/fcollonval))

### Maintenance and upkeep improvements

- Sync lint deps [#173](https://github.com/jupyterlab/maintainer-tools/pull/173) ([@blink1073](https://github.com/blink1073))
- Clean up lint [#171](https://github.com/jupyterlab/maintainer-tools/pull/171) ([@blink1073](https://github.com/blink1073))
- Bump ruff from 0.0.189 to 0.0.194 [#169](https://github.com/jupyterlab/maintainer-tools/pull/169) ([@dependabot](https://github.com/dependabot))
- Update linters [#168](https://github.com/jupyterlab/maintainer-tools/pull/168) ([@blink1073](https://github.com/blink1073))
- Allow releasing from repo [#167](https://github.com/jupyterlab/maintainer-tools/pull/167) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-12-07&to=2023-01-10&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-12-07..2023-01-10&type=Issues) | [@dependabot](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Adependabot+updated%3A2022-12-07..2023-01-10&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-12-07..2023-01-10&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-12-07..2023-01-10&type=Issues)

## 0.19.7

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...052401dcb6419739093b27aa61ac58f98abbaa5c))

### Bugs fixed

- Fix specifier handling for constraints file [#166](https://github.com/jupyterlab/maintainer-tools/pull/166) ([@blink1073](https://github.com/blink1073))
- Fix jupyter_core pinning [#164](https://github.com/jupyterlab/maintainer-tools/pull/164) ([@ophie200](https://github.com/ophie200))

### Maintenance and upkeep improvements

- Adopt ruff and address lint [#165](https://github.com/jupyterlab/maintainer-tools/pull/165) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-29&to=2022-12-07&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-29..2022-12-07&type=Issues) | [@ophie200](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Aophie200+updated%3A2022-11-29..2022-12-07&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-11-29..2022-12-07&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-11-29..2022-12-07&type=Issues)

## 0.19.6

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f40a788172974100cf9f6e9dbad00ff2876a0650))

### Bugs fixed

- Decode check links output on failure [#162](https://github.com/jupyterlab/maintainer-tools/pull/162) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-29&to=2022-11-29&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2022-11-29..2022-11-29&type=Issues)

## 0.19.5

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...a3658c36c926a0184d143a372ba0540cd488d8b6))

### Bugs fixed

- Log the output when a link check fails [#161](https://github.com/jupyterlab/maintainer-tools/pull/161) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-29&to=2022-11-29&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-29..2022-11-29&type=Issues)

## 0.19.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...3fb4e48adfbf795e2d25730346cfb5a292a005aa))

### Bugs fixed

- Clean up create constraints [#159](https://github.com/jupyterlab/maintainer-tools/pull/159) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-28&to=2022-11-29&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-28..2022-11-29&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-11-28..2022-11-29&type=Issues)

## 0.19.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6353c4434f3720da3fe8d348fb43a43520129e1b))

### Bugs fixed

- Disable warnings by default when running downstream tests [#157](https://github.com/jupyterlab/maintainer-tools/pull/157) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-25&to=2022-11-28&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-25..2022-11-28&type=Issues)

## 0.19.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e1ee2f7ef2eed31ae47496b97be7183339c0b5d5))

### Bugs fixed

- Log link exceptions [#156](https://github.com/jupyterlab/maintainer-tools/pull/156) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-22&to=2022-11-25&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-22..2022-11-25&type=Issues)

## 0.19.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f737832fcbc079ede30703bfdf161794a5a0abc0))

### Bugs fixed

- Add misspell guard and fix pip cache [#155](https://github.com/jupyterlab/maintainer-tools/pull/155) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-22&to=2022-11-22&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-22..2022-11-22&type=Issues)

## 0.19.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f9140915d6b1d6d1a52191fe6c556ae7d1ab1299))

### Enhancements made

- Clean up handling of minimum and prerelease versions [#153](https://github.com/jupyterlab/maintainer-tools/pull/153) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Add more dependency verification [#154](https://github.com/jupyterlab/maintainer-tools/pull/154) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-20&to=2022-11-22&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-20..2022-11-22&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-11-20..2022-11-22&type=Issues)

## 0.18.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...0875056b07b486f596063ef5f2753569c9626982))

### Maintenance and upkeep improvements

- Write env variable for min version [#151](https://github.com/jupyterlab/maintainer-tools/pull/151) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-16&to=2022-11-20&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-16..2022-11-20&type=Issues)

## 0.18.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...75e5e571c10155efc824beb4f21e5c467e7b42b7))

### Enhancements made

- Add ability to only create constraints file [#150](https://github.com/jupyterlab/maintainer-tools/pull/150) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-14&to=2022-11-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-14..2022-11-16&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-11-14..2022-11-16&type=Issues)

## 0.17.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...9176bbe7008b92108160c33b9909766ed354082a))

### Maintenance and upkeep improvements

- Update upstream actions [#148](https://github.com/jupyterlab/maintainer-tools/pull/148) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-11&to=2022-11-14&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-11..2022-11-14&type=Issues)

## 0.17.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...132a78086a42270fde2aba891e56a5cefacc3a02))

### Bugs fixed

- Fix package_download_extra_args [#147](https://github.com/jupyterlab/maintainer-tools/pull/147) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-11-11&to=2022-11-11&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-11-11..2022-11-11&type=Issues)

## 0.17.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...b0f93e83d64cea38f3d14ab3015e022e2e176dc3))

### Enhancements made

- Add package download args option for downstream action [#146](https://github.com/jupyterlab/maintainer-tools/pull/146) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Bump jupyter-server/jupyter_releaser from 1 to 2 [#145](https://github.com/jupyterlab/maintainer-tools/pull/145) ([@dependabot](https://github.com/dependabot))
- Bump actions/checkout from 2 to 3 [#144](https://github.com/jupyterlab/maintainer-tools/pull/144) ([@dependabot](https://github.com/dependabot))
- Add dependabot [#143](https://github.com/jupyterlab/maintainer-tools/pull/143) ([@blink1073](https://github.com/blink1073))
- Remove flake8 file [#140](https://github.com/jupyterlab/maintainer-tools/pull/140) ([@blink1073](https://github.com/blink1073))
- Speed up ci and add branch protection [#139](https://github.com/jupyterlab/maintainer-tools/pull/139) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-16&to=2022-11-11&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-16..2022-11-11&type=Issues) | [@dependabot](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Adependabot+updated%3A2022-10-16..2022-11-11&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-10-16..2022-11-11&type=Issues)

## 0.16.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...8cdd6f2d6a03806393c076b78adbec3b2b32294e))

### Bugs fixed

- Fix handling of base setup [#138](https://github.com/jupyterlab/maintainer-tools/pull/138) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Update action.yml [#137](https://github.com/jupyterlab/maintainer-tools/pull/137) ([@gabalafou](https://github.com/gabalafou))
- Fix package.json formatting [#136](https://github.com/jupyterlab/maintainer-tools/pull/136) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-11&to=2022-10-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-11..2022-10-16&type=Issues) | [@gabalafou](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Agabalafou+updated%3A2022-10-11..2022-10-16&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-10-11..2022-10-16&type=Issues)

## 0.16.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...5078813e8b20cdd7836964dd096cb213e9c47cc7))

### Bugs fixed

- Install hatch with pipx [#135](https://github.com/jupyterlab/maintainer-tools/pull/135) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-11&to=2022-10-11&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-11..2022-10-11&type=Issues)

## 0.16.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...1ea8dc1c429c0068975fd7aa6ac0a1f4d9b117da))

### Enhancements made

- Add pre-commit check [#134](https://github.com/jupyterlab/maintainer-tools/pull/134) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-10&to=2022-10-11&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-10..2022-10-11&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-10-10..2022-10-11&type=Issues)

## 0.15.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...eb2b74c56e92a369df05ca77448414dd009335cb))

### Bugs fixed

- Fix ignore links syntax [#132](https://github.com/jupyterlab/maintainer-tools/pull/132) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-10&to=2022-10-10&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-10..2022-10-10&type=Issues)

## 0.15.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...aabbd216cc7d64608510a5d3eb8e77a9f45a6351))

### Documentation improvements

- Fix typo [#131](https://github.com/jupyterlab/maintainer-tools/pull/131) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-10&to=2022-10-10&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2022-10-10..2022-10-10&type=Issues)

## 0.15.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v0.15.0...2aeae2bb9f7ba78e8c197b355d1b636279398c7b))

### Bugs fixed

- Fix hook name [#130](https://github.com/jupyterlab/maintainer-tools/pull/130) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-10&to=2022-10-10&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-10..2022-10-10&type=Issues)

## 0.15.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e72e28cc825a58a7832604bbd0c32f7806643158))

### Bugs fixed

- Clean up packaging dependency update [#128](https://github.com/jupyterlab/maintainer-tools/pull/128) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Install hatch with pip [#129](https://github.com/jupyterlab/maintainer-tools/pull/129) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-10-03&to=2022-10-10&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-10-03..2022-10-10&type=Issues)

## 0.14.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...9254094e4b91621bece06497f83a912a546440bd))

### Enhancements made

- Install hatch globally [#126](https://github.com/jupyterlab/maintainer-tools/pull/126) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-09-22&to=2022-10-03&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-09-22..2022-10-03&type=Issues)

## 0.13.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f3bacd76bd644df56e8503f991fdc43b315fa77d))

### Enhancements made

- Add check links action [#124](https://github.com/jupyterlab/maintainer-tools/pull/124) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Switch to using hatch version [#123](https://github.com/jupyterlab/maintainer-tools/pull/123) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-09-21&to=2022-09-22&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-09-21..2022-09-22&type=Issues)

## 0.12.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...621c3a1bd5c1a3e0706011a24a40dc33417472e5))

### Maintenance and upkeep improvements

- Upgraded python and node versions [#121](https://github.com/jupyterlab/maintainer-tools/pull/121) ([@3coins](https://github.com/3coins))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-08-15&to=2022-09-21&type=c))

[@3coins](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3A3coins+updated%3A2022-08-15..2022-09-21&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-08-15..2022-09-21&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-08-15..2022-09-21&type=Issues)

## 0.11.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...5a9b3a2875903aa78794e2dd24ac81548d7ef3be))

### Bugs fixed

- Ensure package is installed with test files in test-sdist [#114](https://github.com/jupyterlab/maintainer-tools/pull/114) ([@TiagodePAlves](https://github.com/TiagodePAlves))

### Maintenance and upkeep improvements

- [pre-commit.ci] pre-commit autoupdate [#112](https://github.com/jupyterlab/maintainer-tools/pull/112) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- Fix update snapshots tests [#111](https://github.com/jupyterlab/maintainer-tools/pull/111) ([@fcollonval](https://github.com/fcollonval))
- Fix flake8 v5 compat [#110](https://github.com/jupyterlab/maintainer-tools/pull/110) ([@blink1073](https://github.com/blink1073))
- [pre-commit.ci] pre-commit autoupdate [#109](https://github.com/jupyterlab/maintainer-tools/pull/109) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#108](https://github.com/jupyterlab/maintainer-tools/pull/108) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#107](https://github.com/jupyterlab/maintainer-tools/pull/107) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#106](https://github.com/jupyterlab/maintainer-tools/pull/106) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#105](https://github.com/jupyterlab/maintainer-tools/pull/105) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#104](https://github.com/jupyterlab/maintainer-tools/pull/104) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#103](https://github.com/jupyterlab/maintainer-tools/pull/103) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- [pre-commit.ci] pre-commit autoupdate [#102](https://github.com/jupyterlab/maintainer-tools/pull/102) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-05-22&to=2022-08-15&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-05-22..2022-08-15&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-05-22..2022-08-15&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-05-22..2022-08-15&type=Issues) | [@TiagodePAlves](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3ATiagodePAlves+updated%3A2022-05-22..2022-08-15&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-05-22..2022-08-15&type=Issues)

## 0.11.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e0e5f7eebf8b162fa114b03ad1877b59b7ffe84b))

### Bugs fixed

- Update workflows and base setup [#100](https://github.com/jupyterlab/maintainer-tools/pull/100) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Switch to hatch backend [#99](https://github.com/jupyterlab/maintainer-tools/pull/99) ([@blink1073](https://github.com/blink1073))
- Allow bot PRs to be automatically labeled [#98](https://github.com/jupyterlab/maintainer-tools/pull/98) ([@blink1073](https://github.com/blink1073))
- [pre-commit.ci] pre-commit autoupdate [#97](https://github.com/jupyterlab/maintainer-tools/pull/97) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-04-18&to=2022-05-22&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-04-18..2022-05-22&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-04-18..2022-05-22&type=Issues)

## 0.11.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...fbf18e3eeaa6726ce62fa5c328a864436584a475))

### Bugs fixed

- Fix auto maintenance label for bots [#95](https://github.com/jupyterlab/maintainer-tools/pull/95) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- [pre-commit.ci] pre-commit autoupdate [#94](https://github.com/jupyterlab/maintainer-tools/pull/94) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-04-12&to=2022-04-18&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-04-12..2022-04-18&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-04-12..2022-04-18&type=Issues)

## 0.11.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...5fc4d20bec639b5e432c0f13268f448313afddf6))

### Bugs fixed

- Fix bot user names [#92](https://github.com/jupyterlab/maintainer-tools/pull/92) ([@blink1073](https://github.com/blink1073))
- Fix default test command in test-sdist [#90](https://github.com/jupyterlab/maintainer-tools/pull/90) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- [pre-commit.ci] pre-commit autoupdate [#91](https://github.com/jupyterlab/maintainer-tools/pull/91) ([@pre-commit-ci](https://github.com/pre-commit-ci))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-04-06&to=2022-04-12&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-04-06..2022-04-12&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-04-06..2022-04-12&type=Issues)

## 0.11.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6e9e7f0029f85a2da0a3782eeebe18ce935cef00))

### Enhancements made

- Upload snapshots as artifact [#86](https://github.com/jupyterlab/maintainer-tools/pull/86) ([@fcollonval](https://github.com/fcollonval))

### Bugs fixed

- Fix typo [#88](https://github.com/jupyterlab/maintainer-tools/pull/88) ([@max-schaefer](https://github.com/max-schaefer))

### Maintenance and upkeep improvements

- Clean up log output and use boolean input value in pr_script workflow [#87](https://github.com/jupyterlab/maintainer-tools/pull/87) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-04-05&to=2022-04-06&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-04-05..2022-04-06&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-04-05..2022-04-06&type=Issues) | [@max-schaefer](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Amax-schaefer+updated%3A2022-04-05..2022-04-06&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-04-05..2022-04-06&type=Issues)

## 0.10.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...ac366b99dc48d9f353ec93363fbfea2d17b36ab9))

### Enhancements made

- Automatically add maintenance label for known bots [#83](https://github.com/jupyterlab/maintainer-tools/pull/83) ([@blink1073](https://github.com/blink1073))

### Bugs fixed

- Fix push error [#84](https://github.com/jupyterlab/maintainer-tools/pull/84) ([@fcollonval](https://github.com/fcollonval))

### Maintenance and upkeep improvements

- [pre-commit.ci] pre-commit autoupdate [#82](https://github.com/jupyterlab/maintainer-tools/pull/82) ([@pre-commit-ci](https://github.com/pre-commit-ci))
- Update docs on test-sdist [#80](https://github.com/jupyterlab/maintainer-tools/pull/80) ([@blink1073](https://github.com/blink1073))

### Documentation improvements

- Add note about default warnings in minimum version test [#81](https://github.com/jupyterlab/maintainer-tools/pull/81) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-31&to=2022-04-05&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-31..2022-04-05&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-03-31..2022-04-05&type=Issues) | [@pre-commit-ci](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Apre-commit-ci+updated%3A2022-03-31..2022-04-05&type=Issues)

## 0.9.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...e6eae0613f9df3f9fca24b3d2deb1fa62b5b817d))

### Enhancements made

- Add test sdist actions [#77](https://github.com/jupyterlab/maintainer-tools/pull/77) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Add pre-commit file and run auto-format [#78](https://github.com/jupyterlab/maintainer-tools/pull/78) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-30&to=2022-03-31&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-30..2022-03-31&type=Issues)

## 0.8.6

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...73ee4b640285eca88d22b36ac065434ffb311f0f))

### Bugs fixed

- Use a different directory for downstream tests [#75](https://github.com/jupyterlab/maintainer-tools/pull/75) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-22&to=2022-03-30&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-22..2022-03-30&type=Issues)

## 0.8.5

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...ea22b7d32f9a4929fd0744fd4e38dc576afe5cdc))

### Bugs fixed

- Compress only new and modified versioned files [#69](https://github.com/jupyterlab/maintainer-tools/pull/69) ([@fcollonval](https://github.com/fcollonval))

### Maintenance and upkeep improvements

- Clean up default downstream test defaults [#72](https://github.com/jupyterlab/maintainer-tools/pull/72) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-16&to=2022-03-22&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-16..2022-03-22&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-03-16..2022-03-22&type=Issues)

## 0.8.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...aebcbd13dae485ed9480c43298595bc4c759fd8c))

### Bugs fixed

- Do not install editable by default and dedupe constraints files [#70](https://github.com/jupyterlab/maintainer-tools/pull/70) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-13&to=2022-03-16&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-13..2022-03-16&type=Issues)

## 0.8.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...acbff090729a4d7d3ce17462bb2d0d4283b2cb9d))

### Bugs fixed

- Include wheel and setuptools in downstream test [#66](https://github.com/jupyterlab/maintainer-tools/pull/66) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-13&to=2022-03-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-13..2022-03-13&type=Issues)

## 0.8.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...86413a27fe2a9a6cb12509cd8c39fdbbb91695b4))

### Bugs fixed

- Fix cleanup of downstream test venv [#64](https://github.com/jupyterlab/maintainer-tools/pull/64) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-13&to=2022-03-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-13..2022-03-13&type=Issues)

## 0.8.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...6b1c50db7f604984ef21b7e86531a684271fd447))

### Bugs fixed

- Clean up handling of downstream tests [#62](https://github.com/jupyterlab/maintainer-tools/pull/62) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-02&to=2022-03-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-02..2022-03-13&type=Issues)

## 0.8.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...973111fe55aae47252c1f87b800a9e364bb1b19a))

### Enhancements made

- Use custom script for enforce label [#58](https://github.com/jupyterlab/maintainer-tools/pull/58) ([@blink1073](https://github.com/blink1073))
- Add version inputs to base setup action [#57](https://github.com/jupyterlab/maintainer-tools/pull/57) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-03-01&to=2022-03-02&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-03-01..2022-03-02&type=Issues)

## 0.7.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...b405f7fcaa7099aee6d240903f64950bf0d9fb14))

### Enhancements made

- Add minimum version handler [#51](https://github.com/jupyterlab/maintainer-tools/pull/51) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-02-28&to=2022-03-01&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-02-28..2022-03-01&type=Issues)

## 0.6.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v0.6.2...2362eb6cd68175de1baea4c28d96b6a65784eb3b))

### Enhancements made

- Support starting server from Playwright config [#50](https://github.com/jupyterlab/maintainer-tools/pull/50) ([@fcollonval](https://github.com/fcollonval))

### Bugs fixed

- Support git repository not in workflow root [#52](https://github.com/jupyterlab/maintainer-tools/pull/52) ([@fcollonval](https://github.com/fcollonval))
- Fix handling of github token in action workflow [#49](https://github.com/jupyterlab/maintainer-tools/pull/49) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-02-14&to=2022-02-28&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-02-14..2022-02-28&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-02-14..2022-02-28&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2022-02-14..2022-02-28&type=Issues)

## 0.6.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...bdbc35d3dba30e0daeffaea42a4f82334514e583))

### Enhancements made

- Add action to build and commit playwright snapshots [#41](https://github.com/jupyterlab/maintainer-tools/pull/41) ([@fcollonval](https://github.com/fcollonval))

### Bugs fixed

- Fix server log redirection [#45](https://github.com/jupyterlab/maintainer-tools/pull/45) ([@fcollonval](https://github.com/fcollonval))
- Clean up usage docs for PR Script [#44](https://github.com/jupyterlab/maintainer-tools/pull/44) ([@blink1073](https://github.com/blink1073))

### Documentation improvements

- Clean up usage docs for PR Script [#44](https://github.com/jupyterlab/maintainer-tools/pull/44) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-02-02&to=2022-02-14&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-02-02..2022-02-14&type=Issues) | [@fcollonval](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Afcollonval+updated%3A2022-02-02..2022-02-14&type=Issues) | [@martinRenou](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AmartinRenou+updated%3A2022-02-02..2022-02-14&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2022-02-02..2022-02-14&type=Issues)

## 0.6.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...f90e28f139909d23b525b770eb6157392c2d96f4))

### Bugs fixed

- Fix manual PR script running [#42](https://github.com/jupyterlab/maintainer-tools/pull/42) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-01-31&to=2022-02-02&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-01-31..2022-02-02&type=Issues) | [@martinRenou](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3AmartinRenou+updated%3A2022-01-31..2022-02-02&type=Issues)

## 0.6.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...eac0daff95d787b34887a6d8dc41fed5ef9ddf19))

### Enhancements made

- Clean up PR script workflow [#39](https://github.com/jupyterlab/maintainer-tools/pull/39) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2022-01-10&to=2022-01-31&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2022-01-10..2022-01-31&type=Issues)

## 0.5.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...24671dbf073945f988963ad4eb992dc8b8a9d207))

### Enhancements made

- Add PR script action [#37](https://github.com/jupyterlab/maintainer-tools/pull/37) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-12-13&to=2022-01-10&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-12-13..2022-01-10&type=Issues)

## 0.4.4

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...2e9d034f7915a1d9704528c5dd4396d61443410b))

### Bugs fixed

- Fix use of `CONTENT` in `binder-link` action [#32](https://github.com/jupyterlab/maintainer-tools/pull/32) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-12-13&to=2021-12-13&type=c))

[@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2021-12-13..2021-12-13&type=Issues)

## 0.4.3

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...0723cf06139a6339880ef48b70642e6ac76da507))

### Enhancements made

- Add binder link generator [#28](https://github.com/jupyterlab/maintainer-tools/pull/28) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Add some testing of actions [#30](https://github.com/jupyterlab/maintainer-tools/pull/30) ([@blink1073](https://github.com/blink1073))
- Update body text for the Binder link comment [#29](https://github.com/jupyterlab/maintainer-tools/pull/29) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-12-06&to=2021-12-13&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-12-06..2021-12-13&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2021-12-06..2021-12-13&type=Issues)

## 0.4.2

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...8a09c172a011ffbdaea95f8d5592de1cf18d8b0f))

### Maintenance and upkeep improvements

- Cache conda and improve cache prefix [#26](https://github.com/jupyterlab/maintainer-tools/pull/26) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-12-05&to=2021-12-06&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-12-05..2021-12-06&type=Issues)

## 0.4.1

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...589b8846d3f8917652d387b8a3d9ccc75496d958))

### Enhancements made

- Make the downstream tester more configurable [#23](https://github.com/jupyterlab/maintainer-tools/pull/23) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-12-05&to=2021-12-05&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-12-05..2021-12-05&type=Issues)

## 0.4.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...34d22a5e70fb062c12a74d20a54f7967789ecb33))

### Enhancements made

- Add downstream tester [#21](https://github.com/jupyterlab/maintainer-tools/pull/21) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Update PR script job name to `run` [#19](https://github.com/jupyterlab/maintainer-tools/pull/19) ([@jtpio](https://github.com/jtpio))

- Add docs about the triage labels [#18](https://github.com/jupyterlab/maintainer-tools/pull/18) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-11-23&to=2021-12-05&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-11-23..2021-12-05&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2021-11-23..2021-12-05&type=Issues)

## 0.3.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v1...527efbd1eb05653e8c77bb69333d6c2bdf9a6aad))

### Enhancements made

- Sleep for 60 seconds on PR open in Label Enforcer [#15](https://github.com/jupyterlab/maintainer-tools/pull/15) ([@blink1073](https://github.com/blink1073))

### Maintenance and upkeep improvements

- Add a version spec for the check release build [#16](https://github.com/jupyterlab/maintainer-tools/pull/16) ([@blink1073](https://github.com/blink1073))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-11-18&to=2021-11-23&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-11-18..2021-11-23&type=Issues)

## 0.2.0

([Full Changelog](https://github.com/jupyterlab/maintainer-tools/compare/v0.1.0...ff4a0e69b16c45d8c48ff0862a501b0b57d5e91f))

### Enhancements made

- Add base setup action [#12](https://github.com/jupyterlab/maintainer-tools/pull/12) ([@blink1073](https://github.com/blink1073))
- Add label enforcer [#11](https://github.com/jupyterlab/maintainer-tools/pull/11) ([@blink1073](https://github.com/blink1073))
- Use releaser [#7](https://github.com/jupyterlab/maintainer-tools/pull/7) ([@blink1073](https://github.com/blink1073))
- Add a PR Script Workflow [#1](https://github.com/jupyterlab/maintainer-tools/pull/1) ([@blink1073](https://github.com/blink1073))

### Other merged PRs

- Add support for custom commit messages [#9](https://github.com/jupyterlab/maintainer-tools/pull/9) ([@jtpio](https://github.com/jtpio))

### Contributors to this release

([GitHub contributors page for this release](https://github.com/jupyterlab/maintainer-tools/graphs/contributors?from=2021-11-17&to=2021-11-18&type=c))

[@blink1073](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ablink1073+updated%3A2021-11-17..2021-11-18&type=Issues) | [@jtpio](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Ajtpio+updated%3A2021-11-17..2021-11-18&type=Issues) | [@welcome](https://github.com/search?q=repo%3Ajupyterlab%2Fmaintainer-tools+involves%3Awelcome+updated%3A2021-11-17..2021-11-18&type=Issues)

## 0.1.0

Add a PR Script Workflow by @blink1073 [#1](https://github.com/jupyterlab/maintainer-tools/pull/1)
