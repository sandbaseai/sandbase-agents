# SandBase Agent Service Delivery Spec

This document defines what a third-party developer must deliver.

## What Is an Agent Service?

An Agent Service is a reusable atomic capability for AI agents and FDE delivery workflows.

It can be:

- API wrapper
- model capability
- connector
- MCP server wrapper
- skill
- sandbox task
- browser automation
- research workflow
- agent workflow template

## Required Files

Each service must include:

```text
manifest.json
README.md
skills/README.md
skills/<skill-id>/skill.md
prompts/system.md
functions/run.schema.json
examples/input.example.json
examples/output.example.json
examples/report.example.md
tests/test_cases.json
```

## Manifest

`manifest.json` is the system entrypoint. It must be valid JSON and match `schemas/agent-service.schema.json`.

It tells SandBase:

- what the service is
- when to use it
- how to run it
- what auth it needs
- where input/output schemas are
- what artifacts it produces
- how it should appear in Store

## Skills

`skills/` contains one or more skill definitions.

Each skill tells an Agent when and how this service should be used. A single Agent Service can expose multiple skills when it supports multiple usage modes.

Example:

```text
skills/
  README.md
  company-research/
    skill.md
  competitor-analysis/
    skill.md
```

Each `skill.md` must include:

- best use cases
- do-not-use cases
- typical input
- expected output
- safety boundaries

## System Prompt

`prompts/system.md` defines how the service behaves at runtime.

It should be strict, scoped, and output-schema aware.

## Function Schema

`functions/run.schema.json` defines:

- input schema
- output schema
- artifact schema
- error schema

The output must support both:

- structured JSON for systems
- Markdown report for humans

## Examples

Examples must be realistic and small enough to inspect manually.

## Tests

Test cases should define required output fields, minimum source count, and known failure cases.

## Acceptance Checklist

A service is accepted only if:

- manifest parses
- input/output schema is valid
- each skill explains when to use it
- system prompt is scoped
- examples are complete
- tests cover happy path and failure path
- output includes JSON and Markdown when relevant
