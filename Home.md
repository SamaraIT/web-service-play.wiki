Welcome to the web-service-play wiki!

# TODO
http://blog.codeleak.pl/2015/09/override-spring-framework-version-in.html

springVersion=4.3.14.RELEASE

configurations.all {
    resolutionStrategy.eachDependency { DependencyResolveDetails details ->
        if (details.requested.group == 'org.springframework') {
            details.useVersion "${springVersion}"
        }
    }
}
