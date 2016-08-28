I’ve been trying to figure out a watch-side storage mechanism that would make sense and all.
There are some issues to consider.

* Loose coupling is preferred. If the PebbleKit code can know less about the watch, that is better.
* Watches are weak. They shouldn’t ever have to perform scan operations, etc.
* Communication is expensive. Needless queries and full resyncs are bad.

So I have decided that for events and questions, the following might respect the above considerations:

* The PebbleKit will keep track of what data is stored on the watch.
* The watch and PebbleKit will all refer to events and questions via integer keys. The communication protocol will include commands set and delete with ACK and NACK.
* The communication protocol will use the [Dictionary](https://developer.pebble.com/docs/c/Foundation/Dictionary) packing for everything so that PebbleKit doesn’t have to know about the C struct layout.
* However, the PebbleKit and watch code will both store enough information so that scans won’t be needed. For example, an event entry for a launch event will also reference the “next” launch event so that the watch can discover all launch events without needing to scan the whole storage.
