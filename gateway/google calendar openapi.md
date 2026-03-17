# google-calendar-open-api.json

```json
{
  "openapi": "3.0.0",
  "servers": [
    {
      "url": "https://www.googleapis.com/calendar/v3"
    }
  ],
  "info": {
    "description": "{\"connectorId\":\"googlecalendar\",\"description\":\"Manipulates events and calendar data.\"}",
    "title": "Google Calendar",
    "version": "1.1.0"
  },
  "paths": {
    "/users/me/calendarList": {
      "get": {
        "summary": "List Calendar",
        "description": "View my calendars",
        "operationId": "listCalendars",
        "x-amzn-operation-action-name": "List Calendars",
        "responses": {
          "200": {
            "description": "A list of calendars",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/CalendarList"
                }
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          }
        }
      }
    },
    "/calendars/{calendarId}/events": {
      "get": {
        "description": "Search calendar events",
        "operationId": "listEvents",
        "x-amzn-operation-action-name": "List Events",
        "parameters": [
          {
            "description": "Calendar identifier. If not specified, default to the user's primary calendar. To use a specific calendar, provide its ID (obtainable via the listCalendars method). Use 'primary' to explicitly target the main calendar.",
            "in": "path",
            "name": "calendarId",
            "required": true,
            "schema": {
              "type": "string"
            },
            "x-amzn-form-display-name": "Calendar ID"
          },
          {
            "description": "Whether to expand recurring events into instances and only return single one-off events and instances of recurring events.",
            "in": "query",
            "name": "singleEvents",
            "x-amzn-form-display-name": "Single Events",
            "schema": {
              "type": "boolean"
            }
          },
          {
            "description": "The order of the events returned in the result.",
            "in": "query",
            "name": "orderBy",
            "schema": {
              "enum": ["startTime", "updated"],
              "type": "string"
            },
            "x-amzn-form-display-name": "Order By"
          },
          {
            "description": "Maximum number of events returned on one result page.",
            "in": "query",
            "name": "maxResults",
            "schema": {
              "type": "integer"
            },
            "x-amzn-form-display-name": "Max Results"
          },
          {
            "description": "Token specifying which result page to return. Optional.",
            "in": "query",
            "name": "pageToken",
            "schema": {
              "type": "string"
            },
            "x-amzn-form-display-name": "Page Token"
          },
          {
            "description": "Free text search terms to find events that match these terms in the following fields: summary, description, location, attendee's displayName, attendee's email. Optional.",
            "in": "query",
            "name": "q",
            "schema": {
              "type": "string"
            },
            "x-amzn-form-display-name": "Query"
          },
          {
            "description": "Upper bound (exclusive) for an event's start time to filter by. Optional. The default is not to filter by start time. Must be an RFC3339 timestamp with mandatory time zone offset, for example, 2011-06-03T10:00:00-07:00, 2011-06-03T10:00:00Z. Milliseconds may be provided but are ignored. If timeMin is set, timeMax must be greater than timeMin.",
            "in": "query",
            "name": "timeMax",
            "schema": {
              "type": "string",
              "format": "date-time"
            },
            "x-amzn-form-display-name": "Time Max"
          },
          {
            "description": "Lower bound (exclusive) for an event's end time to filter by. Optional. The default is not to filter by end time. Must be an RFC3339 timestamp with mandatory time zone offset, for example, 2011-06-03T10:00:00-07:00, 2011-06-03T10:00:00Z. Milliseconds may be provided but are ignored. If timeMax is set, timeMin must be smaller than timeMax.",
            "in": "query",
            "name": "timeMin",
            "schema": {
              "type": "string",
              "format": "date-time"
            },
            "x-amzn-form-display-name": "Time Min"
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Events"
                }
              }
            },
            "description": "Successful response"
          }
        },
        "tags": ["events"]
      }
    },
    "/calendars/{calendarId}/events/{eventId}": {
      "get": {
        "description": "Get calendar event details",
        "operationId": "getEvent",
        "x-amzn-operation-action-name": "Get Event",
        "parameters": [
          {
            "description": "Calendar identifier. If not specified, default to the user's primary calendar. To use a specific calendar, provide its ID (obtainable via the listCalendars method). Use 'primary' to explicitly target the main calendar.",
            "in": "path",
            "name": "calendarId",
            "required": true,
            "schema": {
              "type": "string"
            },
            "x-amzn-form-display-name": "Calendar ID"
          },
          {
            "description": "Event identifier.",
            "in": "path",
            "name": "eventId",
            "required": true,
            "schema": {
              "type": "string"
            },
            "x-amzn-form-display-name": "Event ID"
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Event"
                }
              }
            },
            "description": "Successful response"
          }
        },
        "tags": ["events"]
      }
    }
  },
  "components": {
    "schemas": {
      "CalendarList": {
        "type": "object",
        "properties": {
          "kind": {
            "type": "string"
          },
          "items": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Calendar"
            }
          }
        }
      },
      "Calendar": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string"
          },
          "summary": {
            "type": "string"
          },
          "description": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "timeZone": {
            "type": "string"
          }
        }
      },
      "ConferenceData": {
        "properties": {
          "conferenceId": {
            "description": "The ID of the conference.\nCan be used by developers to keep track of conferences, should not be displayed to users.\nThe ID value is formed differently for each conference solution type:  \n- eventHangout: ID is not set. (This conference type is deprecated.)\n- eventNamedHangout: ID is the name of the Hangout. (This conference type is deprecated.)\n- hangoutsMeet: ID is the 10-letter meeting code, for example aaa-bbbb-ccc.\n- addOn: ID is defined by the third-party provider.  Optional.",
            "type": "string"
          },
          "conferenceSolution": {
            "$ref": "#/components/schemas/ConferenceSolution",
            "description": "The conference solution, such as Google Meet.\nUnset for a conference with a failed create request.\nEither conferenceSolution and at least one entryPoint, or createRequest is required."
          },
          "createRequest": {
            "$ref": "#/components/schemas/CreateConferenceRequest",
            "description": "A request to generate a new conference and attach it to the event. The data is generated asynchronously. To see whether the data is present check the status field.\nEither conferenceSolution and at least one entryPoint, or createRequest is required."
          },
          "entryPoints": {
            "description": "Information about individual conference entry points, such as URLs or phone numbers.\nAll of them must belong to the same conference.\nEither conferenceSolution and at least one entryPoint, or createRequest is required.",
            "items": {
              "$ref": "#/components/schemas/EntryPoint"
            },
            "type": "array"
          },
          "notes": {
            "description": "Additional notes (such as instructions from the domain administrator, legal notices) to display to the user. Can contain HTML. The maximum length is 2048 characters. Optional.",
            "type": "string"
          },
          "signature": {
            "description": "The signature of the conference data.\nGenerated on server side.\nUnset for a conference with a failed create request.\nOptional for a conference with a pending create request.",
            "type": "string"
          }
        },
        "type": "object"
      },
      "ConferenceProperties": {
        "properties": {
          "allowedConferenceSolutionTypes": {
            "description": "The types of conference solutions that are supported for this calendar.\nThe possible values are:  \n- \"eventHangout\" \n- \"eventNamedHangout\" \n- \"hangoutsMeet\"  Optional.",
            "items": {
              "type": "string"
            },
            "type": "array"
          }
        },
        "type": "object"
      },
      "ConferenceRequestStatus": {
        "properties": {
          "statusCode": {
            "description": "The current status of the conference create request. Read-only.\nThe possible values are:  \n- \"pending\": the conference create request is still being processed.\n- \"success\": the conference create request succeeded, the entry points are populated.\n- \"failure\": the conference create request failed, there are no entry points.",
            "type": "string"
          }
        },
        "type": "object"
      },
      "ConferenceSolution": {
        "properties": {
          "iconUri": {
            "description": "The user-visible icon for this solution.",
            "type": "string"
          },
          "key": {
            "$ref": "#/components/schemas/ConferenceSolutionKey",
            "description": "The key which can uniquely identify the conference solution for this event."
          },
          "name": {
            "description": "The user-visible name of this solution. Not localized.",
            "type": "string"
          }
        },
        "type": "object"
      },
      "ConferenceSolutionKey": {
        "properties": {
          "type": {
            "description": "The conference solution type.\nIf a client encounters an unfamiliar or empty type, it should still be able to display the entry points. However, it should disallow modifications.\nThe possible values are:  \n- \"eventHangout\" for Hangouts for consumers (deprecated; existing events may show this conference solution type but new conferences cannot be created)\n- \"eventNamedHangout\" for classic Hangouts for Google Workspace users (deprecated; existing events may show this conference solution type but new conferences cannot be created)\n- \"hangoutsMeet\" for Google Meet (http://meet.google.com)\n- \"addOn\" for 3P conference providers",
            "type": "string"
          }
        },
        "type": "object"
      },
      "CreateConferenceRequest": {
        "properties": {
          "conferenceSolutionKey": {
            "$ref": "#/components/schemas/ConferenceSolutionKey",
            "description": "The conference solution, such as Hangouts or Google Meet."
          },
          "requestId": {
            "description": "The client-generated unique ID for this request.\nClients should regenerate this ID for every new request. If an ID provided is the same as for the previous request, the request is ignored.",

... (truncated, 791 total lines)
```
