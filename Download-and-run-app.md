# SQLMinus

<img alt="Screenshot 2025-07-17 at 1 20 13 PM" src="https://github.com/user-attachments/assets/0e00ebf5-be1a-4e7e-99a3-7b11a7d6c014" />

## Prerequisite (Install Java 17)

Download and install [Temurin](https://adoptium.net/installation) or any other JDK available for your OS. Only Java versions 17 and above are supported.

## Download SQLMinus

<img width="275" height="92" alt="image" src="https://github.com/user-attachments/assets/e8ae5703-9d8c-422c-815d-b8be0316e389" />

Download the latest jar from [release page](https://github.com/ElbinP/SQLMinus/releases).

### MacOS

Since the jar is not signed, MacOS will not allow the application to run. To override the security check

* Double click on the jar, you will see the below error.

<img width="315" height="309" alt="image" src="https://github.com/user-attachments/assets/ccaa258b-e282-477b-86d6-a8e6dedc6b49" />

Click "Done" and close the error.

* Go to System Settings -> Privacy & Security

<img width="721" height="288" alt="image" src="https://github.com/user-attachments/assets/2b7fecef-74ab-4875-8e55-0b2df57d4fe7" />

Click "Open anyway" against the entry for the jar.

<img width="289" height="370" alt="image" src="https://github.com/user-attachments/assets/6628f60a-d97b-46aa-befe-43564dc5d09f" />

Click "Open anyway"


<img width="298" height="363" alt="image" src="https://github.com/user-attachments/assets/800c9d71-8e1f-4d6f-8c5c-b3c359ea621a" />

Provide password or use Touch ID

## Connecting to Presto

#### Download Presto JDBC jar

Download the [Presto JDBC jar](https://repo1.maven.org/maven2/com/facebook/presto/presto-jdbc/0.294/presto-jdbc-0.294.jar). Add it to drivers

<img width="1726" alt="image" src="https://github.com/user-attachments/assets/60bec348-decd-48a9-9c2e-092f4c16284e" />

#### Enter connection details

<img width="1286" height="175" alt="image" src="https://github.com/user-attachments/assets/47b3490d-214f-45c5-83c6-2108df9289b8" />


Connect string : `jdbc:presto://<presto-hostname>:<presto-port>?SSL=true&SSLTrustStorePath=<path-to-jks>&SSLTrustStorePassword=<truststore password>`

User name : Presto user 

Password : Password for the Presto user

JKS : The JKS in the connect string should have the certificate needed to verify the SSL connection to Presto.

