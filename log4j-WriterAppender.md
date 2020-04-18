# WriterAppender
```
        WriterAppender appender = new WriterAppender();
        Writer writer = new LogWriter();
        appender.setWriter(writer);
        appender.setLayout(new PatternLayout("%d %p [%c] - %m%n"));
        Logger.getRootLogger().addAppender(appender);
```

`
        WriterAppender appender = new WriterAppender();
        Writer writer = new LogWriter();
        appender.setWriter(writer);
        appender.setLayout(new PatternLayout("%d %p [%c] - %m%n"));
        Logger.getRootLogger().addAppender(appender);
`