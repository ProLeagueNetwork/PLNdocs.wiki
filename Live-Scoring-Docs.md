# Live Scores API Documentation

## Overview

The Live Scores API provides endpoints to access live scoring data for various sports events and tournaments. It uses JWT authentication to secure the endpoints.

## Authentication

All endpoints require JWT authentication. The JWT token must be included in the `Authorization` header as a Bearer token.

## Endpoints

### GET /api/liveScores/

Retrieves all live scores.

#### Request

- **Method**: GET
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`

#### Response

- **Status**: 200 OK
- **Body**: List of live scores.

Example Response:
```json
[
  {
    "tournament_id": "12345",
    "tournament_name": "Summer Tournament",
    "events": [
      {
        "event_id": "event1",
        "event_name": "Event 1",
        "teams": [
          {
            "team_id": "team1",
            "team_name": "Team A"
          },
          {
            "team_id": "team2",
            "team_name": "Team B"
          }
        ],
        "scoring_details": {
          "winner": "Team A",
          "rounds": [
            {
              "round_number": 1,
              "slap_results": {
                "attacker": "John",
                "defender": "Doe",
                "slap_result": "CLEAN",
                "attacker_penalties": ["CLUBBING"],
                "defender_penalties": ["FLINCHING"]
              }
            }
          ]
        }
      }
    ],
    "total_rounds": 1
  }
]
```

### GET /api/liveScores/<tournament_id>
Retrieves the score for a specific tournament.

#### Request
- **Method**: GET
- **Headers**:
   - Authorization: Bearer <JWT Token>

####Response

- **Status**: 200 OK
- **Body**: The scores for the specified tournament.

Example Response:
```json
{
  "tournament_id": "tournamentUUID",
  "tournament_name": "Summer Tournament",
  "events": [
    {
      "event_id": "eventUUID",
      "event_name": "Event 1",
      "teams": [
        {
          "team_id": "team1",
          "team_name": "Team A"
        },
        {
          "team_id": "team2",
          "team_name": "Team B"
        }
      ],
      "scoring_details": {
        "winner": "Team A",
        "rounds": [
          {
            "round_number": 1,
            "slap_results": {
              "attacker": "Team A",
              "defender": "Team B",
              "slap_result": "CLEAN",
              "attacker_penalties": [],
              "defender_penalties": ["FLINCHING"]
            }
          }
        ]
      }
    }
  ],
  "total_rounds": 1
}
```

### GET /api/liveScores/<event_id>
Retrieves the score for a specific event within a tournament.

#### Request
- **Method**: GET
- **Headers**:
   - **Authorization**: Bearer <JWT Token>

#### Response
- **Status**: 200 OK
- **Body**: The score for the specified event.

Example Response:
```json
{
  "event_id": "eventUUID",
  "event_name": "Event 1",
  "teams": [
    {
      "team_id": "team1",
      "team_name": "Team A"
    },
    {
      "team_id": "team2",
      "team_name": "Team B"
    }
  ],
  "scoring_details": {
    "winner": "Team A",
    "rounds": [
      {
        "round_number": 1,
        "slap_results": {
          "attacker": "Team A",
          "defender": "Team B",
          "slap_result": "CLEAN",
          "attacker_penalties": [],
          "defender_penalties": ["FLINCHING"]
        }
      }
    ]
  }
}
```

## Error Handling

The API handles various errors and exceptions, returning appropriate HTTP status codes and messages. Common errors include:

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Scoring or event not found.
- **500 Internal Server Error**: Other errors.

## Notes

- Ensure you have a valid JWT token for accessing the endpoints.
- The `Authorization` header must be included in every request to authenticate the user.
