# Maintaining the cheat sheets

## Add or update a sheet

1. Search the index for an existing sheet; update the canonical file rather than duplicating it.
2. Copy `templates/cheatsheet-template.md` into the appropriate `cheatsheets/<category>/` directory. Use lowercase kebab-case filenames.
3. Keep examples copyable and use descriptive placeholders instead of real credentials or personal paths.
4. Check flags against the local help or manual for the stated implementation. Test representative commands in a disposable environment when possible. State what was and was not tested.
5. Flag destructive actions and document safe checks or alternatives. Never commit secrets, private data, or sensitive outputs.
6. Update the README index when a sheet is added or moved. Verify links before committing.

For cross-platform tools such as SCP, keep one canonical sheet and provide shell-specific examples where paths or quoting differ.

Short command references may combine installation, syntax, verification and precautions into concise sections, provided the essential information is retained.

## Review checklist

- [ ] Scope, prerequisites and platform are clear.
- [ ] Commands have concise descriptions and correct syntax.
- [ ] Examples use safe placeholders.
- [ ] Destructive or security-sensitive options are identified.
- [ ] Verification and limitations are accurately recorded.
- [ ] README index and relative links are correct.

## Commit examples

```bash
git add README.md cheatsheets/powershell/zip-unzip.md
git commit -m "docs(powershell): add ZIP and UNZIP cheat sheet"
```

For corrections, use `docs(<category>): fix <topic>`; for new sheets, use `docs(<category>): add <topic> cheat sheet`.

## Documentation attribution

Prepared using **Project Documentation OS** — Knowledge Management and Technical Documentation workflows.
