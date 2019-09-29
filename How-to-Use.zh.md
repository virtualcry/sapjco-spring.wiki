* ### 注解
  * #### JCoBean类型（类似`@Service`）
    * `@JCoComponent`
    * `@JCoListener` `@JCoFunctionHandler`
  * #### JCoBean扫描（类似`@ComponentScan`）
    * `@JCoComponentScans` `@JCoComponentScan`
  
* ### XML标签
  * #### `@JCoComponent`的扫描定义
      * ` <jco:component-scan base-package="cn.gitlab.virtualcry.jcospring.sample" />`

* ### 配置
  * #### `JCoSettings.java`
      | 属性名 | 含义 | 示例值 |
      |:---|:---|:---|
      | ashost            | 服务端地址                                 | 192.168.1.13
      | sysnr             | 系统编号（值来自`SMGW`程序）                 | 00
      | client            | 系统环境                                   | 130
      | user              | 用户名                                     | virtualcry
      | password          | 密码                                       | **********
      | pool-capacity     | 最大连接数                                  | 20
      | peak-limit        | 最大连接线程数                               | 10
      | language          | 语言                                       | ZH
      | gateway-host      | 网关地址（值来自`SMGW`程序）                  | 192.168.1.13
      | gateway-service   | 网关监听服务（值来自`SMGW`程序）               | sapgw00
      | program-id        | 连接标识，(值来自`SM59`程序)                  | JAVA_JCO
      | connection-count  | 连接数                                      | 20

* ### `3.2.2`版本后的变更
  * #### `@JCoComponent`继承`@Component`
      * 可使用`@ComponentScan`替代`@JCoComponentScan`
      * 可使用`<context:component-scan />`替代`<jco:component-scan />`
       