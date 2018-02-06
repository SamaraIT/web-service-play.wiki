# CXF Security
https://glenmazza.net/blog/entry/ssl-for-web-services  
https://glenmazza.net/blog/entry/cxf-usernametoken-profile

# Spring Boot HTTPS
https://www.thomasvitale.com/https-spring-boot-ssl-certificate/  
http://www.baeldung.com/x-509-authentication-in-spring-security  
https://malalanayake.wordpress.com/2017/01/28/ssl-configuration-on-spring-boot-application-with-self-signed-certificate/

## SSL certificate/keystore
* jks - java format
* p12 - PKCS12, an industry standard

If you want to create a PKCS12 keystore, and you should, the command is the following:  
$ keytool -genkeypair -alias tomcat -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore service-keystore.p12 -validity 3650

## Distribute the SSL certificate to clients
$ keytool -export -keystore service-keystore.p12 -alias tomcat -file service-public.crt
$ keytool -printcert -file service-public.crt

## application.properties
```
server.port=8443
server.ssl.enabled=true
# The format used for the keystore
server.ssl.key-store-type=PKCS12
# The path to the keystore containing the certificate
server.ssl.key-store=classpath:security/service-keystore.p12
# The password used to generate the certificate
server.ssl.key-store-password=password
# The alias mapped to the certificate
server.ssl.key-alias=tomcat
```

# SSL client
http://zoltanaltfatter.com/2016/04/30/soap-over-https-with-client-certificate-authentication/  
http://javarushi.blogspot.hr/2012/07/consuming-secure-web-services-or-web.html  
Add service-public.crt in cacerts:  
$ keytool -importcert -file service-public.crt -alias tomcat -keystore $JAVA_HOME/jre/lib/security/cacerts

## CertificateException: No name matching localhost found
https://www.mkyong.com/webservices/jax-ws/java-security-cert-certificateexception-no-name-matching-localhost-found/  
```
static {
	    //for localhost testing only
	    javax.net.ssl.HttpsURLConnection.setDefaultHostnameVerifier(
	    new javax.net.ssl.HostnameVerifier(){
	        public boolean verify(String hostname,
	                javax.net.ssl.SSLSession sslSession) {
	            if (hostname.equals("localhost")) {
	                return true;
	            }
	            return false;
	        }
	    });
	}
```

## set the CXF client TLS configuration property "disableCNCheck" to true
http://cxf.apache.org/docs/client-http-transport-including-ssl-support.html

    def setup() {
        JaxWsProxyFactoryBean proxyFactory = new JaxWsProxyFactoryBean()
        proxyFactory.setServiceClass(HelloService.class)
        proxyFactory.setAddress("https://localhost:" + this.port + "/services/hello")
        this.client = (HelloService) proxyFactory.create()

        // consume service over SSL - disableCNCheck
        TLSClientParameters params = new TLSClientParameters()
        params.setDisableCNCheck(true)
        Client sslClient = ClientProxy.getClient(client)
        HTTPConduit http = sslClient.getConduit()
        http.setTlsClientParameters(params)

        this.healthPath = "https://localhost:" + this.port + env.getProperty('management.context-path') + '/health'
    }
