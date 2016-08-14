# Goal

The purpose of this app is to enable the user to flexibly collect data at intervals or in response to events.
The collected data is a response to a series of questions where each answer determines the next asked question (or that the list of questions is done)—i.e., it’ll be [a question flowchart](http://xkcd.com/1688/).

# Concepts

The app will associate with a particular webservice user account.
If the app is not associated with an account, it will follow a workflow to get an Access Token.

The app will download a Question Graph and Event List.
The Event List will be evaluated and any necessary hooks will be configured.
When an Event happens, the Question it points to will be launched.

The app shall upload Answers to the server when possible.

## Event

An Event specifies that a particular Question should be launched.
Event types are quite varied as they are specialized to the mechanism that generates them.
The structure for an event is:

    {
        "type": «event_type»,
        "definition": «definition passed to the definition handler for event_type»,
        "question": «question_id»
    }

### Schedule Event

A Schedule Event shall have the type `"schedule"` and the following `"definition"` structure:

    [
        {
            "start": "RFC3339 date-time",
            "repeat": «integer number of repeats»,
            "interval": «floating point number of seconds»
        }
        …
    ]

### Launch Event

A Launch Event shall have the type `"launch"`.
The `"definition"` structure will be ignored.
When the user launches the app directly, a menu will appear.
The options after built-in options of that menu will be built by finding all of the outgoing edges from all questions referred to by all Launch Events.

## Question

The app may ask the user questions at certain times. The app will keep track of a backlog of questions which the user needs to answer. To automatically manage this backlog, questions will have expiry times and scheduled ask times set by the webservice. If a question expires before it is answered, that will be recorded and eventually reported back to the webservice as a “null” answer.

As part of sync data, the webservice will respond with a list of questions to ask for some requested future time span. The JSON provided by the webservice for defining a single question would probably look like:

    {
        "text": "Are you feeling blue?",
        "type": "boolean",
        "schedule": [
            {
                "ask": "2000-01-01T12:00:00Z",
                "expire": "2000-01-01T12:00:00Z",
                "answer_id": "safd"
            }
        ]
    }

## Answer

An answer represents a particular instance of asking a question. An answer shall store as text the answer given by the user (or null if it expired) and the time the user provided the answer (or when it expired). An answer might be represented in JavaScript like the following:

    {
        "answer_id": "safd",
        "text": "0",
        "when": "2016-01-10T21:42:00.00Z"
    }

## Access Token

An access token is an arbitrary string. It permits the app to access the webservice for a particular user account. An authentication token may be bound to a user account or it may be unbound. When it is unbound, it may be used with PIN requests. When bound, it may be used for listing and updating questions.

## PIN

A PIN is used to bind an access token. To start this workflow, the client will send a PIN request without supplying an authentication token. The server will respond with the PIN that should be displayed to the client and the Access Token to be used in the next request and a flag indicating whether or not the Access Token has successfully been bound. The client shall subsequently send requests to the server to see if the binding succeeds.

Initial request for PIN and responses to inquiries about PIN shall return something like the following:

    {
        "pin": "aRu68W",
        "access_token": "some base64 encoded thing",
        "bound": false
    }