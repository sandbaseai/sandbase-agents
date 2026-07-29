# Contributing Agent Services

Thank you for contributing to SandBase Agents.

Every contribution must be delivered as a complete Agent Service package under:

```text
services/<service-id>/
```

## Required Structure

```text
services/<service-id>/
  manifest.json
  README.md
  skills/
    README.md
    <skill-id>/
      skill.md
  prompts/
    system.md
  functions/
    run.schema.json
  examples/
    input.example.json
    output.example.json
    report.example.md
  tests/
    test_cases.json
```

## Naming Rules

- Use lowercase kebab-case IDs.
- Service IDs should be stable, for example `company-research`.
- Skill IDs should describe when the service is used, for example `company-research` or `competitor-analysis`.

## Pull Request Checklist

- [ ] `manifest.json` is valid JSON.
- [ ] `manifest.json` matches `schemas/agent-service.schema.json`.
- [ ] `skills/` contains at least one skill folder.
- [ ] `prompts/system.md` is scoped and output-schema aware.
- [ ] `functions/run.schema.json` defines input and output schemas.
- [ ] `examples/input.example.json` is realistic.
- [ ] `examples/output.example.json` matches the output schema.
- [ ] `tests/test_cases.json` covers the happy path and at least one failure case.
- [ ] The service avoids private personal data, spam, scraping private content, and unsafe use cases.

## What Not To Submit

- A single prompt without schema.
- A tool without examples.
- A service that requires private cookies or unauthorized credentials.
- A service designed for harassment, spam, personal monitoring, or illegal data collection.

