# Build and release

## Check the application locally

From the repository root, use Node.js 22 and npm. Run `npm ci`, then
`npm run check` to check the frontend or `npm run dev` to try it locally.
To test the release verifier, use Python 3.11 or later and run
`python -B -m unittest discover -s tests`.

## Choose the build

If the application inputs and version haven't changed, reuse the approved
downloads and keep the original `BUILD.json`. For 1.4.3, the verifier
compares the moved sources with the original Suite build and its artifacts.

If an input has changed, run `.github/workflows/plan-viewer.yml` on the
branch that contains the committed change. The workflow checks the frontend
and the Rust project reader, builds all four platform bundles and creates
`SHA256SUMS.txt`. Run native builds only in GitHub Actions. Don't install
Rust locally for this project.

## Verify the downloads

Download the eleven binaries and checksums from that successful Actions run into
a new, empty folder outside the repository under `skills/temp/release/`
(for example `skills/temp/release/scoville-plan-viewer/`). Add `BUILD.json`
with its `version`, `platforms`, `workflow_run` and exact `source_commit`.

Run the verifier before you upload the files.

```text
python scripts/verify_release.py --assets-root <staging-folder>
```

Create an annotated tag matching the Viewer version on the verified application
commit. Publish the twelve verified download files, excluding local `BUILD.json`.
The migration Release identifies the original build run and commit explicitly.
Run it again after the upload.

```text
python scripts/verify_release.py --assets-root <staging-folder> --release benjaminstelzer/scoville-plan-viewer=vX.Y.Z
```

The verifier checks the version numbers, the full list of binaries, their
checksums and the current build inputs against the successful Actions jobs
and their artifacts. Uploaded files are
checked by name, state, size and digest without downloading them again.
Preserve previous downloads until a replacement passes. No Skill release is needed.

## Check compatibility with Plan

GitHub Actions also compares progress with the public Plan package and fixture at the
explicit revision pinned in the workflow. Update that pin when adopting a new
Plan progress contract. For changes to Plan progress semantics, run the explicit cross-repository check:

```text
python scripts/check_plan_compatibility.py --plan-root <exact-plan-package> --fixture-root <plan-development/tests/fixtures/valid-profile>
```

The script compares the progress the Viewer shows with the result from
the Plan selector you supply. To run the Skill tests on their own, you
don't need a copy of the Viewer. Keep each implementation in its own
repository.
