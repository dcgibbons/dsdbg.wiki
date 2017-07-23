Almost all logging libraries have the following severity levels for log messages:

1. Critical - the highest severity level and should only be used for failures that
   result in service failure or data loss. Do not use for single operation failures.
2. Error - used to indicate an operation failure. Errors should be a call to action
   but do not necessarily indicate something severe enough to be woken up for in isolation.
3. Warning - used to indicate something concerning where action should be taken at
   a future time to address.
4. Informational - used to indicate routing operations and processing information.
5. Debug - usually disabled, debug messages are used by engineers to diagnose
   behavior that cannot be explained just by examining informational and higher messages. 
   Debug messages should be detailed and provide strong clues to the behavior and health of an operation.
6. Trace - always disabled except in dire circumstances, trace messages are the
   most detailed level of diagnosis messages. Trace messages are usually used
   to trace individual function calls and their arguments, so that complex
   behaviors across the call stack can be easily followed.

In some systems, Debug and trace are swapped in meaning and it is important to
follow your local standards and best practices on using the appropriate log
severity.
