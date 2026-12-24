# Google Drive synchronization

The `Google Drive bidirectional sync` workflow synchronizes the linked Drive folder with `drive-sync/` in this repository. It runs every 15 minutes, on pushes to `main`, and when manually dispatched. Repository changes are committed by `github-actions[bot]`.

## Required setup

1. In Google Cloud, create a service account and enable the Google Drive API for its project.
2. Create a JSON key for that service account and add the complete JSON as the repository Actions secret `GDRIVE_SERVICE_ACCOUNT_JSON` (`Settings` → `Secrets and variables` → `Actions`). Never commit the key or paste it into workflow files.
3. Share the Drive folder with the service account's `client_email` as an editor. The workflow is scoped to folder ID `1N8sKAZHjal2K73u4HgsaXOCnDwX0rrOg`.
4. In repository `Settings` → `Actions` → `General`, allow the `GITHUB_TOKEN` to have read and write permissions. The workflow requests only `contents: write`.
5. Run the workflow manually once after setup and inspect the initial result.

## Sync behavior and safety

- Files flow in both directions between the folder and `drive-sync/`; deletions are synchronized too.
- If both sides changed a file, rclone keeps conflict copies with a `conflict` suffix for review.
- The first run establishes the bisync baseline and prefers the newer copy when resolving existing same-name files; a numbered conflict copy is retained.
- Bisync state is stored in the Actions cache so scheduled runs can detect changes and deletions. If that cache is evicted, the next run re-establishes the baseline.
- The default 50% maximum-delete guard remains enabled; a run aborts rather than applying a very large deletion batch. Review the run before retrying.
- This repository is public. Every file synchronized from Drive becomes publicly accessible here. GitHub blocks individual files larger than 100 MiB; keep large assets in Drive only.
- Google-native documents may be exported to Office formats by rclone. Review the first run for expected names and formats.
