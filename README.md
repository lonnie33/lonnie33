# Lonnie Bradford

I focus on software that behaves correctly, communicates intent, and holds up
beyond the happy path. Clear contracts, reproducible examples, and useful tests
make engineering decisions easier to inspect.

## Selected projects

### [Resilient JSON Client](https://github.com/lonnie33/resilient-json-client)

A dependency-free JSON GET client with bounded retries, per-attempt timeouts,
caller cancellation, and support for server-directed retry delays.

- Explicit policies for transport failures, HTTP errors, and malformed JSON.
- Tests for cancellation, retry budgets, and timeouts during body decoding.
- A local HTTP demo that recovers after two temporary failures.

[Read the design and run the demo](https://github.com/lonnie33/resilient-json-client#readme)

### [Engineering Review Casebook](https://github.com/lonnie33/engineering-review-casebook)

Executable reviews of pagination, money arithmetic, and bounded concurrency.
Each case connects a requirement to a defect, a correction, and regression tests.

- Concrete counterexamples rather than unsupported severity claims.
- Written reviews that explain assumptions, impact, and remaining boundaries.
- Reference implementations and a practical review guide.

[Explore the cases](https://github.com/lonnie33/engineering-review-casebook#case-index)
| [Read the review guide](https://github.com/lonnie33/engineering-review-casebook/blob/main/REVIEW_GUIDE.md)

## Engineering approach

- Make requirements and failure behavior explicit before choosing a solution.
- Check edge cases, resource limits, cancellation, and data representation.
- Prefer focused regression tests and explanations someone else can reproduce.
- Document tradeoffs and the limits of an implementation.

## Web development references

Selected forks for inspecting browser behavior, application patterns, and
component design:

- [MDN examples](https://github.com/lonnie33/learning-area) — HTML, CSS, and JavaScript.
- [Next.js Learn](https://github.com/lonnie33/next-learn) — application structure, data access, and authentication.
- [shadcn/ui](https://github.com/lonnie33/shadcn-ui) — component APIs, accessibility, and UI composition.

The reference forks preserve their original authorship, upstream links, and licenses.
