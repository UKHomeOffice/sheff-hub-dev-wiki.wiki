# JSON logging for ELK on DSP via Logback

## Steps
1. Use the Logstash Logback Encoder for console logs (STDOUT/STDERR), and then (optionally, but also recommended)
1. Emit some sort of application identifier on each log message
1. Use the SLF4J Mapped Diagnostic Context (MDC) to add context to log messages
1. Use Logstash Structured Arguments to emit values or objects as indexed JSON terms

## Detail
### Logstash Logback Encoder
See [Logstash Logback Encoder](https://github.com/logstash/logstash-logback-encoder)

You have to use the LoggingEventCompositeJsonEncoder in order to use MDC, structured arguments etc.
Sample logback.groovy:

    appender("STDOUT", ConsoleAppender) {
     encoder(LoggingEventCompositeJsonEncoder) {
      providers(LoggingEventJsonProviders) {
       pattern(LoggingEventPatternJsonProvider) {
        pattern = """{"level": "%-5level", "thread": "%thread", "logger": "%logger{36}"}"""
       }
       message(MessageJsonProvider)
       mdc(MdcJsonProvider)
       arguments(ArgumentsJsonProvider)
       logstashMarkers(LogstashMarkersJsonProvider)
       timestamp(LoggingEventFormattedTimestampJsonProvider)
       stackTrace(StackTraceJsonProvider)
      }
     }
    }

Do what you like with the pattern.

This has to be for STD OUT/ERR, not files, because the DSP Logstash reads from there.

You will need the appropriate library in your build eg

    compile 'net.logstash.logback:logstash-logback-encoder:4.7'

### Application identifier
Log messages will all be tagged with the kubernetes namespaces and container IDs, but you may want to add a label to every log message to identify your application, perhaps also a version. You could do this in your logging pattern or using MDC. e.g.

    pattern = """{"appName": "my-app", "appversion": "1.2.3", "level": ...etc

### Add context with MDC
See eg [MDC](http://logback.qos.ch/manual/mdc.html)

Add name-value pairs to the MDC and they will be emitted along with any subsequent logging messages in the same thread until the MDC is cleared, and those entries will be indexed in elasticsearch for use as terms in Kibana.

e.g. in an MVC app you could use an interceptor to add context to all logging messages emitted by the app during request processing:

    ...

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) throws Exception {

        MDC.clear();
        MDC.put("userId", request.getRemoteUser());
        MDC.put("userHost", request.getRemoteHost());

        return true;
    }


    @Override
    public void postHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           ModelAndView modelAndView) throws Exception {
        MDC.clear();
    }

    ...

Any subsequent logging messages during that request processing will also have the userId and userHost terms in the JSON.

### Structured Arguments
Emit a logging message using Logback and the message will appear in the JSON field message_json.message, eg

    LOGGER.debug("CheckIncome: Nino - {}", nino);

would give

    "message_json.message" : "CheckIncome: Nino - AA123456B"

However, use a Structured Argument and the property will also appear as a top level term in the JSON. eg

    import static net.logstash.logback.argument.StructuredArguments.value;
    ...
    LOGGER.debug("CheckIncome: Nino - {}", value("nino", nino));

would give

    "message_json.message" : "CheckIncome: Nino - AA123456B"
    "message_json.nino" : "AA123456B"

The "message_json.nino" term can now more easily be used in Kibana for creating filters, visualisations, etc
Objects will be marshalled to JSON via Jackson so the full structure will be available as indexed term (subject to the DSP ELK set-up working the way mine does...)
