POST (create an event)
```
curl --location --request POST 'http://localhost:3000/api/v0/events' \
--header 'Content-Type: application/json' \
--header 'Cookie: oxdid=6a814ffb-d650-4ad7-89e8-bc13ecfd3e35' \
--data-raw '{
  "events": [
    {
       "data" : {
        "app": "green cows",
        "target": "study_guides",
        "context": "bookuuid",
        "flavor": "full-screen-v2",
        "medium": "in-app",
        "client_clock_occurred_at": "2020-10-06T18:14:22Z",
        "client_clock_sent_at": "2020-10-06T18:24:22Z",
        "type": "org.openstax.ec.nudged_v1",
        "session_uuid": "some uuid",
        "session_order": 1
       }
    }
  ]
}'
```