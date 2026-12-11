# Release notes

Each release's notes, in a file named after its tag (`v0.0.3.md` for
`v0.0.3`). Write the file and commit it before pushing the tag: the Build
workflow fails a tag that has no notes file, and publishes the release with
the file's text, followed by each download's SHA-256.
