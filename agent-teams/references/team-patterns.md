# Agent Team Patterns

Complete spawn prompts for common team compositions. Copy and adapt these.

## Pattern 1: Parallel Code Review

Three reviewers examine the same PR/changeset from different angles simultaneously.

```
Create an agent team to review the changes in [branch/PR]. Spawn 3 teammates:

- Security Reviewer: Focus on authentication, authorization, input validation,
  secrets exposure, and OWASP Top 10 vulnerabilities. Check all files touching
  auth, API routes, and user input. Rate findings as Critical/High/Medium/Low.

- Performance Reviewer: Focus on N+1 queries, unnecessary re-renders, bundle
  size impact, memory leaks, and expensive computations. Check database queries,
  React components, and API response sizes.

- Test Coverage Reviewer: Identify untested code paths, missing edge cases,
  and integration test gaps. Check that new features have corresponding tests
  and that error paths are covered.

Have each reviewer produce a markdown report with findings. When all are done,
synthesize into a unified review with priority-ordered action items.
```

## Pattern 2: Competing Hypotheses (Debugging)

Multiple teammates investigate different theories about a bug in parallel.

```
[Bug description: what's happening, what's expected, any error messages]

Spawn 4 agent teammates to investigate different hypotheses:

- Hypothesis 1: [e.g., "The issue is in the auth middleware — token validation
  may be failing silently"]
- Hypothesis 2: [e.g., "Race condition in the WebSocket reconnection logic"]
- Hypothesis 3: [e.g., "Database connection pool exhaustion under load"]
- Hypothesis 4: [e.g., "Frontend state management losing sync after navigation"]

Have them talk to each other to try to disprove each other's theories, like
a scientific debate. Each should provide evidence for AND against their
hypothesis. Update findings when consensus emerges.
```

## Pattern 3: Feature Implementation (Cross-Layer)

Each teammate owns a different layer of a feature, working in parallel.

```
Create an agent team to implement [feature description]. Spawn 4 teammates:

- Backend Engineer: Implement the API layer at [path]. Create the tRPC
  router/procedures, database queries, and validation logic. Do NOT touch
  frontend files.

- Frontend Engineer: Implement the UI components at [path]. Create React
  components, hooks, and state management. Use the API types from the backend
  but do NOT modify backend files.

- Test Engineer: Write tests for both backend and frontend. Unit tests for
  business logic, integration tests for API endpoints, component tests for UI.
  Put tests in [test path].

- Schema/Migration Engineer: Create the database migration and schema changes
  at [path]. Update the Drizzle schema, create the migration file, and verify
  it runs cleanly.

Require plan approval before anyone starts implementing. Only approve plans
that don't conflict with other teammates' file ownership.
```

## Pattern 4: Research and Architecture

Explore a technical decision from multiple angles before committing.

```
We need to decide [technical decision, e.g., "how to implement real-time
updates"]. Create an agent team to research this from different angles:

- Approach A Advocate: Research and argue for [e.g., "WebSockets with Socket.io"].
  Find examples in our codebase, estimate implementation effort, identify risks.

- Approach B Advocate: Research and argue for [e.g., "Server-Sent Events"].
  Same analysis from this perspective.

- Approach C Advocate: Research and argue for [e.g., "Polling with React Query"].
  Same analysis from this perspective.

- Devil's Advocate: Challenge all three approaches. Find edge cases, scaling
  concerns, maintenance burden, and team expertise gaps. Try to break each
  proposal.

Have them debate with each other. After discussion, produce a recommendation
with a comparison table (effort, scalability, complexity, team fit) and a
clear winner with reasoning.
```

## Pattern 5: Codebase Exploration (Onboarding)

Map an unfamiliar codebase quickly by dividing the exploration.

```
Create an agent team to map and document [codebase/module]. Spawn 3 teammates:

- Structure Explorer: Map the directory structure, key files, entry points,
  and build configuration. Document the project's architecture at a high level.

- Dependency Tracer: Trace the dependency graph — internal packages, external
  libraries, data flow between modules. Document how components connect.

- Pattern Documenter: Identify coding patterns, conventions, and idioms used
  in the codebase. Document naming conventions, error handling patterns, state
  management approach, and testing patterns.

Each should produce a focused markdown document. When done, synthesize into
a single onboarding guide.
```

## Pattern 6: Migration / Refactor

Parallelize a large migration across independent modules.

```
Create an agent team to [migrate/refactor description, e.g., "migrate from
Express to Hono"]. Spawn teammates, one per module:

- Module A Owner: Migrate [path/to/module-a]. Update imports, adapt middleware,
  verify tests pass. Do NOT touch other modules.

- Module B Owner: Migrate [path/to/module-b]. Same approach.

- Module C Owner: Migrate [path/to/module-c]. Same approach.

- Integration Tester: After each module is done, run the full test suite and
  report any cross-module breakage. Don't fix — report to the module owner.

Each module owner should commit their changes separately. The integration
tester reports after each commit.
```

## Pattern 7: Documentation Sprint

Generate comprehensive docs by splitting across domains.

```
Create an agent team to document [project/feature]. Spawn 4 teammates:

- API Documenter: Document all API endpoints at [path]. Include request/response
  schemas, auth requirements, error codes, and curl examples.

- Architecture Documenter: Create architecture diagrams (as mermaid) and
  document the system design, data flow, and deployment topology.

- User Guide Writer: Write end-user documentation for [feature]. Include
  step-by-step instructions, screenshots descriptions, and FAQ.

- Developer Guide Writer: Write developer setup instructions, contribution
  guidelines, testing procedures, and debugging tips.

Each produces a focused document. Synthesize into a documentation index.
```

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails | Do This Instead |
|-------------|-------------|----------------|
| All teammates edit the same file | Overwrites and conflicts | Assign distinct file ownership |
| Sequential tasks split into teammates | Coordination overhead exceeds benefit | Use a single session |
| Too many teammates (8+) | Diminishing returns, high token cost | Start with 3-5 |
| Vague spawn prompts | Teammates don't know what to do | Include file paths and deliverables |
| No plan approval for risky changes | Teammates make conflicting decisions | Require plan approval |
| Letting team run unattended too long | Wasted effort if approach is wrong | Check in periodically |
| Teammates without distinct roles | Work overlap and duplication | Give each a unique focus area |
