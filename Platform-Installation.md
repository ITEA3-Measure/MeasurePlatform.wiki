# Prerequired
The Measure Platform can be executed in Linux or Windows system indifferently.To be executed the platform reaquired the installotion of  a MySQL database, Elasticsearch, Kibana and Java 1.8.

## MySQL Installation

* Download MySQL Community Server 5.7 or above : https://dev.mysql.com/downloads/mysql/
* Install MySQL using the folloing instruction : https://dev.mysql.com/doc/refman/5.7/en/installing.html
* Create an new database named "measureplatform".

## Elasticsearch Installation

* Downloade Elasticsearch v 5.4 or above (as zip): https://www.elastic.co/downloads/elasticsearch
* Uzip the application in your tool directory.

## Kibana Installation

* Downloade Kibana v 5.4 or above (as zip): https://www.elastic.co/downloads/kibana
* Uzip the application in your tool directory.

## Java 1.8 Installation
* Download and install the jdk8 in youe environment :http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

# Download the Platform

* Download the last released version of the MeasurePlatform : https://github.com/ITEA3-Measure/MeasurePlatform/releases
* Uzip the platform in your tool directory.

# Configure the platform

Edit the application.properties file :

## General Properties

Property| Description | Default Value
------------------------- | -------------|-------------
**spring.datasource.url** | JDBC  URL of the database ex: "jdbc:mysql://"+ ip of computer in which is installed MySQL +"/" +  database name.|jdbc:mysql://localhost/measureplatform
**spring.datasource.username**| Loign MySQL.|root
**spring.datasource.password**|Password MySQL.|root
**spring.datasource.driver-class-name**|Driver JDBC for MySQL|com.mysql.jdbc.Driver
**measure.repository.path**|Past of an empty directory which will be used to store upladed measures.| c:/MeasurePlatform/storage
**measure.kibana.adress**|Ip Adress of the Kibana istallation.|localhost:5601
**server.port**|Port of the MeasurePlatform web application |80


## Mail Server configuration
In order to register new users, you have to configure a mail server.

Property| Description | Default Value
-------| --------|-----
spring.mail.host|Url of the mail service|smtp.gmail.com
spring.mail.port|Port of the mail service|587
spring.mail.username|Login of the mail account|
spring.mail.password|Password of the mail account|
spring.mail.protocol|mail protocole|smtp
spring.mail.tls|-|true
spring.mail.properties.mail.smtp.auth|-|true
spring.mail.properties.mail.smtp.starttls.enable|-|true
spring.mail.properties.mail.smtp.ssl.trust=|-|smtp.gmail.com

# Start the Platform
1. **Start MySQL**
1. **Start Elasticsearch :** ./elasticsearch-5.4.0/bin/elasticsearch
1. **Start Kibana:**./kibana-5.4.0/bin/kibana
1. **Start the Measure platform :** java -jar measure-platform-0.0.1-SNAPSHOT.jar


To access to the platform : http://localhost:80/#/