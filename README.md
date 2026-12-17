# AI List Assist Roadmap 🗺️

Public planning companion for [AI List Assist](https://github.com/JenR8ed/AI-List-Assist), Jennifer McKinley's applied AI engineering project.

This roadmap describes development direction, not a released product or a promise of delivery dates. The main [AI-List-Assist repository](https://github.com/JenR8ed/AI-List-Assist) is public and under active development.

## Current project baseline

The default branch currently contains a legacy Flask/Jinja application with SQLite persistence, AI-assisted product intake and valuation workflows, listing-draft functionality, and eBay integration code.

A verified end-to-end production marketplace workflow is **not** claimed. The current stack and the intended migration architecture are deliberately distinguished:

| Area | Current state |
|---|---|
| Application runtime | Flask / Jinja |
| Persistence | SQLite in the legacy application |
| AI workflow | Gemini/vision-assisted extraction and structured processing code |
| Marketplace | eBay integration code exists; live OAuth and end-to-end publishing are not verified |
| Human approval / publishing gates | Local session sign-in, CSRF, persisted draft approval, and publishing disabled by default merged in PR #253; production readiness and live eBay OAuth/publishing not claimed |
| Test coverage | Regression and smoke tests exist; test scope is documented in the main README |

## Engineering priorities

1. **Security boundaries:** maintain and regression-test the merged session authentication, CSRF protection, server-side approval, and default-off publishing safeguards before any credential-based or deployment work.
2. **Regression reliability:** keep tests aligned with the actual behavior and isolate test data from developer files.
3. **AI workflow quality:** validate structured outputs, handle uncertain model responses, and build repeatable evaluation practices.
4. **Migration:** move incrementally from Flask/Jinja/SQLite toward FastAPI, Pydantic/SQLModel, PostgreSQL, and React/Next.js.
5. **Operational readiness:** verify external integrations, deployment configuration, observability, and failure handling before making production claims.

## Directional roadmap

| Workstream | Direction | Status |
|---|---|---|
| Product intake and image-assisted extraction | Improve input validation and structured data quality | Active development |
| Valuation and listing drafts | Maintain and test the legacy workflow | Active development |
| eBay integration | Verify OAuth, API behavior, and safe publishing gates | Integration code present; live flow unverified |
| Reporting and analytics | Improve repeatability and reporting | Planned / under review |
| PostgreSQL and async processing | Introduce after migration design and tests are ready | Migration target |
| Additional marketplaces | Evaluate only after the core workflow is reliable | Future exploration |
| Multi-user collaboration | Define security and tenancy requirements first | Future exploration |

## What this roadmap does not claim

- No released v1.0, v1.5, v2.0, or v3.0 milestones.
- No guaranteed release dates.
- No completed enterprise-scale platform.
- No verified live eBay publishing workflow.
- No production deployment claim.

## Feedback and issues

For bugs, feature requests, and technical discussion, use the [main repository issue tracker](https://github.com/JenR8ed/AI-List-Assist/issues). Please include reproduction steps, expected behavior, and relevant test context.

## Links

- [AI List Assist source repository](https://github.com/JenR8ed/AI-List-Assist)
- [Jennifer McKinley's engineering portfolio](https://jenr8edai.com/)
- [GitHub profile](https://github.com/JenR8ed)

---

**Maintained by:** [@JenR8ed](https://github.com/JenR8ed)  
**Status review:** December 2026
