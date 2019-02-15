logback使用文档:https://logback.qos.ch/manual/introduction.html
> 
slf4j使用文档：https://www.slf4j.org/manual.html
> 
比较详细的介绍博客：https://www.cnblogs.com/warking/p/5710303.html

### 一、log三大类（logger、appender、layout）
Logger：日志记录器，负责收集处理日志记录     （如何处理日志）

Appender：日志输出目的地，负责日志的输出  （输出到什么 地方）

Layout：日志格式化，负责对输出的日志格式化（以什么形式展现）

### 二、LoggerFactory.getLogger(clazz)做了哪些事

-   初始化ILoggerFactory，查找配置文件并初始化配置的logger

步骤：

1. 调用LoggerFactory的bind()方法
2. 执行StaticLoggerBinder.getSingleton();
3. StaticLoggerBinder静态代码块执行init()方法
4. 执行ContextInitializer.autoConfig()方法
5. 读取配置文件，如果读到执行配置，未读到执行默认配置
6. 依次执行配置文件中的所有element，初始化appender、layout、logger等

-   根据当前类的全路径初始化Logger并返回当前logger.
-    logger 构造函数：

    Logger(String name, Logger parent, LoggerContext loggerContext) {
        this.name = name;
        this.parent = parent;
        this.loggerContext = loggerContext;
      }



### 三、logger.info("msg:{}", message)做了哪些事

- Logger几个重要的属性：

    /**
       * The parent of this category. All categories have at least one ancestor
       * which is the root category.
       */
      transient private Logger parent;
    
      /**
       * The children of this logger. A logger may have zero or more children.
       */
      transient private List<Logger> childrenList;
    //存放被绑定的Appender列表
    private transient AppenderAttachableImpl<ILoggingEvent> aai;
    



-    以此logger为开始输出日志， 如果当前logger的additivity为true，则依次向上输出日志，输出过程如下：

1.     //遍历logger输出
       for (Logger l = this; l != null; l = l.parent) {
         writes += l.appendLoopOnAppenders(event);
         if (!l.additive) {
           break;
         }
       }
       //如果当前logger有指定Appender则输出，否则返回0
       private int appendLoopOnAppenders(ILoggingEvent event) {
           if (aai != null) {
             return aai.appendLoopOnAppenders(event);
           } else {
             return 0;
           }
         }
       
       /**
         * Call the <code>doAppend</code> method on all attached appenders.
         * 每个logger可以指定多个Appender，Appender调用doAppend()方法
         */
         public int appendLoopOnAppenders(E e) {
           int size = 0;
             for (Appender<E> appender : appenderList) {
               appender.doAppend(e);
               size++;
             }
           return size;
         }
       
       //最终调用LayoutWrappingEncoder的doEncode方法输出
       public void doEncode(E event) throws IOException {
           String txt = layout.doLayout(event);
           outputStream.write(convertToBytes(txt));
           if (immediateFlush)
             outputStream.flush();
         }
       > 

### 日志框架切换架构图：
![日志框架切换架构图](https://www.slf4j.org/images/concrete-bindings.png)