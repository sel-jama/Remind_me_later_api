# Remind Me Later API

> Node.js · Express · SQLite

A small REST API for saving a reminder with a date, time, message, and preferred delivery method. It records the preference in SQLite. Sending SMS or email is outside the scope of this API.

![Saving a reminder. Validate the request, insert a row, then return its identifier.](docs/project-diagram.svg)

## Start the API

From the repository root, run the following with Node.js and npm installed.

~~~bash
npm ci
npm start
~~~

The default port is `3000` and can be overridden with `PORT`. The server initializes `reminders.db` in the working directory.

## Create a reminder

`POST /api/reminders` accepts a JSON body.

| Field | Example | Validation |
| --- | --- | --- |
| `date` | `"2027-01-15"` | Required |
| `time` | `"09:30"` | Required |
| `message` | `"Send the application"` | Required |
| `method` | `"email"` | Required. Accepts `email` or `sms` |

~~~bash
curl -X POST http://localhost:3000/api/reminders \
  -H 'Content-Type: application/json' \
  -d '{"date":"2027-01-15","time":"09:30","message":"Send the application","method":"email"}'
~~~

A successful request returns `201 Created` with `success`, `reminderId`, and `message`. Invalid input returns `400` and a storage failure returns `500`. Date and time are stored as provided. The route and database schema live in [`server.js`](server.js).
