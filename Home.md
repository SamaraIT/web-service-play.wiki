Welcome to the web-service-play wiki!

# TODO
## Aspect-Oriented Programming in Spring Boot Part 2: Spring JDK Proxies vs CGLIB vs AspectJ
https://www.credera.com/blog/technology-insights/open-source-technology-insights/aspect-oriented-programming-in-spring-boot-part-2-spring-jdk-proxies-vs-cglib-vs-aspectj/   
put 
`@EnableAspectJAutoProxy(proxyTargetClass=true)`
on main class

## verify transaction behaviour
logging.level.org.springframework.transaction.interceptor=TRACE  

https://spring.io/guides/gs/managing-transactions/  
Spring Boot will detect spring-jdbc on the classpath and h2 and will create a DataSource and a JdbcTemplate for you automatically. Because such infrastructure is now available and you have no dedicated configuration, a DataSourceTransactionManager will also be created for you: this is the component that intercepts the @Transactional annotated method.

You can also use spring-boot-starter-actuator to list your beans created in your context and you will find it
bean": "transactionManager"