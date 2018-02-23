# Logging Standards

## Slack
Adding MuleSoft Log to Slack. <br/>
channel="#mule-activity" <br/>
webhookUrl="https://hooks.slack.com/services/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"

1. Add Maven Dependency <br/>
 ```
<dependency>
    <groupId>com.github.rage28</groupId>
    <artifactId>log4j2-slack</artifactId>
    <version>1.1</version>
</dependency>
```
2. Update log4j2.xml (src/main/resources/log4j2.xml)
```
<!-- include package -->
<Configuration packages="com.github.rage28.log4j2">
...

<!-- Include Appender -->
<Appenders>
    ...
    <Slack name="slack"
           channel="#mule-activity" 
           webhookUrl="https://hooks.slack.com/services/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"
           username="${application_name} ${sys:mule.env}">            
           <PatternLayout pattern="%d [%t] %-5p %c - %m%n" />            
    </Slack>
</Appenders>

<!-- Add Logger -->
<Loggers>
    ...
    <AsyncRoot level="INFO">
        <AppenderRef ref="file" />
        <AppenderRef ref="slack" level="ERROR" />
    </AsyncRoot>
</Loggers>
```
<hr/>
