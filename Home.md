Welcome to the web-service-play wiki!

# TODO
## increase Spring version
http://blog.codeleak.pl/2015/09/override-spring-framework-version-in.html

springVersion=4.3.14.RELEASE

```
configurations.all {
    resolutionStrategy.eachDependency { DependencyResolveDetails details ->
        if (details.requested.group == 'org.springframework') {
            details.useVersion "${springVersion}"
        }
    }
}
```

## swagger
http://www.baeldung.com/swagger-2-documentation-for-spring-rest-api  
https://springframework.guru/spring-boot-restful-api-documentation-with-swagger-2/ 
management.context-path=/management-ui   