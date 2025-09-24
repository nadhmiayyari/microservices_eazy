using liquibase 


spring.liquibase.enabled: true
spring.liquibase.change-log: classpath:db/changelog/db.changelog-master.yaml  #Example for YAML
#spring.liquibase.change-log: classpath:db/changelog/db.changelog-master.xml  #Example for XML


if you use yaml 
databaseChangeLog:
 -include:
    file: classpath:schema.sql
when using xml

<!-- if you used xml -->
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd">
<include file="classpath:schema.sql"/>
<include file="classpath:db/changelog/changes/add_email_to_customer.sql"/>
</databaseChangeLog>
