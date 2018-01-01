This is no longer the “node network” thing which Aaron talks about. That is now called the “general purpose graphically programmable event handling and action dispatching system”.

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

## Data

The entirety of everything shall be composed into a single JSON object with the following structure:

    {
        "events": [
            «event»,
            …
        ],
        "questions": «question graph»
    }

## Event

An Event controls the lifecycle of Question asking.
When an Event starts, the Question is shown as active within the app and, if launch is specified, the Question is launched.
When an Event stops, the Question is moved to the backlog where it will eventually expire within the app if it is still unanswered.
Event types are quite varied as they are specialized to the mechanism that generates them.
The structure for an event is:

    {
        "type": "«event_type»",
        "definition": «definition passed to the definition handler for event_type»,
        "question": "«question_id»",
        "launch": «boolean»
    }

### Schedule Event

A Schedule Event shall have the type `"schedule"` and the following `"definition"` structure:

    [
        {
            "start": "RFC3339 date-time",
            "duration": «floating point number of seconds»
        }
        …
    ]

### [DEPRECATED] Launch Event
** This application is now relying on notification quick action buttons to receive input from the user removing the need for a separate application on the watch.

A Launch Event shall have the type `"launch"`.
The `"definition"` structure will be ignored.
When the user launches the app directly, a menu will appear.
The options after built-in options of that menu will be built by finding all of the outgoing edges from all questions referred to by all Launch Events.
The Launch event is special because it will never “start” or “stop” and thus will never be eligible for getting backlogged.

### Menu-Configured Interval Event

This event type will be `"interval"`.
There may only be one of this event.
In the menu there will be an option to turn on/off and specify an interval to be asked a particular question.
This event specifies the question node that should be launched when the interval is reached if the menu option is enabled.
The event shall “start” when the beginning of an interval as calculated from 00:00 is reached and “stop” when the next one starts.

## Question Graph

A question graph consists of a collection of uniquely identified questions.
It is represented as a plain object/dictionary:

    {
        "«question_id»": «question»,
        "«question_id»": «question»,
        …
    }

## Question

Questions exist in a Question Graph which is simply a list of all Questions.
Each Question will have an identifier, a text body, a type, a type-specific definition, and a list of Conditions.
Each type-specific definition will define how a question’s integer result value is calculated.

    {
        "type": "«type»",
        "text": "Are you feeling blue?",
        "conditions": [
            «condition»,
            …
        ],
        "definition": «type-specific definition»
    }

### Choices Question

A choices question represents a multiple choice question.
It is represented by an array of strings where each string is a response.
The array order is the display order (this may change/be made dynamic in the future).
The index of the response is used as the integer result value (to make server side data versioning easier).

    {
        "text": [
            "«response text for value[0]»",
            "«response text for value[1]»",
            …
        ],
        "value": [
            «integer result value for text[0]»,
            «integer result value for text[1]»,
            …
        ]
    }

### Number Question

A number question permits the user to freely enter an integer which is used as the result value.
The definition may indicate an optional minimum value and it may indicate an optional maximum value.
The definition will specify the initial value which must be within the specified range.

    {
        "value": «initial value»,
        "min": «minimum or undefined»,
        "max": «maximum or undefined»
    }

### Condition

A list of Conditions controls what question the user navigates to next after answering a question.
Each Condition will specify an lvalue source, an operator, an rvalue literal, and a question identifier.
If the question identifier is omitted, the condition is considered to be ANDed with the subsequent condition.
The format for a condition is:

    {
        "lvalue_source": "«lvalue_source»",
        "operator": "«operator»",
        "rvalue": «integer literal»,
        "next_question": «null if this should be ANDed with the subsequent condition or a question_id string»
    }

The `«lvalue_source»` is a string with the following values:

* `"answer"`: The integer result of the question whose conditions are being evaluated
* `"time-of-day"`: The current time of day as an integer calculated from multiplying the current hour by 100 and adding the current minutes component.

The `"operator"` is a string with one of the following values controlling the success of the condition:

* `"<"`: successful if the lvalue is less than the rvalue.
* `"="`: successful if the lvalue and rvalue are equal.
* `">"`: successful if the lvalue is greater than the rvalue.

The `"next_question"` shall be a Question identifier or `null`.
If not `null`, success means the referenced question should be launched.
If `null`, success means the immediately following condition should be evaluated next and failure means the the condition after the next condition with a non-`null` Question identifier should be evaluated.

Given a list of conditions, boolean logic can be achieved.
Consider the following example:

    [
        {"lvalue_source": "answer", "operator": "=", "rvalue": 0, next_question: null},
        {"lvalue_source": "time-of-day", "operator": ">", "rvalue": 699, next_question: null},
        {"lvalue_source": "time-of-day", "operator": "<", "rvalue": 800, next_question: "q02"},
        {"lvalue_source": "answer", "operator": "=", "rvalue": 1, next_question: "q04"}
    ]

The conditions are evaluated in order.
Given an answer of 1, the first condition would fail and `null` would indicate that all the `"time-of-day"` conditions should be skipped ultimately causing `"q04"` to be selected as the next Question.
Given an answer of 0 and time of day of 900, the first two conditions would succeed but the third and fourth ones would fail causing no question to be selected as the next Question.
Given an answer of 0 and time of day of 700, the first three conditions would succeed and cause `"q04"` to be selected as the next Question.

## Answer

Each entry in the log is an Answer.
An Answer is generated when the user answers a particular question.
It records the question, the time the question was asked, the time of the response, and the integer value of the response.

    {
        "question_id": "«question identifier»",
        "answer": «integer response»,
        "time_asked": "«rfc3339 date-time»",
        "time_answered": "«RFC3339 date-time»"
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