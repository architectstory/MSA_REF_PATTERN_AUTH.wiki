## build.gradle
``` java
bootJar {
    archiveFileName = 'MSA_REF_BIZ_ORDER.jar'
}
configurations {
    all {
        exclude group: 'org.springframework.boot', module: 'spring-boot-starter-logging'
    }
}
dependencies {

    //Spring MVC
    implementation 'org.springframework.boot:spring-boot-starter-web'

    //JPA
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    //h2db
    runtimeOnly 'com.h2database:h2:2.2.224'

    //lombok
    implementation 'org.projectlombok:lombok:1.18.26'
    annotationProcessor 'org.projectlombok:lombok:1.18.26'

    //logging
    implementation 'org.springframework.boot:spring-boot-starter-log4j2'

    //swagger
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.1.0'
    implementation 'org.hibernate.validator:hibernate-validator:8.0.0.Final'

    /** ================ 1 Authentication Adapter ================ */
    //Authentication
    implementation project(':MSA_REF_AUTH')
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
}
```

## application.yml
``` java 
server:
  port: 8081
  tomcat:
    relaxed-query-chars: "[,]"

keycloak:
  base-url: http://localhost:8080/realms/msa-demo-realm

spring:
  application:
    name: MSA_REF_BIZ_ORDER
  mvc:
    pathmatch:
      matching-strategy: ant_path_matcher

  datasource:
    hikari:
      jdbc-url: jdbc:h2:mem:MSA;DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=2500;AUTOCOMMIT=OFF;DATABASE_TO_UPPER=true;
      username: sa
      password:
      driver-class-name: org.h2.Driver
      maximum-pool-size: 10
      connection-timeout: 30000 #30sec
      idle-timeout: 600000
      max-lifetime: 1800000
      pool-name: HikariCP
      read-only: false
      connection-test-query: select 1
  h2:
    console:
      enabled: true
      path: /h2console
      settings:
        web-allow-others: true
        trace: false
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    defer-datasource-initialization: true

  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: msa-order
            scope: openid
        provider:
          keycloak:
            issuer-uri: ${keycloak.base-url}
            user-name-attribute: preferred_username
            token-uri: ${keycloak.base-url}/protocol/openid-connect/token
      resourceserver:
        jwt:
          issuer-uri: ${keycloak.base-url}

#logging
logging:
  config: classpath:log4j2.xml
  level:
    org:
      springframework:
        security: info

#openapi-swagger
springdoc:
  version: v1.0.0
  packages-to-scan: com.samsungsds.msa
  swagger-ui:
    enabled: true
    path: /swagger-ui.html
    try-it-out-enabled: false
    filter: false
    syntax-highlight:
      activated: true
    operations-sorter: method
    tag-sorter: alpha
  api-docs:
    path: /api-docs
    groups:
      enabled: true
    cache:
      disabled: true
    default-consumes-media-type: application/json:charset=UTF-8
    default-produces-media-type: application/json:charset=UTF-8

msa:
  security:
    ignoring:
      urlAntPatterns: /swagger-ui/**,/api-docs/**,/h2console/**,/authentication/v1/**
    authorizeHttpRequest:
      roleUrlMappings:
       - role: msa_admin
         urlPattern: /rest/api/v1/order/
         method: POST
       - role: msa_admin,msa_user
         urlPattern: /rest/api/v1/order/
         method: GET
```

## AuthenticationAdapterConfig
``` java 
package com.samsungsds.msa.biz.order.application.adapter;

import com.samsungsds.msa.auth.adapter.AuthenticationAdapter;
import com.samsungsds.msa.auth.adapter.Oauth2AuthenticationAdapterImpl;
import com.samsungsds.msa.auth.oauth2.Oauth2Request;
import com.samsungsds.msa.biz.order.MsaRefBizOrderApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@ComponentScan(basePackageClasses = MsaRefBizOrderApplication.class)
public class AuthenticationAdapterConfig {

    @Bean
    SecurityFilterChain initiateAuthentication(Oauth2Request oauth2Request) throws Exception {
        AuthenticationAdapter<Oauth2Request, SecurityFilterChain> authenticationAdapter
                = new Oauth2AuthenticationAdapterImpl();

        return authenticationAdapter.initiateAuthentication(oauth2Request);
    }
}

```

## OpenApiConfig
``` java
package com.samsungsds.msa.biz.order.application.adapter;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.enums.SecuritySchemeIn;
import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
import io.swagger.v3.oas.annotations.info.Info;
import io.swagger.v3.oas.annotations.security.SecurityRequirement;
import io.swagger.v3.oas.annotations.security.SecurityScheme;

@OpenAPIDefinition(
        info = @Info(
                title = "OpenApi Specification - MSA ORDER Service"
                ,description = "OpenApi Description for MSA Order Service"
                , version = "1.0")
                , security = {@SecurityRequirement(name = "bearerAuth")})
@SecurityScheme(
        name = "bearerAuth"
        , description = "JWT Auth Access Token"
        , scheme = "bearer"
        , type = SecuritySchemeType.HTTP
        , bearerFormat = "JWT"
        , in = SecuritySchemeIn.HEADER)
public class OpenApiConfig {
}
```