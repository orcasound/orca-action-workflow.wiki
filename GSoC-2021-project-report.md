This repository was created as part of the 2021 Google Summer of Code project [Github Actions Workflows for Scheduled Algorithm Deployment](https://summerofcode.withgoogle.com/projects/#6046796926681088).

## Code contributions
Finished/in progress/planned work can be tracked on the corresponding [board](https://github.com/orcasound/orca-action-workflow/projects/1).

### Infrastructure
- .gitignore [[1](https://github.com/orcasound/orca-action-workflow/pull/4), [2](https://github.com/Molkree/orca-action-workflow/commit/39f4ed84203f1b22a44f37bf974807ab2e0acc6b)]
- License [PR](https://github.com/orcasound/orca-action-workflow/pull/33)
- Code Quality
    * pre-commit hooks with isort, Black, pyupgrade [PR](https://github.com/orcasound/orca-action-workflow/pull/5)
    * flake8 [PR](https://github.com/orcasound/orca-action-workflow/pull/21)
    * pep8-naming [PR](https://github.com/orcasound/orca-action-workflow/pull/43)
    * generic hooks [PR](https://github.com/orcasound/orca-action-workflow/pull/40)
    * linting through GitHub Actions on PRs and pushes using pre-commit hooks [PR](https://github.com/orcasound/orca-action-workflow/pull/22) (this was later changed to only pushes as we switched to [pre-commit.ci](pre-commit.ci) [PR](https://github.com/orcasound/orca-action-workflow/pull/26))
    * rewritten linting workflow to utilize matrix jobs [PR](https://github.com/orcasound/orca-action-workflow/pull/44)

### Features
- Orcasound workflow [PR](https://github.com/orcasound/orca-action-workflow/pull/6)

  Functionally it's similar to the OOI workflow, however with a hardcoded data source folder for tests. Spectrogram creation is different from OOI as well. `print`s were replaced with proper `logging` (for OOI too). Orcasound Python script also has some inputs (input_dir, output and NFFT (spectrogram parameter). Some NFFT investigation [[1](https://github.com/orcasound/orca-action-workflow/pull/6#issuecomment-864628314), [2](https://github.com/orcasound/orca-action-workflow/pull/6#issuecomment-864642111)]. `.ts` to `.wav` conversion was done using `ffmpeg-python`.
  * bug fixes: [fix](https://github.com/orcasound/orca-action-workflow/pull/27) handling of very short files (corresponding [issue](https://github.com/orcasound/orcanode/issues/32) upstream), [fix](https://github.com/orcasound/orca-action-workflow/pull/39) redefinition of builtin function

- OOIPy in OOI workflow [PR](https://github.com/orcasound/orca-action-workflow/pull/29)

  OOI workflow was rewritten to use OOIPy package. Instead of processing each raw file it now processes 5-minute time chunks. Spectrogram creation is now reused between OOI and Orcasound, works for mono and stereo audio.

- OOI inputs [PR](https://github.com/orcasound/orca-action-workflow/pull/36)

  Added input arguments to OOI Python script (using `argparse`, similar to Orcasound) and to the workflow itself. Now it is possible to choose hydrophone node, start and end time, segment length (acquired audio is split into 5-minute length chunks by default), output directory and NFFT. This PR also added the first tests, for utility functions (spectrogram creation) and integration tests for OOI with downloading data.
  * bug fixes: [fix](https://github.com/orcasound/orca-action-workflow/pull/49) failing test for spectrograms

- GitHub Action for OOI

  [Repository](https://github.com/orcasound/get-ooi-data). Docker Action acquiring data from OOI, basically a replica of existing workflow, input arguments: node, start, end time, output directory. [Example run](https://github.com/orcasound/get-ooi-data/actions/runs/1156962692).

## Blog posts
  - [GitHub Actions for orcas, month #1](https://www.orcasound.net/2021/07/14/github-actions-for-orcas-month-1/)
  - [GitHub Actions for orcas, month #2](https://www.orcasound.net/2021/08/08/github-actions-for-orcas-month-2/)
  - [GitHub Actions for orcas, month #3](https://www.orcasound.net/2021/09/14/github-actions-for-orcas-month-3/)

## Miscellaneous
- [Investigated](https://github.com/orcasound/orca-action-workflow/issues/20) using Sox for spectrogram creation
- [Discovered](https://github.com/orcasound/orca-action-workflow/issues/23) some extra files in AWS buckets
- [Contributed](https://github.com/ooipy/ooipy/pulls?q=is%3Apr+author%3AMolkree+) to the OOIPy package
- Met lots of great people and had fun this summer 🎉