This repository was created as part of the Google Summer of Code project [Github Actions Workflows for Scheduled Algorithm Deployment](https://summerofcode.withgoogle.com/projects/#6046796926681088).

## What was done
Finished/in progress/planned work can be tracked on the corresponding [board](https://github.com/orcasound/orca-action-workflow/projects/1).

### Infrastructure
- .gitignore [[1](https://github.com/orcasound/orca-action-workflow/pull/4), [2](https://github.com/Molkree/orca-action-workflow/commit/39f4ed84203f1b22a44f37bf974807ab2e0acc6b)]
- Code Quality
    * pre-commit hooks with isort, Black, pyupgrade [PR](https://github.com/orcasound/orca-action-workflow/pull/5)
    * flake8 [PR](https://github.com/orcasound/orca-action-workflow/pull/21)
    * linting through GitHub Actions on PRs and pushes using pre-commit hooks [PR](https://github.com/orcasound/orca-action-workflow/pull/22) (this was later changed to only pushes as we switched to [pre-commit.ci](pre-commit.ci) [PR](https://github.com/orcasound/orca-action-workflow/pull/26))

### Features
- Orcasound workflow [PR](https://github.com/orcasound/orca-action-workflow/pull/6)

  Functionally it's similar to the OOI workflow, however with a hardcoded data source folder for tests. Spectrogram creation is different from OOI as well. `print`s were replaced with proper `logging` (for OOI too). Orcasound Python script also has some inputs (input_dir, output and NFFT (spectrogram parameter). Some NFFT investigation [[1](https://github.com/orcasound/orca-action-workflow/pull/6#issuecomment-864628314), [2](https://github.com/orcasound/orca-action-workflow/pull/6#issuecomment-864642111)]. `.ts` to `.wav` conversion was done using `ffmpeg-python`.
  * bug fixes: [fix](https://github.com/orcasound/orca-action-workflow/pull/27) handling of very short files (corresponding [issue](https://github.com/orcasound/orcanode/issues/32) upstream)