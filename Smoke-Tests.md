## Smoke Testing

For every release of the Food Forest application, a smoke test is performed to verify that the application starts correctly and that core functionality is available.

Smoke tests are executed **before a pull request is accepted and merged into the develop branch**, ensuring that unstable or broken code is not introduced into the main codebase.

---

### Smoke Test Scope
- Backend services
- API Gateway
- Frontend application

---

### Smoke Test Checklist
- Backend services start without runtime errors
- API Gateway responds to requests
- Frontend starts successfully
- Login page loads
- Plants and Events pages load data from the backend
- User is able to register to an event and click their plants

---

### Result
Smoke tests are performed successfully before pull requests are merged.  
Only pull requests that pass the smoke test are accepted.

Detailed installation steps and manual verification instructions are documented in the frontend and backend README files.
