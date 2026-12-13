---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The vendor's WSDL and its documentation.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Java, Maven, JAX-WS. Yield Planet's WSDL compiled into a JAR of generated XML objects.

**Verify with:**
- Maven build of the module (`mvn clean verify`)

**Constraints for this repository:**
- There is no hand-written code in this module: everything comes from the WSDL. A change means a WSDL update or a change to the JAX-WS generation settings in `pom.xml`, not an edit to generated classes.
- Compiled against Jakarta EE dependencies: do not reintroduce `javax.*`.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
