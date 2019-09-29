### 使用Sapjco-Spring框架
```java
@EnableJCo
@Configuration
public class CuxJCoConfiguration {

}

```
### 获取RFC连接工厂
```java
/**
 *  get connectionFactory. Also you can get it from `JCoConnectionFactoryProvider.class`.
 *  e.g. `JCoConnectionFactoryProvider.getSingleton().getIfAvailable()`
 */
@Resource
private JCoConnectionFactory connectionFactory; 
```

### 创建RFC服务端并进行启动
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


### 创建RFC客户端并进行函数调用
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

### 创建RFC函数回调处理类 ( SAP → JAVA )
* 处理类必须实现接口 `FunctionInvokeHandler`
* 声明处理的RFC函数名称 `@JCoFunctionHandler("SAP_FUNCTION_NAME")`
* 通过上述方式，**RFC函数`SAP_FUNCTION_NAME`必须先在SAP系统进行定义声明**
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

同时，也允许**在JAVA里动态定义RFC函数**（不推荐）
* 处理类必须实现接口`DynamicFunctionHandler`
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

### 创建服务端错误监听器
以下是默认的服务端错误监听器
* 类必须实现接口`JCoServerErrorListener`
* 声明类型`@JCoListener`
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

### 创建服务端异常监听器
以下是默认的服务端异常监听器
* 类必须实现接口`JCoServerExceptionListener`
* 声明类型`@JCoListener`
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

### 创建服务端状态监听器
以下是默认的服务端状态监听器
* 类必须实现接口`JCoServerStateChangedListener`
* 声明类型`@JCoStateChangedListener`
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

