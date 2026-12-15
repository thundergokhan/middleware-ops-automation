# IBM Workload Scheduler integration

The two IBM Workload Scheduler servers are outside this project's administrative scope. This repository does not modify or configure them.

## Possible integration patterns

1. TWS triggers an approved AAP API endpoint.
2. An authorized job execution host calls an approved AAP API.
3. AAP executes a Job Template after an approved external trigger.
4. A permitted execution host invokes a controlled automation entry point.

Each pattern requires validation of:

- Permissions and ownership
- Network connectivity
- Authentication and authorization
- TLS and certificate handling
- Credential storage
- Audit trail
- Failure, retry, and timeout behavior
- Support dependencies

## Open questions

- Which IBM Workload Scheduler version and API capabilities are available?
- Is an approved AAP API integration already available?
- Which execution host is authorized to call AAP?
- Which job types and trigger mechanisms are permitted?
- Who owns scheduling, failure handling, and operational support?

Do not implement a TWS integration until these questions are answered by the responsible teams.
