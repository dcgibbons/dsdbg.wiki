# Do not Allow Logging to Affect Processing - Avoiding the Heisenberg Principal

Frequently, adding logging can alter the behavior of your application. Logging is
a relatively expensive operation, especially if your logging library performs
I/O operations synchronously to your call to it.

I learned this one early in my career when writing code that performed low-level
network packet routing. Logging is so expensive in that context that even a single
call was 100x more expensive than the regular operation I was attempting to debug.

Even though processing power has continued its natural progression in performance
forward, this can still be in an issue in timing sensitive code. It is very important
to understand the latency relationship between the normal execution of code and
any I/O operation you may perform; logging is expensive and not free!

Most logging libraries will not display your message if the severity of the message
and the current configuration prevent it, i.e. ignoring debug severity messages if
the application is configured to only allow informational and above. The downside is
that the creation of the log message itself can be very expensive in relationship
to some code, so be cautious calling logging operations at all in those types of
functions.

The technique for handling this type of issue, in very tight and time-critical
operations, is to check if you should log before you even call the function to
build a message or log it. This is additional code, but it makes it very clear that
in those special circumstances logging is expensive and should be avoided - but
sometimes you need it.

```
if (?LOG_ENABLED(?LOG_LEVEL_DEBUG)) {
    ?LOG_DEBUG("You just pressed: %c %02x", ch, ch);
}
```
