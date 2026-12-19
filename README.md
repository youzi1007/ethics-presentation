# The Cost of Convenience

Basketfield is a fictional online retailer and interactive ethics project about consumer autonomy, justice, commercial incentives and engineering responsibility.

## Experience

- `index.html`: project overview and entry points.
- `privacy/`: three-round guided storefront, data trail, product-team decisions and session report.
- `cases/`: seven ethical dilemmas with choice-specific consequences and an evolving information lifecycle.
- `analysis/`: central ethical argument and supporting references.

The storefront report links to the cases with optional boolean-only context stored temporarily in sessionStorage. Cases remain independently accessible and consume that context once. No backend is required. All 38 catalog photographs are served locally. See `privacy/PHOTO_SOURCES.json` and the storefront’s photo credits for source and attribution information.

## Instructor review

For a quick review, read the analysis and compare the alternatives in any individual case. The full storefront journey is optional and requires no real-world waiting or participant study. Each case exposes its ethical analysis without requiring a decision. Individual written reflections are separate submissions.

## Scope

All profiles, prices and outcomes are fictional. The simulation uses deterministic rules, not a trained model or empirical participant data. The earlier hiring prototype is retained in the repository but is not part of the final project.

## Local preview

Run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000/`.

## Acceptance checks

- Complete the storefront with different consent choices and follow the session report link.
- Confirm the scenario context reflects those choices without exposing actual attribute values.
- Open cases directly in a fresh tab; verify undecided policies are labeled.
- Change earlier decisions and inspect later lifecycle context; reset clears the decision record.
- Read every case without playing; verify all three alternatives are available.
- Check keyboard navigation, narrow screens, links, and the analysis page.

These are manual acceptance criteria, not a claim that browser tests have passed.
