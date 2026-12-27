# Brädspelsdesigner

Assistent för idéutveckling, spelmekanik, regler, speltest, balans och print-and-play. Projektet använder GPT Byggaren **1.7.1**, med projektversion **1.3.0**.

## Distributioner

Alla byggs från samma kanoniska källor. Filnamnen använder projekt-ID `boardgamedesigner` utan gpt-prefix.

| Mål | ZIP (version 1.3.0) |
|---|---|
| ChatGPT Chat | `boardgamedesigner-chat-1.3.0.zip` |
| OpenAI Plugin | `boardgamedesigner-plugin-1.3.0.zip` |
| Claude Projects | `boardgamedesigner-claude-project-1.3.0.zip` |
| Claude Skills | `boardgamedesigner-claude-skills-1.3.0.zip` |
| Claude Plugin | `boardgamedesigner-claude-plugin-1.3.0.zip` |
| OpenCode | `boardgamedesigner-opencode-1.3.0.zip` |

Claude Plugin erbjuder `/boardgamedesigner:start` för automatisk routing till game-design, rules-playtest, print-and-play eller project-lifecycle. Direktanrop är också möjliga.

## Källor och byggen

- `gpt-project.yaml` är auktoritativt distributionskontrakt.
- `canonical/core.md` och `canonical/skills/*/behavior.md` är kanoniska instruktioner.
- `knowledge/` innehåller domänkunskap; de 15 numrerade filerna i `gpt-builder-upload/` och dess index är historiskt Builder-material.
- `assistant/instructions.md` och `gpt-final-config/` bevaras för spårbarhet, inte som alternativa aktiva instruktioner.
- `runtime-distribution-registry.yaml` och 1.5-kontrakten är historiska, inte aktiva buildkontrakt.

CI installerar den exakt versionslåsta originalmotorn, kör självtest och lint, bygger projekt-ZIP plus sex distributioner och verifierar artefakter. Lokalt används den installerade motorn:

```bash
export PYTHONDONTWRITEBYTECODE=1
python -m pip install PyYAML jsonschema
python scripts/build_distributions.py --version "$(cat VERSION)"
python scripts/finalize_opencode.py
python scripts/validate_distributions.py
python scripts/validate_generated_delivery.py --project-root . --dist-dir dist --require-current-targets
python scripts/validate_modular_skills_packaging.py
python scripts/verify_modular_content.py
python -m unittest discover -s tests -p 'test_g03_zip_inventory.py' -v
python scripts/check_g01_g03_preflight.py
```

Vid GitHub Release styr taggen versionsnumret; annars används `VERSION`. Custom GPT är inte ett aktivt distributionsmål. Ingen separat projektspecifik Engine behövs: skripten är bygg- och testverktyg, inte deklarerade runtimeverktyg.

Se [status](STATUS.md), [projekt](PROJECT.md) och [migrationsplan](docs/development-plan.md). Strukturell verifiering är inte funktionell hostparitet.
