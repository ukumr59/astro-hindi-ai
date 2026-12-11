# GitHub Actions workflow maintenance

## Production workflow

- Workflow: **AstroPratidin Automated Production**
- File: `.github/workflows/astropratidin-v21.yml`
- Default branch: `main`
- Scheduled trigger: daily at `10:30 UTC` (16:00 India Standard Time).
- Manual trigger: `workflow_dispatch`.

## Preventing scheduled-workflow inactivity

GitHub may automatically disable scheduled workflows in public repositories after 60 days without repository activity. A successful scheduled run by itself should not be treated as a substitute for repository activity.

Maintenance checklist:

1. Keep meaningful project changes, documentation updates, and maintenance fixes committed to the default branch.
2. Review the Actions page at least monthly and confirm that **AstroPratidin Automated Production** is enabled.
3. Check the latest scheduled run and confirm its conclusion is successful.
4. If GitHub disables the workflow, re-enable it from **Actions → AstroPratidin Automated Production → Enable workflow**.
5. Do not change the production schedule, publishing logic, or secrets merely to address an inactivity warning.

This document records the operational maintenance procedure; it does not itself change the workflow or guarantee that GitHub will never disable it.
