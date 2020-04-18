# WriterAppender


```
        WriterAppender appender = new WriterAppender();
        Writer writer = new LogWriter();
        appender.setWriter(writer);
        appender.setLayout(new PatternLayout("%d %p [%c] - %m%n"));
        Logger.getRootLogger().addAppender(appender);
```


```java
package com.cntryroa.test;

import java.io.IOException;
import java.io.Writer;

public class LogWriter extends Writer {
    public void write(char[] cbuf, int off, int len) throws IOException {
        System.out.println(new String(cbuf));
    }

    public void flush() throws IOException {

    }

    public void close() throws IOException {

    }
}
```