---
title: Authenticate an Apache Pulsar Java producer
sidebar_label: Apache Pulsar
description: Use a Casdoor application to authenticate a Java producer to an Apache Pulsar broker with OAuth 2.0 and OpenID Connect.
keywords: [Apache Pulsar, Java, OAuth 2.0, OpenID Connect, client credentials]
authors: ["2532249744"]
---

<!--
Copyright 2026 The Casdoor Authors. All Rights Reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

A Java producer can connect to Apache Pulsar without signing in a user. The client exchanges its Casdoor application credentials for an access token. The broker validates the token with OpenID Connect (OIDC) and uses its subject as the Pulsar role.

For browser sign-in to the management console, see [Pulsar Manager](/docs/integration/java/Pulsar-manager).

---

#### Learning outcomes

- Configure a Casdoor application for a Java producer.
- Let the broker verify the issuer and audience of the access token.
- Check that the producer can open an existing topic without sending a message.

#### What you need

- A [Casdoor server](/docs/basic/server-installation) that both the client and the broker can reach over HTTPS. This guide uses the global issuer.
- A Pulsar 4.0.x test cluster with Transport Layer Security (TLS), an existing test topic, and access to the broker configuration.
- Java 21 and a Maven project. The example uses the Pulsar Java client 4.0.15.

---

## Configure the Casdoor application

1. In the Casdoor admin console, create a [dedicated application](/docs/application/overview) for the producer. Leave **Is shared** off.
1. Under **Grant types**, enable [Client credentials](/docs/how-to-connect/oauth#client-credentials-grant). Allow only the grants the application needs.
1. Set **Token format** to **JWT** and **Token signing method** to **RS256**. Under **Token cert**, select an [RSA certificate](/docs/cert/overview) and save the application.
1. Open the [discovery document](/docs/how-to-connect/oidc-client) at `https://<your-casdoor-host>/.well-known/openid-configuration`. Record the exact `issuer` value. The client uses `token_endpoint` and the broker uses `jwks_uri` to fetch public keys.
1. Record the **Client ID**. With this non-shared application and no resource parameter, Casdoor uses the client ID as the access token audience.
1. On the producer host, create a credentials file outside your repository. Restrict read access to the producer account and replace the placeholders with the application's **Client ID** and **Client secret**.

   ```json
   {
     "type": "client_credentials",
     "client_id": "<client-id>",
     "client_secret": "<client-secret>"
   }
   ```

## Configure the Pulsar broker

1. In `conf/broker.conf`, configure the [Pulsar OIDC provider](https://pulsar.apache.org/docs/4.0.x/security-openid-connect/). Replace `<issuer>` with the issuer URL and `<client-id>` with the client ID. Preserve any providers and audiences that the cluster already needs.

   ```properties
   authenticationEnabled=true
   authenticationProviders=org.apache.pulsar.broker.authentication.oidc.AuthenticationProviderOpenID
   openIDAllowedTokenIssuers=<issuer>
   openIDAllowedAudiences=<client-id>
   openIDRoleClaim=sub
   ```

1. Check that the broker's own clients can authenticate before you restart the broker. Apply the configuration to each broker.
1. If the cluster enforces [authorization](https://pulsar.apache.org/docs/4.0.x/security-authorization/), grant the role in the `sub` claim permission to produce on the test topic. For the client credentials grant, that role is the application ID, in the form `<owner>/<application-name>`. It is distinct from the client ID in `aud`.

## Connect the Java producer

1. Add the following dependency to the `dependencies` section of `pom.xml`.

   ```xml
   <dependency>
     <groupId>org.apache.pulsar</groupId>
     <artifactId>pulsar-client</artifactId>
     <version>4.0.15</version>
   </dependency>
   ```

1. Set these environment variables for the producer process.

   | Variable | Value |
   | --- | --- |
   | `CASDOOR_ISSUER` | The exact `issuer` URL from discovery |
   | `CASDOOR_CREDENTIALS` | The local path to the credentials file |
   | `PULSAR_SERVICE_URL` | The TLS service URL, such as `pulsar+ssl://broker.example.com:6651` |
   | `PULSAR_TOPIC` | An existing topic, such as `persistent://public/default/casdoor-test` |

1. Save the following code as `src/main/java/CasdoorProducer.java`. The [Pulsar OAuth 2.0 client](https://pulsar.apache.org/docs/4.0.x/security-oauth2/) discovers the token endpoint and requests the token.

   ```java
   import java.net.URI;
   import java.nio.file.Path;
   import org.apache.pulsar.client.api.Authentication;
   import org.apache.pulsar.client.api.Producer;
   import org.apache.pulsar.client.api.PulsarClient;
   import org.apache.pulsar.client.impl.auth.oauth2.AuthenticationFactoryOAuth2;

   public class CasdoorProducer {
       static Authentication authentication(URI issuer, Path credentials) throws Exception {
           if (!"https".equals(issuer.getScheme())) {
               throw new IllegalArgumentException("Use the HTTPS issuer from Casdoor discovery");
           }
           return AuthenticationFactoryOAuth2.clientCredentialsBuilder()
                   .issuerUrl(issuer.toURL())
                   .credentialsUrl(credentials.toRealPath().toUri().toURL())
                   .build();
       }

       public static void main(String[] args) throws Exception {
           URI issuer = URI.create(System.getenv("CASDOOR_ISSUER"));
           Path credentials = Path.of(System.getenv("CASDOOR_CREDENTIALS"));
           String broker = System.getenv("PULSAR_SERVICE_URL");
           if (!broker.startsWith("pulsar+ssl://")) {
               throw new IllegalArgumentException("Use the Pulsar TLS service URL");
           }
           try (PulsarClient client = PulsarClient.builder()
                   .serviceUrl(broker)
                   .enableTlsHostnameVerification(true)
                   .authentication(authentication(issuer, credentials))
                   .build();
                Producer<byte[]> producer = client.newProducer()
                   .topic(System.getenv("PULSAR_TOPIC"))
                   .create()) {
               System.out.println("Producer ready for " + producer.getTopic());
           }
       }
   }
   ```

## Verify the result

1. From your Maven project, run the producer.

   ```shell
   mvn compile org.codehaus.mojo:exec-maven-plugin:3.5.0:java "-Dexec.mainClass=CasdoorProducer"
   ```

1. Look for `Producer ready for` followed by your topic name. The program opens and closes a producer without publishing a message.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Casdoor returns `invalid_client` | Check the credentials file and the application's active secret. |
| The broker rejects the token | Match `openIDAllowedTokenIssuers` to `iss` and `openIDAllowedAudiences` to `aud`. Check that the broker can fetch the public key identified by `kid` from `jwks_uri`. |
| The producer lacks permission | Check the topic's produce permission for the application ID in `sub`. Authentication alone does not grant topic access. |
