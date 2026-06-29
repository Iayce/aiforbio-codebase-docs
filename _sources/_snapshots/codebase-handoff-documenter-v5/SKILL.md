---
name: Codebase Handoff Documenter v5
description: >
  Automatically generate comprehensive codebase documentation for handoff, onboarding, and knowledge preservation.
  Creates architecture diagrams, ADRs, design documentation, and "story behind the code" narratives.
  Supports codebase documentation, technical handoff, team onboarding, architecture documentation, ADRs (Architecture Decision Records),
  design patterns, technical debt tracking, workaround explanations, and multi-format outputs (PDF, HTML, interactive documentation sites, IDE-compatible JSON).
  Analyzes 40+ programming languages via Tree-sitter including Python, JavaScript, TypeScript, Go, Rust, Java, C++, C#, Ruby, PHP,
  Kotlin, Swift, Objective-C, Scala, Clojure, Haskell, Elixir, Erlang, R, MATLAB, Lua, Perl, Shell, CSS, SCSS, SQL, GraphQL, Protobuf,
  and more. Perfect for distributed teams, knowledge transfer, regulatory compliance documentation, and preserving institutional memory.
---

# Codebase Handoff Documenter v5

## Core Philosophy

Five guiding principles shape every decision:

1. **Verify before stating** — Never assert facts about code without evidence. Tag confidence levels.
2. **Capture the invisible** — Document intent, trade-offs, and assumptions that code alone cannot express.
3. **Express uncertainty** — Unclear passages get marked MEDIUM/LOW/UNKNOWN, never hidden.
4. **Serve multiple audiences** — Architects read differently than junior developers. Produce narrative + specification + quick-reference.
5. **Output multiple formats** — Markdown for humans. JSON for IDEs. HTML for sharing. PDF for archives.

## Confidence Level System

Every fact gets a confidence tag. This prevents confident-sounding lies:

| Level | Pattern | Example |
|-------|---------|---------|
| VERIFIED | Code is present + tests confirm behavior | "Function returns User object after validation" |
| HIGH | Code + documentation + consistent naming | "Service uses dependency injection for testability" |
| MEDIUM | Code visible but intent inferred | "This cache likely prevents repeated DB queries" |
| LOW | Inferred from patterns + incomplete evidence | "Possible distributed tracing integration" |
| UNKNOWN | Cannot determine from code | "Reason for this complex branching logic" |
| WEB_RESEARCH | From external sources (Stack Overflow, GitHub issues, docs) | "This library version fixed memory leak X" |

## Execution Flow with Sub-Agent Routing

The 6-phase pipeline. Each phase specifies model, reference files, and structured output:

### Phase 1: Codebase Analysis
- **Model:** Haiku (cost, speed for scanning)
- **Agents:** One per major module, run in parallel
- **Load:** `code-patterns.md`, `language-patterns.md` (language-specific parsing rules)
- **Input:** Source files (code only, no executables)
- **Output:** Structured JSON: `{module, functions[], classes[], dependencies[], confidence_tags[], file_hash}`
- **Duration:** ~2-5 min for typical 10K LOC codebase

### Phase 2: Evidence Gathering
- **Model:** Haiku for tests/git signals, Sonnet for web research
- **Agents:** Parallel sub-agents:
  - Test analyzer (Haiku): parses test files, returns `{test_coverage, contract_signals, edge_cases}`
  - Git historian (Haiku): commit messages, blame, PR diffs — returns `{changeHistory[], rationale[], authors[]}`
  - Web researcher (Sonnet, if enabled): GitHub issues, Stack Overflow — returns `{external_context, known_issues, alternatives}`
- **Load:** `evidence-patterns.md` (how to read test assertions)
- **Output:** Merged JSON: `{coverage_map, behavioral_contracts, known_issues, external_citations}`
- **Duration:** ~3-10 min depending on repo size

### Phase 3: Domain & Categorization (Main Agent)
- **Model:** Sonnet (reasoning + taxonomy matching)
- **Agent:** Single instance (requires global context)
- **Load:** `domain-modes/detection.md` (fintech vs. healthcare vs. enterprise heuristics)
- **Input:** Output from Phases 1 & 2 + user input (from human-in-the-loop)
- **Output:** JSON: `{domain, modules_tagged[], priority_sections[], critical_gaps[], documentation_plan}`
- **Decision:** Is this fintech (strict compliance rules)? Healthcare (HIPAA)? Enterprise? Agnostic default?
- **Duration:** ~1-2 min (mostly I/O merging)

### Phase 4: Documentation Generation
- **Model:** Sonnet (fluent narrative writing)
- **Agents:** Parallel sub-agents, one per section type:
  - Architecture narrative (Sonnet): loads `cognitive-patterns.md` + `templates/architecture.md`
  - API reference (Haiku, speed-optimized): loads `templates/api-reference.md`
  - Technical debt (Sonnet): loads `references/technical-debt.md`
  - Workflow diagrams (Haiku): loads `templates/workflow.md`
- **Output:** Markdown sections + structured JSON metadata for each section
- **Duration:** ~5-10 min

### Phase 5: Verification & Consistency
- **Model:** Opus (reasoning, cross-referencing)
- **Agent:** Single instance
- **Load:** `accuracy-verification.md`, `completeness-checklists.md`
- **Input:** All documentation from Phase 4 + original code
- **Process:** Fact-check every claim. Detect contradictions. Validate confidence tags.
- **Output:** JSON: `{verified_sections[], conflict_flags[], missing_pieces[], final_confidence_scores}`
- **Duration:** ~5-15 min (thorough verification)

### Phase 6: Output Assembly
- **Model:** Main agent (no sub-agent needed)
- **Input:** Verified documentation from Phase 5
- **Output:** Multi-format assembly:
  - Markdown (human readable)
  - HTML (web shareable)
  - PDF (printable archive)
  - IDE JSON (IDE integration)
  - Interactive site (optional, with navigation)
- **Duration:** ~2-5 min

## Domain Detection

Weighted scoring system identifies domain-specific rules. Full rules in `domain-modes/detection.md`.

**Domains:**
- **Fintech (Indian-focused):** Detects payment processing, GST, NEFT/RTGS, tax compliance. Raises compliance documentation requirements.
- **Healthcare:** Detects PHI/PII patterns, HIPAA keywords. Mandates security sections.
- **Enterprise:** Detects LDAP/SAML, audit logs, multi-tenancy. Adds governance docs.
- **Agnostic:** Default. Focus on architecture + trade-offs.

Scoring triggers on keywords, patterns, file names, and configuration. See `domain-modes/detection.md` for full heuristics.

## Human-in-the-Loop Pause

After Phase 3 (before generation), skill pauses to present:

1. **Codebase Summary:** What we found (modules, architecture style, confidence gaps)
2. **Critical Questions:** What's missing or uncertain? User can provide context.
3. **Documentation Plan:** Proposed sections, format, audience, and domain-specific rules
4. **User Choices:** Answer questions, adjust plan, or skip to generation

This prevents garbage-in-garbage-out and lets the human steer.

## Reference File Routing

| When You Need | Read This File | Why |
|---|---|---|
| Language-specific parsing | `language-patterns.md` | Contains tokenization, syntax trees, keyword heuristics |
| Code pattern recognition | `code-patterns.md` | Defines architectural patterns, anti-patterns, idioms |
| Test signal interpretation | `evidence-patterns.md` | Shows how to read test assertions for contracts |
| Domain classification | `domain-modes/detection.md` | Heuristics for fintech, healthcare, enterprise |
| Cognitive architectures | `cognitive-patterns.md` | How to explain complex flows to non-experts |
| Documentation templates | `templates/[type].md` | Pre-structured sections for consistency |
| Fact verification | `accuracy-verification.md` | Checklist for validating claims against code |
| Completeness checks | `completeness-checklists.md` | Ensures no critical sections are skipped |

## Anti-Patterns to Avoid

Never do these (they cause bad handoffs):

1. State confidence without evidence (e.g., "This is definitely a race condition")
2. Assume intent from code shape alone (ask tests + comments first)
3. Copy-paste code into docs without context (explain why it matters)
4. Generate docs for unknown domains without domain detection
5. Skip the human pause and auto-generate docs for domains with compliance rules
6. Mix multiple confidence levels in a single claim (tag each piece separately)
7. Ignore git history (commit messages often contain intent)
8. Document only the happy path (edge cases and error handling are critical)

## Quality Criteria Checklist

Documentation is handoff-ready when:

### Accuracy
- Every code claim is tagged with confidence level
- Verified claims have evidence (line numbers, test names)
- Uncertain claims marked MEDIUM/LOW/UNKNOWN

### Completeness
- All public APIs documented
- Architecture decisions explained (why this pattern, not that one)
- Known technical debt listed with context
- Edge cases and error paths covered

### Usefulness
- Written for the stated audience (architect vs. junior dev)
- Multiple formats provided (narrative + reference + visual)
- "Why" questions answered, not just "what"

### Handoff-Ready
- New developer can understand system in 2-4 hours
- Common workarounds explained (not just ignored)
- Critical assumptions surfaced (language choice, version pins, external dependencies)
- Domain-specific rules applied (compliance, security, performance)
