# Runner artifact handoff

For public-safe jobs only. Never put private project data, credentials, Drive folder identifiers or signed download URLs in this public repository, workflow logs or artifacts. Do not attach a private self-hosted runner here.

1. Choose standard free GitHub-hosted runner and submit only public-safe inputs. Use the existing cloud-transfer workflow as a minimal example.
2. Check workflow conclusion and job logs. List artifacts for the exact run; record the artifact ID and SHA-256 digest. Download the artifact using the authenticated GitHub connector.
3. In ChatGPT, pass the exact exported `file_...` file ID as the Drive upload file reference (not the download URL or a JSON-encoded reference object). Resolve the destination folder and correct Drive account through the connected Drive service; do not guess from duplicate display names.
4. Read the uploaded file metadata and compare SHA-256, size and parent folder. Deliver the verified Drive link. If upload or verification fails, report the failure and provide the recovered artifact through chat when available.

The small synthetic ZIP transfer was verified end-to-end. Large file transfers and private self-hosted project delivery have not been validated by this test. No Drive secrets or persistent relay are needed for this method. Do not assume unattended delivery after the chat ends.
