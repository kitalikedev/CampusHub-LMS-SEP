## Linked Tickets
- **Jira Ticket:** `CH-xx`
- **GitHub Issue:** Closes #<issue-number>

## Summary
- Briefly describe what changed and why.

## Related FR / BR / Design Docs
- Reference applicable `FR-*`, `BR-*`, or `docs/plan/*` sections (or `N/A` for infra/docs).

## Verification / Tests
- [ ] Backend checks passed (`cd api && pytest -q`) *(or N/A)*
- [ ] Frontend checks passed (`cd web && npm run lint && npx tsc --noEmit && npm run check:i18n && npm run build`) *(or N/A)*
- [ ] Screenshots attached (for UI or diagram changes)

## Checklist
- [ ] Commit messages follow `CH-xx: short description (refs #<issue>)`
- [ ] Branch follows `feat/CH-xx-...`, `fix/CH-xx-...`, or `docs/CH-xx-...`
- [ ] GitHub Actions CI passes
- [ ] No `.env`, secrets, build artifacts, or personal/AI memory files committed
- [ ] Relevant docs updated (`docs/PROGRESS.md`, `03-BUSINESS-RULES.md`, etc. if applicable)
