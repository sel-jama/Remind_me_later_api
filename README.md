# Remind Me Later API

[Request, validation, and persistence](#request-validation-and-persistence) · [Stack and repository layout](#stack-and-repository-layout) · [Boundary behavior](#boundary-behavior)

### `POST /api/reminders`

Save a reminder and return its database ID. The service records the requested delivery method. Notification delivery is outside its scope.

~~~sh
curl -i http://localhost:3000/api/reminders \
  -H 'Content-Type: application/json' \
  -d '{"date":"2027-01-15","time":"09:30","message":"Send the application","method":"email"}'
~~~

**Example response** · `201 Created`

~~~json
{
  "success": true,
  "reminderId": 1,
  "message": "Reminder successfully saved!"
}
~~~

The ID is assigned by SQLite. All four fields are required. The date and time are stored as supplied, and `method` accepts `email` or `sms`.

| Status | Meaning |
| --- | --- |
| `201` | Reminder saved |
| `400` | A required field is missing or the method is invalid |
| `500` | The server encountered an error |

**Run locally** with Node.js and npm. Run `npm ci`, then `npm start`. The default port is `3000`, configurable through `PORT`. The server creates `reminders.db` in its working directory. [Route and schema](server.js)

## Request, validation, and persistence

~~~mermaid
flowchart TD
    J["JSON request body"] --> V{"Required fields and method"}
    V -->|"Invalid"| E["400 response"]
    V -->|"Valid"| Q["Parameterized SQLite insert"]
    Q -->|"Stored"| S["201 and last inserted ID"]
    Q -->|"Failure"| F["500 response"]
~~~

Express parses JSON through `body-parser` before the route runs. Required-field validation uses truthiness, then the delivery method is checked against a two-value allowlist. SQLite’s table definition also constrains `method` to `sms` or `email`.

The SQL statement binds values through placeholders. The callback’s `lastID` becomes `reminderId` in the response. The database initializes on startup using `CREATE TABLE IF NOT EXISTS`, so restarting reuses the file and table. `created_at` receives its database timestamp by default.

## Stack and repository layout

| File | Responsibility |
| --- | --- |
| [server.js](server.js) | Express app, validation, database initialization, route, shutdown |
| [package.json](package.json) | Start/development scripts and dependencies |
| [package-lock.json](package-lock.json) | Locked npm dependency graph |

Dependencies are Express 4, body-parser, and sqlite3. Nodemon is a development dependency used by `npm run dev`. SQLite’s native binding needs a compatible Node runtime and may require native build tools when a suitable prebuilt binary is unavailable.

## Boundary behavior

The service stores date and time as supplied text. It does not validate their calendar meaning or schedule a delivery job. Missing fields and invalid methods yield `400`, a database insertion error yields `500`, and malformed JSON reaches the application error middleware. There are no reminder-listing or delivery endpoints in this server.

After creating a reminder, send a request with `method: "push"` to exercise rejection. Restarting should retain existing rows in `reminders.db`. On `SIGINT`, the process closes the database and exits.
