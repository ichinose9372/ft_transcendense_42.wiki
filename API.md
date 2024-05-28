# /
* FrontEndを返す

# /getAchievements
`/getAchievements?participant-name=tanaka`
->
`<div>...</div>`

# /submitTournament
```
curl -X POST http://example.com/your-endpoint \
-H "Content-Type: application/json" \
-d '{
    "tournament": {
        "name": "Tournament Name",
        "tournamentId": 834728947312390814904
    },
    "matches": [
        {
            "matchId": 443248097712,
            "finishedTimestamp": "2022-01-01T12:00:00Z",
            "parentMatchId": 543532115,
            "tournamentId": 834728947312390814904
        },
        {
            "matchId": 34343411135,
            "finishedTimestamp": "2022-01-01T12:00:00Z",
            "parentMatchId": 543532115,
            "tournamentId": 834728947312390814904
        },
        {
            "matchId": 543532115,
            "finishedTimestamp": "2022-01-01T12:00:00Z",
            "parentMatchId": "",
            "tournamentId": 834728947312390814904
        }
    ],
    "scores": [
        {
            "matchId": 443248097712,
            "score": 3,
            "participantName": "Yosuke"
        },
        {
            "matchId": 34343411135,
            "score": 2,
            "participantName": "Nikhil"
        },
        {
            "matchId": 543532115,
            "score": 10,
            "participantName": "Bob"
        }
    ]
}'
```
-> `200 OK` or `400 BAD REQUEST` or `500 INTERNAL SERVER ERROR`