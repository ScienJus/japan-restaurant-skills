# Japan Restaurant Skills

Agent skills and CLI tools for finding Japanese restaurants, reading reviews, and checking online reservation dates and times. Hot Pepper Gourmet covers area directories, shop profiles, course terms and seat checks by course, date, time and party. Tabelog is the main integration; TableCheck and Pocket Concierge support anonymous discovery, courses and availability. OMAKASE is not implemented. Current operations are read-only and do not submit reservations.

If you find this project useful, please consider giving it a [star on GitHub](https://github.com/ScienJus/japan-restaurant-skills) to show your support.

Read the [responsible-use and account-risk notice](#responsible-use-and-account-risk) before making queries or authorizing access to an account.

## Use with an agent

Give an agent this repository URL or a local checkout, followed by a request such as:

> Use https://github.com/ScienJus/japan-restaurant-skills to find up to five lunch restaurants within 1 km of Kanazawa Station with a Tabelog rating of at least 3.5. Read AGENTS.md and the Tabelog skill, set up the CLI if needed, and report results with sources, commands, dependencies, and measured request costs.

The agent needs terminal access, Python (3.11.5+ for Hot Pepper Gourmet, 3.10+ for the other platforms), and outbound network access. It can clone or download the repository and use the CLI directly; global skill installation is optional. Ordinary queries require no API key, account, or browser. A chat interface without code execution cannot run the CLI from a URL alone.

To install a standalone platform skill in Codex, ask for one of these:

> Use $skill-installer to install https://github.com/ScienJus/japan-restaurant-skills/tree/main/skills/tabelog.

> Use $skill-installer to install https://github.com/ScienJus/japan-restaurant-skills/tree/main/skills/tablecheck.

> Use $skill-installer to install https://github.com/ScienJus/japan-restaurant-skills/tree/main/skills/pocket-concierge.

> Use $skill-installer to install https://github.com/ScienJus/japan-restaurant-skills/tree/main/skills/hot-pepper.

Then install its Python dependencies following the [Hot Pepper setup](skills/hot-pepper/SKILL.md#setup), [Tabelog setup](skills/tabelog/README.md#installation), [TableCheck setup](skills/tablecheck/SKILL.md#setup), or [Pocket Concierge setup](skills/pocket-concierge/SKILL.md#setup).

## Available skills

| Skill | Status | Capabilities |
| --- | --- | --- |
| [Tabelog](skills/tabelog/SKILL.md) | Available; main integration | Restaurant search, details, courses, reviews, awards, and online reservation availability |
| [Hot Pepper Gourmet](skills/hot-pepper/SKILL.md) | Available | Area directory shortlists, access, hours, budgets, course terms and exact seat checks by date, time and party |
| [TableCheck](skills/tablecheck/SKILL.md) | Available; first version | Restaurant discovery by area or coordinates, native single-day availability search, courses, multi-day availability, and course/seat combinations on supported public v1 and v2 booking pages |
| [Pocket Concierge](skills/pocket-concierge/SKILL.md) | Available; first version | Native area/date/party search, details, courses, calendar screening and course-linked sessions with party-size ranges; instant, request and waitlist modes stay separate |

- [Tabelog guide and acknowledgments](skills/tabelog/README.md): installation, commands, examples, and limitations.
- [Tabelog skill entry point](skills/tabelog/SKILL.md): agent workflows, evidence, and access rules.
- [Tabelog query costs](skills/tabelog/references/costs.md): request-count formulas, dependencies, and measurement scope.
- [TableCheck guide](skills/tablecheck/SKILL.md): commands, anonymous request policy, costs and acknowledgments.
- [Pocket Concierge guide](skills/pocket-concierge/SKILL.md): commands, inventory scopes, request costs and acknowledgments.

TableCheck's `--area` searches around a native location's center, not an administrative boundary. Single-day searches return indexed time-slot hints for the requested party; use `availability` on a chosen restaurant for a separate venue or course/seat check. The CLI selects the public v1 form or v2 booking grid for course/seat checks.

Shared command names do not imply identical options: TableCheck requires `--people` for inventory and uses exact `--time`; Tabelog can discover party sizes and uses `--time` as an upstream anchor. Use each command's `--help` for its parameters.

Pocket Concierge returns party-size bounds directly for each session; `--people` is optional for sessions and requires `--date` for search. Its calendar is a restaurant-level date signal. Session time filters match reported start times; source end times are not meal durations. Request-booking and waitlist results are distinct from instant-confirmation options.

Tabelog, TableCheck and Pocket Concierge `detail` responses include `practical_info`: published reservation, payment and child-policy evidence, plus listed website/booking links. Missing information stays unknown; details do not verify seats, child eligibility or every possible booking channel. These fields reuse existing requests; TableCheck adds one public-form read when v1 notices are missing from its API.

All CLIs return JSON and an exit code: `0` for `status=ok`, `3` for `status=partial` with known data and top-level `errors`, and `1` for `status=error` with an `error`. Request failures, required-field parsing failures and incomplete verification must not be reported as success or an empty menu/no seats. A recovered request failure still returns partial. Normal page/result caps use `coverage=limited` and do not themselves cause an error. Optional information absent from the source stays null; inspect each query's scope and coverage.

## Local setup

Hot Pepper Gourmet requires Python 3.11.5+. The other tools support Python 3.10+. The combined setup uses Python 3.12 (recommended), HTTPX, Beautiful Soup, and jpholiday. No Node.js or browser dependency.

Run from the repository root. Check `python3 --version` first; if it is older than 3.11.5, use a suitable interpreter such as `python3.12` in the first command instead. See the [Tabelog installation guide](skills/tabelog/README.md#installation) for interpreter installation and standalone skill use.

```bash
git clone https://github.com/ScienJus/japan-restaurant-skills.git
cd japan-restaurant-skills
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.lock
.venv/bin/python -m pip install --no-deps -e .
bin/tabelog doctor
bin/tablecheck doctor
bin/hot-pepper doctor
bin/hot-pepper list /SA63/Y841/X841/ --limit 3
bin/pocket-concierge doctor
bin/tabelog search --station 金沢駅 --radius-m 1000 --min-rating 3.5 --meal lunch
bin/tablecheck search --area 金沢 --radius-m 10000 \
  --date 2026-12-02 --people 2 --limit 5
bin/pocket-concierge slots 245672 --date 2026-12-02 --people 2 --meal dinner
```

Replace the example date with a current or future trip date. The installed commands `hot-pepper`, `tabelog`, `tablecheck` and `pocket-concierge` are also available inside the virtual environment.

Platform instructions and implementations live in `skills/<platform>/`; `bin/` contains source-tree launchers. `tests/` holds offline behavior checks and necessary fixtures, and `scripts/check_submission.py` checks the publishable file set. No background server or shared browser runtime is needed.

## Development

Offline validation:

```bash
.venv/bin/python -m unittest discover -s tests -p 'test_*.py'
.venv/bin/python -m pip check
.venv/bin/python scripts/check_submission.py
```

Repository documentation and skill metadata are maintained in English only. Japanese names, addresses, cuisine labels, and source fixtures retain their original wording. Agents respond in the user's language.

`research/`, virtual environments, caches, and build outputs are ignored. Tests use the necessary samples in `tests/fixtures/` and do not require development captures.

GitHub Actions builds and installs the wheel, runs the offline tests and submission checks, and checks all installed commands and source launchers on pushes and pull requests. It does not query restaurant platforms.

## Responsible use and account risk

This project is provided for learning, research, and reference. Users are responsible for checking and following applicable laws, platform terms, published crawling rules, and privacy and intellectual-property requirements. It does not authorize access to restricted content or use of third-party data beyond the rights granted by its owners. Do not use it for bulk harvesting, disruptive traffic, or bypassing access restrictions. The project is independent of, and is not endorsed by, the platforms it queries.

Hot Pepper reads one public HTML page per query. The other CLIs are designed to reduce unnecessary requests and service load through serial requests, default 1–2.5-second same-site delays, per-command caching and request limits, early stopping once enough restaurants match, native batch search, and calendar reuse or screening before candidate time-slot queries. They stop further reads on access denials, challenges, rate limits, and service-unavailable responses. These measures reduce traffic; they do not guarantee zero impact, continued access, or protection from blocking. Limits apply within each command, so users and agents must also coordinate separate commands and respect server cooldowns. See the [Tabelog request policy](skills/tabelog/references/access.md#request-policy), [TableCheck request policy](skills/tablecheck/SKILL.md#request-policy-and-interpretation), and [Pocket Concierge request policy](skills/pocket-concierge/SKILL.md#request-policy-and-costs).

All currently implemented CLI queries work without personal account credentials and do not import a user's login cookies or browser profile. If a future feature or browser-assisted workflow requires a user identity, the tool or agent must first explain the platform and account involved, the purpose and actions, which credentials or session data would be used, and the account/privacy risks. It must obtain the user's explicit consent for that scope **before accessing, importing, reusing, or transmitting credentials, login cookies, tokens, or an authenticated session**. General permission to search for restaurants does not authorize account access. Credentials and session data must not be included in logs, reports, commits, or shared captures.

Users decide whether to authorize account-based access and accept the associated risks, including additional verification, account restrictions or suspension, and exposure of account or personal data. Consent does not guarantee that a platform permits the activity or that an account will be unaffected. The software and returned information are provided as is; no guarantee is made about accuracy, completeness, availability, or suitability for a particular purpose. Verify important restaurant and booking information with the platform or restaurant. To the extent permitted by applicable law, authors and contributors disclaim warranties and liability for losses arising from use, including account consequences, as set out in the [MIT License](LICENSE).

This notice describes the project's intended use and operating rules; it does not add restrictions to the MIT software license or grant rights to third-party services or data.

## License

This project is licensed under the [MIT License](LICENSE). Upstream parser attribution and its MIT notice are retained under [licenses/](skills/tabelog/scripts/tabelog_client/licenses/tabelog-cli.txt), with provenance included in the wheel.
