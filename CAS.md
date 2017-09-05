## Online Repository
https://github.com/apereo/cas

## OWF

### Proxy Handler
Need to add the following to "authenticationManager" bean in webapps/cas/WEB-INF/deployerConfigContext.xml:

     <entry key-ref="proxyAuthenticationHandler" value-ref="proxyPrincipalResolver"/>

### Proxy Policy
Replace the poxy policy in HTTPSandIMAPS-10000001.json to the following:

    "proxyPolicy" : {
      "@class" : "org.jasig.cas.services.RegexMatchingRegisteredServiceProxyPolicy",
      "pattern" : "^(https|imaps)://.*" 
    },