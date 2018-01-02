The General Purpose Graphically Programmable Event Handling and Action Dispatching System (GPGPEHAADS) is intended to allow user customization of data processing in stuff.

# Goals

* User sharing: the language should support a user community where packages can be shared, included into the user’s system, and connected with each other.
* Accessible: the graphical interface and typing aids should most importantly make it easy enough for the user to consume existing packages and get going with a functioning system. Creating new packages and further customizing things should be accessible by being graphical, though this is expected to be more challenging.
* Customizable: the system has to be flexible enough to allow complicated logic to be created so that, with sufficient work, it can be made to accommodate a user’s needs.

# Concepts

The system at the top level is made up of packages and interfaces.

## Interface

An interface is a description of how to connect from one package to another package.
It is directional, so the source and destination sides of the interface are identified and described distinctly.
Each end of the interface specifies a set of typed inputs, outputs, and events which the implementer must have mapped to the interface.
This allows one to easily represent a set of related inputs, outputs, and events as having a semantic meaning and participating in a protocol.

Interfaces are identified by combining a unique identifier with the type signature of the required inputs, outputs, and events.
Including the type signature ensures that an interface can never change without gaining a new identity.
This should make it impossible for a package to be broken by a referenced interface being updated.
Interfaces will be user-creatable and shared via the community.
The community owners of the interface can give it a human-friendly name and describe the intended semantics of the interface.

## Package

Each package has a bank of inputs, outputs, event handlers, and events.
Each input, output, event handler, and event can be mapped to 0 or more interface sources or destinations.
Output values will persist.
Each package also has variables which may be marked temporal or persistent.
Persistent variables are intended to support packages making decisions based on past information.
Temporal variables are intended to use as scratch for calculating values referred to multiple times by blocks.
Within each package, each event handler may be associated with one block which will be executed in response to the event.
During execution, blocks will be able to reference the values of the inputs and variables, write to outputs and variables, and trigger events.

## Block

A block is an executable thing in the package roughly equivalent to a statement in a procedural language.
Blocks exist in a graph representing control flow.
There will be various built-in control flow blocks and built-in action blocks.
Each block type will have ports for outgoing edges corresponding to the functionality of the block.
Each outgoing edge on a block will connect to another block and permit the source block to execute the target block depending on logic in the block type.
Each block will allow specification of typed input parameters which may refer to literals or inputs or variables within the current package.

### Block Types

There will be some number of built-in block types.

#### Control Flow

* if: Executes “then” leg if the “condition” expression that evaluates to truthy and an “else” leg otherwise.
* while: Executes the “body” leg while the “condition” expression evaluates to truthy.
* sequence: Variable number of legs which execute in sequence (like a block in a procedural language).

#### Actions

* fire: Activates an event.
* set: Writes to a variable or output.

### Expressions

For now, expressions are textual and executed by [expr-eval v3](https://github.com/silentmatt/expr-eval).
To run an expression, there must be a mapping of variables and inputs to identifiers accessible within the expression.
For now, each input and variable will be given an identifier-compatible name which is local to the package.
Whenever the identifier is changed, the application will automatically update references to it maybe.
