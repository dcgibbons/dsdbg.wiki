
During code reviews, logging calls should be examined closely. For each message, ask
the following questions:

1. Is the log message actually useful, especially for someone who is not the author of
   the message?
2. Is the severity of the log message correct?
3. Especially for Debug and Trace messages, is the log message correct, i.e. will it
   cause a program failure when enabled?
