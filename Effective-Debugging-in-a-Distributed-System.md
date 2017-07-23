Debugging and diagnosing problems in a distributed system is challenging. One of the best ways remains effective logging. But how exactly do you implement and maintain effective logging practices in your software applications and systems?

Almost all software languages have logging libraries available. These typically do little more than provide the ability to format strings and set a severity level of a message. Severity levels, usually from Debug to Critical, allow the logging system to filter out messages that are not needed normally but allows them to remain in the code, ready to be enabled at a moment's notice.

Most Operating Systems also have their own logging facilities, such as the Windows Event Log and Syslog, but these alone only provide destinations for messages and must still be used properly to be effective debugging and diagnostic tools.

This wiki will cover [specific goals](#goals-of-effective-logging) and [best practices](#best-practices) on this topic, with sample code located in the parent git repository.

## Goals of Effective Logging

Why do we log at all in a distributed system? Why log in any software system, for that matter? Logging is usually one of the first debugging techniques software developers learn. Depending upon a variety of factors, a developer may leave the logging technique behind in favor of interactive debuggers, or may continue to use logging as his primary debugging tool. Until the need for debugging a distributed system, long after the initial code is written, appears does the importance of a set of best practices, conventions, and goals become paramount.

* Understanding and tracing the execution of a single operation across a variety of distributed system components, e.g. "this user is logging in." This one is most likely to be used as an interactive debugging tool by a specific developer of operations engineer.

* Tracing behavior long after an operation has occurred for understanding and root-cause analysis. This one is perhaps the most frequent use case, as most systems exhibit failures only occasionally and logging may be required to go back and understand why the system failed.

* Designing a system to be hands-off most of the time, but building it such that it is understandable when something does go wrong.

## Best Practices

* [Do Always Log Service-Level Operations](do-always-log-service-level-operations)
* Quiet log messages only at maturity
* Provide consistent identifiers for requests so you can track them across systems
* Structured Elements in log messages
* Provide message identifiers for specific error messages
* Log messages are frequently viewed in isolation
* Use line numbers and module names
* Avoid altering behavior with different severity levels
* Examine log messages as if you were writing them for a 3rd party
* [Do Use Log Severity Levels Appropriately](do-use-log-severity-levels-appropriately)
* [Do Audit your Log Messages](do-audit-your-log-messages)
* [Do Test your Log Messages](do-test-your-log-messages)
* [Do Not Allow Logging to Affect Processing](do-not-allow-logging-to-affect-processing)


