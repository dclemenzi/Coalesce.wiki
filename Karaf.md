## Creating Commands

http://icodebythesea.blogspot.com/2011/11/creating-your-own-apache-karaf-console.html

## rsyslog

<pre>
log4j.rootLogger = INFO, out, syslog, osgi:*
...
# Syslog appender
log4j.appender.syslog=org.apache.log4j.net.SyslogAppender
log4j.appender.syslog.layout=org.apache.log4j.PatternLayout
log4j.appender.syslog.layout.ConversionPattern=[%p] %c:%L - %m%n
log4j.appender.syslog.syslogHost=localhost
log4J.appender.syslog.facility=KARAF
log4j.appender.syslog.facilityPrinting=false
...
</pre>

http://blog.nanthrax.net/2012/12/create-custom-log4j-appender-for-karaf-and-pax-logging/
https://www.linuxquestions.org/questions/linux-software-2/configure-syslog-with-log4j-542129/
https://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/net/SyslogAppender.html

## Frameworks for karaf-maven-plugin

Also and fwiw, there are 4 framework supported atm: framework, framework-logback, static-framework, static-framework-logback.
The static ones are used to build "static" distributions, i.e. the ways to deploy bundles at runtime or even change configuration are removed.  Those are useful when building micro-services applications for example.

