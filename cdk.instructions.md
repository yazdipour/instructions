---
applyTo: "**/*.ts,**/*.tsx"
---
# AWS CDK TypeScript Project Guidelines

## Project Structure Guidelines
- Organize code by **domain/use-case**, not by resource type
- Use `lib/domains/<domain>/` for domain-specific stacks, constructs, and Lambdas
- Use `lib/shared/` for reusable constructs and utilities
- Keep `bin/` for CDK app entrypoints
- Keep `test/` for unit, integration, and e2e tests
- Keep `tools/` for scripts (diagram generation, CI helpers)
- Keep `docs/` for architecture diagrams and documentation

### Example folder layout
```

infra/
├── bin/
│   └── app.ts
├── lib/
│   ├── domains/
│   │   ├── order/
│   │   │   ├── order-stack.ts
│   │   │   ├── order-construct.ts
│   │   │   └── lambda/
│   │   └── user/
│   ├── shared/
│   │   └── constructs/
│   │       └── lambda-construct.ts
├── test/
├── tools/
│   └── generate-diagram.ts
└── docs/

```

---

## Stacks and Constructs
- **Stack**: deployment unit, maps 1:1 to a CloudFormation template  
- **Construct**: reusable logical component; may be used in multiple stacks  
- Domain-specific stacks instantiate **domain constructs**  
- Use `.addDependency()` to manage cross-stack dependencies  
- Pass references between stacks instead of hardcoding ARNs or endpoints

---

## Lambda Guidelines
- Use `shared/constructs/lambda-construct.ts` to encapsulate shared Lambda boilerplate  
- Always define runtime, handler, memory, timeout, environment variables in one place  
- Keep Lambda code inside `lib/domains/<domain>/lambda/`  
- Grant permissions explicitly and avoid hardcoding ARNs
- Prefer environment variables over hardcoded values for endpoints, queue URLs, and table names

---

## Environment and Configuration
- Use context (`cdk.json`) or parameterized props for configuration
- Do **not** hardcode AWS account or region
- Keep secrets in AWS Secrets Manager or SSM Parameter Store

---

## Testing Guidelines
### Unit Tests (CDK Assertions)
- Use `@aws-cdk/assertions` with Jest
- Fast, local, do not deploy resources
- Place in `__tests__` folder next to stack/construct or in `test/unit/`

### Integration Tests
- Test against deployed infrastructure (AWS or LocalStack)
- Verify runtime behavior: Lambda execution, SQS messages, DB access
- Place in `test/integration/`

### E2E Tests
- Test full domain workflow
- Place in `test/e2e/`
- Trigger via API endpoints, Lambda orchestration, or event flows

---

## Diagram Guidelines
- Keep diagram generation **separate from CDK app** (in `tools/generate-diagram.ts`)
- Use `@awslabs/diagram-as-code` for automatic PNG or draw.io output
- Optionally include diagram job in CI/CD pipeline as isolated step
- Store output in `docs/` and upload as pipeline artifacts

---

## CI/CD Guidelines
- Keep diagram generation isolated from synth/deploy jobs
- Use reusable GitLab CI template for diagram generation across projects
- Avoid injecting sensitive AWS credentials in diagram job
- Run unit/integration/e2e tests in separate stages