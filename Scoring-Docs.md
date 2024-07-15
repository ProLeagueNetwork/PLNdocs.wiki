Process for being able to create scores:

1. Create Tournament
2. Create rounds for the tournament (rounds as in cut line or bracket rounds - not rounds of one fight or bout)
3. Create event (aka match) – event is one full competition cycle where there are winners and losers 
(e.g., one bout of SlapFIGHT, one bout of CarJitsu, one round of stroke-play minigolf, one h2h matchup of bracket-style minigolf, etc.)
   a. Venue
   b. Referee
4. Create scoring document


# Live Scores API Documentation

## Overview

The Live Scores API provides endpoints to manage live scoring data for various sports events and tournaments. It uses JWT authentication to secure the endpoints and integrates with a CosmosDB database to store and retrieve scoring information.

## Authentication

All endpoints require JWT authentication. The JWT token must be included in the `Authorization` header as a Bearer token.

## Namespaces

### liveScores

The `liveScores` namespace includes endpoints for managing live scores.

## Models

### Slap

Represents the result of a slap in a slapfight event.

- **attacker** (String, required): Name of the attacker.
- **defender** (String, required): Name of the defender.
- **slap_result** (String, required, enum): Result of the slap. Possible values: `CLEAN`, `PENALTY`, `KO`, `TKO`, `PENALTY_SKIP`.
- **attacker_penalties** (List[String], optional): Penalties for the attacker. Possible values: `CLUBBING`, `STEPPING`.
- **defender_penalties** (List[String], optional): Penalties for the defender. Possible values: `FLINCHING`.

### SlapfightRound

Represents a round in a slapfight event.

- **round_number** (Integer, required): The round number.
- **slap_results** (Nested[Slap], required): Results of the slap in the round.

### SlapfightDetails

Details of a slapfight event.

- **winner** (String, optional): Name of the winner. Null until the end of the fight.
- **rounds** (Nested[SlapfightRound], required): List of rounds.

### HoleScore

Represents the score for a hole in a minigolf event.

- **hole_number** (Integer, required): Number of the hole.
- **score** (Integer, required): Score for the hole.

### MinigolfDetails

Details of a minigolf event.

- **player_id** (String, required): ID of the player.
- **player_name** (String, required): Name of the player.
- **total_score** (Integer, required): Total score of the player.
- **holes** (List[Nested[HoleScore]], required): List of hole scores.

### TeamScoring

Represents the scoring details for a team.

- **team_id** (String, required): ID of the team.
- **team_name** (String, required): Name of the team.

### EventScoring

Represents the scoring details for an event.

- **event_id** (String, required): ID of the event.
- **event_name** (String, required): Name of the event.
- **event_status** (String, optional): Status of the event.
- **event_date** (Date, optional): Date of the event.
- **last_updated** (DateTime, optional): Last updated timestamp.
- **teams** (List[Nested[TeamScoring]], required): List of teams.
- **round_sequence** (Integer, optional): Tournament round sequence number.
- **scoring_details** (Raw, optional): Sport-specific scoring details.

### TournamentScoring

Represents the scoring details for a tournament.

- **tournament_id** (String, required): ID of the tournament.
- **tournament_name** (String, required): Name of the tournament.
- **events** (List[Nested[EventScoring]], optional): List of events.
- **total_rounds** (Integer, optional): Total number of rounds.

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

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: PLNException occurred.
- **500 Internal Server Error**: Other errors.

### POST /api/liveScores/

Creates a new score document.

#### Request

- **Method**: POST
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`
- **Body**: 
  - tournament_id: String (required)
  - tournament_name: String (required)
  - events: List[Nested[EventScoring]] (optional)
  - total_rounds: Integer (optional)

#### Response

- **Status**: 201 Created
- **Body**: The created score document.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: PLNException occurred.
- **500 Internal Server Error**: Other errors.

### GET /api/liveScores/<tournament_id>

Retrieves the score for a specific tournament.

#### Request

- **Method**: GET
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`

#### Response

- **Status**: 200 OK
- **Body**: The score for the specified tournament.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Scoring not found.
- **500 Internal Server Error**: Other errors.

### PUT /api/liveScores/<tournament_id>

Updates the score for a specific tournament.

#### Request

- **Method**: PUT
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`
- **Body**: 
  - tournament_id: String (required)
  - tournament_name: String (required)
  - events: List[Nested[EventScoring]] (optional)
  - total_rounds: Integer (optional)

#### Response

- **Status**: 200 OK
- **Body**: The updated score document.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Scoring not found.
- **500 Internal Server Error**: Other errors.

### GET /api/liveScores/<event_id>

Retrieves the score for a specific event within a tournament.

#### Request

- **Method**: GET
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`

#### Response

- **Status**: 200 OK
- **Body**: The score for the specified event.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Event not found.
- **500 Internal Server Error**: Other errors.

### PATCH /api/liveScores/tournament/<tournament_id>/event/<event_id>

Updates details for a specific event within a tournament.

#### Request

- **Method**: PATCH
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`
- **Body**: EventScoring model

#### Response

- **Status**: 200 OK
- **Body**: The updated event details.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Tournament not found.
- **500 Internal Server Error**: Other errors.

### PATCH /api/liveScores/addTeams/tournament/<tournament_id>/event/<event_id>

Adds teams to a specific event within a tournament.

#### Request

- **Method**: PATCH
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`
- **Body**: TeamScoring model

#### Response

- **Status**: 200 OK
- **Body**: The updated event with added teams.

#### Errors

- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: Tournament not found.
- **500 Internal Server Error**: Other errors.

### POST /api/liveScores/createScoringDocument/<tournament_id>

Creates an initial scoring document for a tournament.

#### Request

- **Method**: POST
- **Headers**: 
  - Authorization: Bearer `<JWT Token>`

#### Response

- **Status**: 200 OK
- **Body**: Message indicating successful creation.

#### Errors

- **400 Bad Request**: Scoring document already exists.
- **401 Unauthorized**: Invalid or missing token.
- **404 Not Found**: PLNException occurred.
- **500 Internal Server Error**: Other errors.

## Helper Functions

### map_event_model_to_sql(data)

Maps event model data to SQL fields for updating the SQL database.

#### Parameters

- **data** (dict): Event data.

#### Returns

- **dict**: Mapped SQL data.

## Error Handling

The API handles various errors and exceptions, returning appropriate HTTP status codes and messages. Common errors include:

- **InvalidTokenError**: Returns a 401 Unauthorized status.
- **NoAuthorizationError**: Returns a 401 Unauthorized status.
- **PLNException**: Returns a 404 Not Found status with a custom message.
- **Exception**: Returns a 500 Internal Server Error status with a detailed error message.

## Notes

- Ensure the CosmosDB client and database are properly configured in the namespace before using the endpoints.
- The `requires_role` function is used to enforce role-based access control.
- The `filter_data_fields` function is used to filter out sensitive or unnecessary fields from the response data.
- The `update_document_fields` function is used to update fields in the document while preserving existing data.
