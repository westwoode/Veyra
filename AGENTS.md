# Veyra repository rules

## Commit identity and attribution

- All Veyra development commits must use an identity explicitly approved by the repository owner (`westwoode`). Verify both author and committer metadata and the complete commit message before publishing.
- Do not add automated co-author trailers, generator signatures, contributor badges, or automated contributor identities to commits, pull requests, or project documentation.
- Do not rewrite or misattribute third-party authorship. Keep the original reference repository and its historical commit graph outside Veyra's published repository. Record the pinned source revision and paths for any approved reuse and retain all legally required upstream copyright and license notices.
- Do not merge, push, or import historical reference branches into the permanent Veyra repository. Selective adaptations must enter as new, reviewed Veyra commits with appropriate provenance.
- If commit metadata does not meet these rules, stop before publishing and resolve it with the repository owner. Never rewrite shared history unnecessarily.

## Development workflow

- Keep changes incremental, tested, and reviewable through focused branches and pull requests. Never modify the upstream reference repository.
- Complete Phase 0 and the approved project blueprint before implementing production features or designing the production interface.
- Never commit API keys, credentials, or sensitive user data.
