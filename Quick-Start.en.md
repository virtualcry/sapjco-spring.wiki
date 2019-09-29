### Use Sapjco-Spring Framework
```java
@EnableJCo
@Configuration
public class CuxJCoConfiguration {

}

```
### Get RFC connection factory
```java
/**
 *  get connectionFactory. Also you can get it from `JCoConnectionFactoryProvider.class`.
 *  e.g. `JCoConnectionFactoryProvider.getSingleton().getIfAvailable()`
 */
@Resource
private JCoConnectionFactory connectionFactory; 
```

### Create RFC server & start it
```java
// settings
JCoSettings settings = JCoSettings.builder()
  .ashost("192.168.0.50")
  .sysnr("00")
  .client("120")
  .user("ZCALLRFC")
  .password("123456789")
  .language("ZH")
  .poolCapacity("20")
  .peakLimit("10")
  .gatewayHost("192.168.0.50")
  .gatewayService("sapgw00")
  .programId("JAVA_JCO_SRM")
  .build();

// server
JCoServer server = connectionFactory.createServer("testServer", settings);

// start
server.start();
```


### Create RFC client & invoke sap function
```java
// settings
JCoSettings settings = JCoSettings.builder()
  .ashost("192.168.0.50")
  .sysnr("00")
  .client("120")
  .user("ZCALLRFC")
  .password("123456789")
  .language("ZH")
  .poolCapacity("20")
  .peakLimit("10")
  .build();

// client
JCoClient client = connectionFactory.createClient("testClient", settings);

// invoke sap function
client.invokeSapFunc(
  "FUNCTION_NAME",  // sap function name
  (importParameter, tableParameter, changingParameter) -> { },  // before request handle
  response -> { }   // response result handle
);
```

### Create SAP function handler ( SAP → JAVA )
* Class should implement interface  `FunctionInvokeHandler`
* Declare `@JCoFunctionHandler("SAP_FUNCTION_NAME")`
* In this way **the SAP function `SAP_FUNCTION_NAME` should be defined in SAP**
```java
@JCoFunctionHandler("SAP_FUNCTION_NAME")
public class Demo_FunctionHandler implements FunctionInvokeHandler {

    @Override
    public void handleRequest(JCoServerContext ctx, JCoFunction function) 
            throws AbapException, AbapClassException {
        
        // TODO logic handle
        
    }
}
```

Also you can **defined the SAP function in JAVA** if you want. 
* Class should implement interface `DynamicFunctionHandler`
```java
@JCoFunctionHandler("SAP_FUNCTION_NAME")
public class Demo_FunctionHandler implements DynamicFunctionHandler, FunctionInvokeHandler {

    @Override
    public JCoFunctionTemplate registerSapFunc() {

        // TODO register function

//        return JCo.createFunctionTemplate(
//                "SAP_FUNCTION_NAME", imports, exports, changing, tables, exceptions);

    }

    @Override
    public void handleRequest(JCoServerContext ctx, JCoFunction function)
            throws AbapException, AbapClassException {

        // TODO logic handle

    }

}
```

### Create error listener
Here's the default listener
* Class should implement interface `JCoServerErrorListener`
* Declare `@JCoListener`
```java
@JCoListener
public class DefaultJCoErrorListener implements JCoServerErrorListener {

    private static final Log logger =
            LogFactory.getLog(DefaultJCoErrorListener.class);


    @Override
    public void serverErrorOccurred(JCoServer server, String connectionId,
                                    JCoServerContextInfo serverCtx, Error error) {

        logger.error("Error on JCoServer: [" +
                server.getProgramID() + "] | Connection: [" + connectionId + "]", error);


    }
}
```

### Create exception listener
Here's the default listener
* Class should implement interface `JCoServerExceptionListener`
* Declare `@JCoListener`
```java
@JCoListener
public class DefaultJCoExceptionListener implements JCoServerExceptionListener {

    private static final Log logger =
            LogFactory.getLog(DefaultJCoExceptionListener.class);


    @Override
    public void serverExceptionOccurred(JCoServer server, String connectionId,
                                        JCoServerContextInfo serverCtx, Exception ex) {

        logger.error("Error on JCoServer: [" +
                server.getProgramID() + "] | Connection: [" + connectionId + "]", ex);


    }
}
```

### Create state changed listener
Here is the default listener
* Class should implement interface `JCoServerStateChangedListener`
* Declare `@JCoStateChangedListener`
```java
@JCoListener
public class DefaultJCoStateChangedListener implements JCoServerStateChangedListener {

    private static final Log logger =
            LogFactory.getLog(DefaultJCoStateChangedListener.class);


    @Override
    public void serverStateChangeOccurred(JCoServer server,
                                          JCoServerState oldState, JCoServerState newState) {

        logger.info("StateChange on JCoServer: [" +
                server.getProgramID() + "] | State: [" + oldState + "] ==> [" + newState + "]");


    }
}
```

