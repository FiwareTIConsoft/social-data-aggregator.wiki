## OVERVIEW
The consumer gra provides a per gender count on tweets, retweets, reply  on geo and hashtags based criteria for a user defined time interval. 
There are two versions of this module:
* Stream
* Batch

## Configuration
The confs/consumers/consumer-gra folder contains the following files:

### dao_impl.conf
A properties file with the properties needed from the GraConsumerDao implementation. If you use the **GraConsumerDaoFileImpl** you need to provide a path on which save the data by editing the property *graOutputFilesPath*.
If you prefere to save data on db there is a built in class implementation to save on dbms called *GraConsumerDaoHibImpl*. To switch to this implementation you need to edit the property *daoImplClass* on *GraConsumer.properties* file. In this case the *dao_impl.conf* file can be left blank but some configurations are needed on

### gender-consumer-tw.cfg.xml

This file contains the configurations (connection url,username,password...) needed from *GraConsumerDaoHibImpl* to work properly.

```
<property name="connection.url">jdbc:mysql://localhost/twstats</property>

        <property name="connection.username"></property>

        <property name="connection.password"></property>



        <property name="connection.driver_class">com.mysql.jdbc.Driver</property>

        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>

        <property name="current_session_context_class">thread</property>

        <property name="transaction.factory_class">org.hibernate.transaction.JDBCTransactionFactory</property>
```
You can find the sql code to create the consumer-gra tables needed to store analytics result  in social-data-aggregator/data_model in the project directory. 

### log4j.properties
the properties for log4j. Set where you want the connector log. Edit this file following your needs.

### bus_impl.conf
This is the configuration file for the internal bus. By default is filled with apache Kafka configurations. If you want to use a different implementation please follow these steps:

1. Create a Java class that  implements the BusConnection interface
2. Set the properties you need for your implementation into the bus_impl.conf file
3. Put the path to your implementation as the value for the property busConnImplClass into the **GraConsumer.properties** file (e.g “com.mypackage.MyImplClass”)

### GraConsumer.properties:

#### Common configurations
| Key Name | Optional | Description |
| -------- | -------- | -------- |
| roundPos | NO   | Decimal position on which round the latitude and longitude provided in case of geoLoc tweet (i.e. roundPos=3 , latitude=17.87654 -> latitude=17.876) |
| daoImplClass | NO   | Java class that implements the ConsumerTwTotDao interface for the connection to the storage (default value: com.tilab.ca.sda.gra_consumer_dao.GraConsumerDaoFileImpl) |

#### GRA Configurations
For GRA configurations please follow the guidelines provided on wiki page **Consumer GRA**.

#### STREAM CONFIGURATIONS:

| Key Name | Optional | Description |
| -------- | -------- | -------- |
| keyRaw | NO   | topic key for statuses raw (tweets as sent from twitter)|
| defaultRoundMode | NO   | On which time field round to group values (allowed values for this property are: min,hour,day) |
| granMin | NO | Granularity in minutes (has to be the equivalent in minutes of the window duration) |
| numMaxCore | NO   | Number of cores to associate to this application (in case you have to run multiple streaming application) |
| checkpointDir | NO   | Directory where spark will save this application  checkpoints |
| sparkBatchDurationMillis | NO   | Duration of the batch (in milliseconds). It is the basic interval at which the system with receive the data in batches |
| sparkCleanTTL| NO   | Duration (seconds) of how long Spark will remember any metadata (stages generated, tasks generated, etc.). Periodic cleanups will ensure that metadata older than this duration will be forgotten. |
| twTotWindowDurationMillis | NO   | Duration of the window. Both the window duration and the slide duration must be multiples of the batch interval. Data window on which analysis will be made. |
| twTotWindowSlidingIntervalMillis | NO   | Window sliding interval. The interval at which the window will slide or move forward. (set equal to the twTotWindowDurationMillis to avoid unexpected behaviour ) |
| busConnImplClass | NO   | Java class that implements the BusConnection interface for the interconnection with the internal stream bus (default: com.tilab.ca.sda.consumer.utils.stream.BusConnectionKafkaImpl) |