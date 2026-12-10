# Remind Me Later API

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
