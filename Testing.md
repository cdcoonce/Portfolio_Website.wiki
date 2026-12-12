# Testing

<!-- generated:start -->
## Test Strategy

The unit suite runs on **Jest** and covers the framework-free logic in `src/lib/*` — `carousel.js` (pure wrap-around index math + initials) and `chat.js` (rate limiting, assistant-markdown rendering, and the Lambda `sendMessage` client). These are the modules the React islands import, so testing them directly keeps the fast unit layer independent of the DOM. A Python/**Playwright** E2E suite under `tests/` targets the **retired vanilla DOM** and is **not run in CI** — porting it to the Astro + React UI is a tracked follow-up.

## JavaScript Tests (Jest)

| File | Type | Describe Blocks |
|---|---|---|
| `portfolio-carousel.test.js` | Jest | carousel index math, initials |
| `portfolio-chat.test.js` | Jest | rate limiting, renderAssistantMarkdown, renderAssistantMarkdown safety, +1 more |
| `portfolio-featured.test.js` | Jest | featuredProjects, WAGA card links |
| `work-filter.test.js` | Jest | matchesFilter, matchesQuery, filterProjects, +1 more |

### Jest Configuration

| Setting | Value |
|---|---|
| `testEnvironment` | `jest-environment-jsdom` |

## Python Tests

Wiki-generator tests (`tests/test_wiki_phase*.py`) run in CI. The Playwright E2E tests (`tests/test_*.py` for the site DOM) target the retired vanilla markup and are **pending a port** to the Astro + React UI — they are not part of the CI gate.

| File | Location |
|---|---|
| `test_accessibility.py` | `tests` |
| `test_askai.py` | `tests` |
| `test_build_knowledge_base.py` | `tests` |
| `test_ci_classify.py` | `tests` |
| `test_ci_unit_selection.py` | `tests` |
| `test_contact.py` | `tests` |
| `test_evals_calibration_rejudge.py` | `tests` |
| `test_evals_calibration_sample.py` | `tests` |
| `test_evals_calibration_score.py` | `tests` |
| `test_evals_credentials.py` | `tests` |
| `test_evals_dataset.py` | `tests` |
| `test_evals_golden.py` | `tests` |
| `test_evals_graders.py` | `tests` |
| `test_evals_heldout.py` | `tests` |
| `test_evals_heldout2.py` | `tests` |
| `test_evals_heldout3.py` | `tests` |
| `test_evals_heldout4.py` | `tests` |
| `test_evals_link_retention.py` | `tests` |
| `test_evals_rejudge_results.py` | `tests` |
| `test_evals_retrieval.py` | `tests` |
| `test_evals_runner.py` | `tests` |
| `test_experience.py` | `tests` |
| `test_links.py` | `tests` |
| `test_overview.py` | `tests` |
| `test_responsive.py` | `tests` |
| `test_semantic.py` | `tests` |
| `test_seo.py` | `tests` |
| `test_tabs.py` | `tests` |
| `test_testimonials.py` | `tests` |
| `test_wiki_phase1.py` | `tests` |
| `test_wiki_phase2.py` | `tests` |
| `test_wiki_phase3.py` | `tests` |
| `test_wiki_phase4.py` | `tests` |
| `test_work.py` | `tests` |
| `test_lambda.py` | `lambda/tests` |
| `test_length_cap.py` | `lambda/tests` |
| `test_requirements_pin.py` | `lambda/tests` |

## Pytest Markers

| Marker | Description | Run Command |
|---|---|---|
| `slow` | visual regression tests | `uv run pytest -m slow` |
| `a11y` | accessibility tests | `uv run pytest -m a11y` |
| `e2e` | end-to-end browser tests | `uv run pytest -m e2e` |
| `validation` | HTML/CSS validation tests | `uv run pytest -m validation` |
| `ci` | CI/CD workflow logic tests (no browser required) | `uv run pytest -m ci` |
<!-- generated:end -->
