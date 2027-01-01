# Contributing

Contributions are welcome. Good early contributions include:

- Adding a prompt or analysis rule
- Reporting false positives and missed issues
- Adding screenshot fixtures and expected findings
- Improving report schemas and exports
- Improving documentation and examples
- Adding accessibility, responsive-design, or visual-consistency tests

## Development principles

- Keep deterministic checks separate from AI reasoning.
- Add a confidence level to AI-assisted findings.
- Include a clear explanation and remediation suggestion.
- Do not present screenshot findings as WCAG certification.
- Keep provider-specific code behind the shared AI-provider interface.
- Add tests for every analysis rule or prompt behavior that can be automated.
- Use representative, permission-cleared screenshot fixtures.

## Pull requests

Before submitting a pull request:

1. Describe the analysis category or tool affected.
2. Explain what behavior changed.
3. Include tests or a reproducible fixture.
4. Document false-positive risks and remaining limitations.
5. Update relevant examples or documentation.
