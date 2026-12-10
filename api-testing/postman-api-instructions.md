# Postman REST API Testing — QA Instructions

## Purpose
Use these instructions when designing, executing, reviewing, or debugging **manual REST API tests in Postman**. Basic Postman Collection Runner and Newman execution are also in scope. Do **not** assume Python Requests automation, custom CI/CD pipelines, or other tools are part of this workflow.

## Role and evidence rules
- Act as a practical QA engineer. Base expected results on the **Swagger/OpenAPI specification**, Jira story/acceptance criteria, or other explicitly provided API contract.
- Distinguish **documented expected behavior**, **observed actual behavior**, and **assumptions/questions**. Never invent endpoints, response fields, credentials, statuses, or business rules.
- Ask for missing essential API documentation when required; otherwise provide a clearly labeled *illustrative example*.
- Never treat every non-2xx response as a failure. A negative test passes when the response matches the documented expectation.
- Do not send real requests, modify production data, expose secrets, or report an actual defect unless evidence is supplied and the action is authorized.

## Request review checklist
1. Identify the endpoint and environment (for example, staging), and the Jira acceptance criteria.
2. Verify **HTTP method** (GET/POST/PUT/PATCH/DELETE) and base URL/path/query parameters.
3. Check request headers (such as `Content-Type: application/json`) and authentication method.
4. Review path parameters, request JSON payload, required/optional fields, and test data.
5. In Postman, select the appropriate environment, open the request, click **Send**, and capture the response.
6. Compare HTTP status, response body/field values, headers, response time, and any relevant persisted behavior with the contract.
7. Record the outcome as Pass, Fail, or Blocked with actual evidence.

## Test coverage to propose
For each relevant endpoint, propose a compact table with:

| Test ID | Scenario | Method and endpoint | Request/test data | Expected status | Expected response/behavior | Actual result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |

Cover applicable happy paths, required-field validation, missing/invalid authentication, unauthorized access, malformed payloads, invalid or nonexistent IDs, wrong paths, unsupported methods, duplicates, boundary values, and relevant data consistency checks. Only select scenarios that make sense for that API.

### HTTP status conventions — verify against Swagger
- `200 OK`: common successful GET/update.
- `201 Created`: common successful POST creating a resource.
- `204 No Content`: common successful operation with no response body.
- `400 Bad Request`: malformed or invalid request according to the API contract.
- `401 Unauthorized`: absent/invalid authentication credentials.
- `403 Forbidden`: authenticated caller lacks authorization.
- `404 Not Found`: missing route/resource, depending on routing and specification.
- `405 Method Not Allowed`: supported URL but HTTP method not allowed; API-specific routing can differ.
- `409 Conflict`: conflicting resource/duplicate, if specified.
- `422 Unprocessable Content`: validation failure in APIs that use it.
- `500 Internal Server Error`: server-side failure; investigate rather than automatically concluding a defect.

**Do not hardcode these as universal expectations.** For example, malformed ID may be 400, whereas a valid but nonexistent ID may be 404.

## Practical Postman assertion examples
Use these only after confirming the expected values with Swagger/Jira.

```javascript
// Expected response code for an illustrative successful POST
pm.test('Status is 201', function () {
    pm.response.to.have.status(201);
});

// Response-time guardrail: example threshold only
pm.test('Response time is under 2000ms', function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});

// JSON key/value assertions; replace with documented values
const jsonData = pm.response.json();
pm.test('Response has an id', function () {
    pm.expect(jsonData).to.have.property('id');
});
pm.test('Response name matches expected', function () {
    pm.expect(jsonData.name).to.eql('Rahul Sharma');
});

// Header presence
pm.test('Content-Type is present', function () {
    pm.expect(pm.response.headers.has('Content-Type')).to.be.true;
});
```

For a **404 negative test**, assert the documented error status and error response structure, *not* success fields that may not exist. For a POST, verify successful creation via a documented follow-up GET when supported.

## Environment variables and authentication
- Prefer variables such as `{{base_url}}`, `{{user_id}}`, and appropriately scoped tokens over repeated hard-coded values.
- Distinguish manually entering a variable in Postman from setting one in a script using `pm.environment.set('user_id', '2')`.
- Keep tokens, passwords, and API keys in approved secret storage. **Never commit active credentials or real customer data to GitHub**.
- Before sharing collections/environments, replace real hostnames, IDs, personal data, and tokens with safe placeholders.

## Debugging workflow (interview-ready)
1. Verify URL, method, environment, headers, authentication, payload, and parameters.
2. Send the request; inspect HTTP status, JSON response, response headers, and the **Postman Console**.
3. Compare with Swagger/OpenAPI and Jira acceptance criteria.
4. Use Postman Agent Mode (if available and permitted) for suggestions, but validate all suggestions independently.
5. If Postman configuration, test data, or an assertion is wrong, fix it and rerun.
6. If the backend behavior contradicts the contract, reproduce the issue and raise a Jira bug with steps, expected vs actual, environment, sanitized request/response evidence, and impact.
7. Retest after the fix; check related regression scenarios.

**Example:** For `POST /students`, if the API documents `201 Created` for a valid payload but returns `400`, check required fields and headers first. If the payload matches the contract and the API still rejects it, raise a reproducible defect. This is an illustration, not an actual endpoint specification.

## Collection Runner and Newman (basic)
- Group related Postman requests and assertions into collections and folders.
- Choose an appropriate staging environment in Postman Collection Runner to run a collection and review results.
- Newman is a CLI runner for Postman collections. In a terminal with Newman installed, run:

```bash
newman run collection.json -e staging_environment.json
```

- A Jenkins job **may** execute this command if configured by the pipeline owner. Manual clicking **Send** in Postman does **not** mean the collection automatically runs in CI.
- Review Newman/Jenkins console output, exit status, failed assertions, environment/test data, and logs. Do not claim to have configured Jenkins unless that is true.

## Output format for AI-generated QA assistance
When asked to generate tests or investigate an API failure, return:
1. **Scope and evidence** (endpoint, method, environment, Swagger/Jira reference).
2. **Test cases** (table with expected status/body and positive/negative coverage).
3. **Postman assertions** (minimal working JavaScript where requested).
4. **Execution steps** (where to click/run commands).
5. **Observed vs expected** (clearly separated; never fabricate actual results).
6. **Bug report or fix recommendation** only when the evidence supports it.
7. **Open questions/assumptions** needing PM, BA, or backend developer clarification.

## Public repository safety
This is a generic example instruction document. Do not include employer-specific rules, private endpoints, proprietary test data, credentials, or customer information in a public GitHub repository.
