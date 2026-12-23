# Administrator bootstrap

On a fresh instance, Krynetic generates a 24-character password for the
`admin` account when no administrator credentials are supplied.

For persistent storage, read `initial-admin-password` in the storage directory.
Move the password into your secret manager and remove the file after securing it.
Restrict access to the storage directory. On Windows, configure appropriate ACLs.

Temporary instances print the initial password to stderr. Protect container logs
accordingly.

To supply credentials explicitly, pass both `--admin-username` and
`--admin-password`. Process arguments may be visible to other users. On an
existing instance, the supplied credentials must match an existing administrator.

Back up the storage volume securely and keep externally supplied AES keys
in your secret manager.
