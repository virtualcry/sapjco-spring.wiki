* ### Annotations
  * #### Type of bean (similar with `@Service`)
    * `@JCoComponent`
    * `@JCoListener` `@JCoFunctionHandler`
  * #### JCoBean scanning (similar with `@ComponentScan`)
    * `@JCoComponentScans` `@JCoComponentScan`
  
* ### Tags
  * #### Definition of scanning packages for `@JCoComponent`
      * ` <jco:component-scan base-package="cn.gitlab.virtualcry.jcospring.sample" />`

* ### Configurations
  * #### `JCoSettings.java`
      | Property | Meanings | Example value |
      |:---|:---|:---|
      | ashost            | server host                         | 192.168.1.13
      | sysnr             | value from Tcode: `SMGW`            | 00
      | client            | server environment num              | 130
      | user              | user                                | virtualcry
      | password          | password                            | **********
      | pool-capacity     | max connections                     | 20
      | peak-limit        | max connection threads              | 10
      | language          | language                            | EN
      | gateway-host      | value from Tcode: `SMGW`            | 192.168.1.13
      | gateway-service   | value from Tcode: `SMGW`            | sapgw00
      | program-id        | value from Tcode: `SM59`            | JAVA_JCO
      | connection-count  | number of connections               | 20

* ### Changes since `3.2.2`
  * #### `@JCoComponent` inherits `@Component`
      * Use `@ComponentScan` instead of `@JCoComponentScan`
      * Use `<context:component-scan />` instead of `<jco:component-scan />`
       