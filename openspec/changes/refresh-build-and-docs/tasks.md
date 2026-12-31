## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_refresh_build_docs`. Verify with `git branch --show-current`.
- [ ] 1.2 Record the current artifact list, plugin size, and overlay appearance. Verify with a clean Release | Win-x86 build.

## 2. Dependencies and tools

- [ ] 2.1 Replace FreeType with a verified release and update Premake paths. Verify that no build reference to 2.12.1 remains and that license files are present.
- [ ] 2.2 Match or replace `tools/premake5.exe` and check its SHA-256 before generation in CI. Verify that a changed file fails the check.
- [ ] 2.3 Pin all workflow actions by full commit SHA. Verify both workflows on the working branch.

## 3. Code quality

- [ ] 3.1 Enable warnings for ECM-R sources and classify the first report. Verify that each remaining suppression has a reason.
- [ ] 3.2 Fail the build on new product warnings. Verify with a temporary warning, then remove it.
- [ ] 3.3 Remove unreferenced candidates one by one. Verify repository search results and the Release build after each group.

## 4. Documentation and changelog

- [ ] 4.1 Correct the documentation errors listed in `design.md`. Verify against a real package and deployment.
- [ ] 4.2 Add the planned `CHANGELOG.md` entries. Verify their classification against `main`.

## 5. Validation

- [ ] 5.1 Run `.\generate.bat` and build Release and Debug for Win-x86. Verify the expected artifacts and compare them with task 1.2.
- [ ] 5.2 Run a short in-game check of startup, overlay text, playback, and a race transition. Verify no intended behavior changed.
- [ ] 5.3 Run `openspec validate "refresh-build-and-docs" --type change --strict` and `git diff --check`. Verify that both pass and that `specs` is reported as skipped.
