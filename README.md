# Aro's Homebrew tap

Install Aro's command-line tools with [Homebrew](https://brew.sh), on macOS or Linux:

```sh
brew install arocomputer/tap/ask
```

| Formula | What it is |
| --- | --- |
| [`ask`](Formula/ask.rb) | [Ask](https://aro.computer/ask) hands tasks to subagents that work in the background. |

`brew upgrade` brings each tool's latest stable release. Pre-releases never reach
this tap.

## How formulas get here

Each product's release writes its formula and commits it here, so a formula always
matches a published release and its checksums. Don't edit them by hand: change the
generator in the product's repository (Ask's is `.github/release/formula.sh`), and
the next release brings the change.

Every change is checked by [`check.yml`](.github/workflows/check.yml), which installs
and tests each formula on macOS and Linux as people will.

Problems with a tool belong in its own repository, such as
[arocomputer/ask](https://github.com/arocomputer/ask/issues).

The formulas are under the [BSD 2-Clause License](LICENSE), as Homebrew's are; each tool keeps its own license.
