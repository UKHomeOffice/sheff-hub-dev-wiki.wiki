# JSON logging for ELK on DSP via Logback

## Steps
1. Use the Logstash Logback Encoder for console logs (STDOUT/STDERR), and then (optionally, but also recommended)
1. Emit some sort of application identifier on each log message
1. Use the SLF4J Mapped Diagnostic Context (MDC) to add context to log messages
1. Use Logstash Structured Arguments to emit values or objects as indexed JSON terms

## Detail
### Logstash Logback Encoder
See [Logstash Logback Encoder](https://github.com/logstash/logstash-logback-encoder)

haven't finished

