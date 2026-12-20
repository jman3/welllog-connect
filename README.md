# welllog-connect

The consent page for the WellLog connector (a remote MCP server used from the Claude apps).
Supabase Auth's OAuth 2.1 server sends the browser here with an `authorization_id`; after signing in, the user approves or denies.

- `/oauth/consent/` for the personal project, `/dev/oauth/consent/` for the test project.
- Only the projects' public (publishable) keys are in the page. No records, passwords or secrets.
- Source of truth: `supabase/consent/index.html` in the private app repository. Do not edit here.
