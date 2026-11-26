# NexPaper for TOS 7

NexPaper archives documents on the NAS and provides local OCR and search. This TOS release uses upstream NexPaper 1.12.0 on x86_64 and aarch64.

Open NexPaper from App Center or visit `http://NAS:19156` from a trusted network. Read the protected setup code at `/data/.tos-setup-code` inside the container as an authorized NAS administrator. Use it to create the first operator account and choose a password. Enroll an authenticator app and save the recovery codes. Upload a PDF into the default vault to get started. Use a TLS proxy and set the public URL and authorized proxy before allowing remote access.

The service runs as UID and GID 1000. Its `/data` mount contains originals, the document store, configuration and backups. Use NexPaper's backup feature and store backups securely. Review the data mount and backup status before uninstalling or upgrading.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/DerKezorm/nexpaper)
