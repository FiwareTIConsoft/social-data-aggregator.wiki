##OVERVIEW
The consumer tw tot provide a count on tweets, retweets, reply  on geo and hashtags based criteria for a user defined time interval. 
There are two versions of this module:
* Stream
* Batch

##Configuration
The confs/consumers/consumer-tw-tot folder contains the following files:

###dao_impl.conf
A properties file with the properties needed from the ConsumerTwTotDao implementation. If you use the **ConsumerTwTotDaoDefaultImpl** you can leave this file blank.
log4j.properties
the properties for log4j. Set where you want the connector log. Edit this file following your needs.

###twstats-tot-tw.cfg.xml
configuration file for hibernate. Edit it if you compiled the GE with the ConsumerTwTotDao default implementation. If you provide a different implementation you can leave this file as is or delete it.

Edit the following fields with your database configuration:
```
<property name="connection.url"></property>
<property name="connection.username"> </property>
<property name="connection.password"> </property>
```
You can find the sql code to create the consumer-tw-tot tables needed to store analytics result  in social-data-aggregator/data_model in the project directory. 

###bus_impl.conf
This is the configuration file for the internal bus. By default is filled with apache Kafka configurations. If you want to use a different implementation please follow these steps:

1. Create a Java class that  implements the BusConnection interface
2. Set the properties you need for your implementation into the bus_impl.conf file
3. Put the path to your implementation as the value for the property busConnImplClass into the **TwTotConsumerProps.properties** file (e.g “com.mypackage.MyImplClass”)

###TwTotConsumerProps.properties:

####COMMONS CONFIGURATIONS:
| Key Name | Optional | Description |
| -------- | -------- | -------- |
| roundPos | NO   | Decimal position on which round the latitude and longitude provided in case of geoLoc tweet (i.e. roundPos=3 , latitude=17.87654 -> latitude=17.876) |
| daoImplClass | NO   | Java class that implements the ConsumerTwTotDao interface for the connection to the storage (default value: com.tilab.ca.sda.consumer.tw.tot.dao.ConsumerTwTotDaoDefaultImpl) |

####BATCH CONFIGURATIONS:
| Key Name | Optional | Description |
| -------- | -------- | -------- |
| defaultInputDataPath| NO   | Default Folder (on distributed filesystem) that contains input data for the batch app (can be override from the command line) |
| minPartitions | YES   | Min number of partitions for the input file (default 1) |

####STREAM CONFIGURATIONS:
| Key Name | Optional | Description |
| -------- | -------- | -------- |
| keyHt | NO   | topic key for statuses containing  hashTags (Default ht) |
| keyGeo | NO   | topic key for statuses with geo location (Default geo) |
| defaultRoundMode | NO   | On which time field round to group values (allowed values for this property are: min,hour,day) |
| granMin | YES | **Valid only if round mode is min.** Granularity, if you want to group tweets in minute intervals (e.g gran=5 will group by 5 minutes -> the number of tweets in 5 minutes) |
| numMaxCore | NO   | Number of cores to associate to this application (in case you have to run multiple streaming application) |
| checkpointDir | NO   | Directory where spark will save this application  checkpoints |
| sparkBatchDurationMillis | NO   | Duration of the batch (in milliseconds). It is the basic interval at which the system with receive the data in batches |
| sparkCleanTTL| NO   | Duration (seconds) of how long Spark will remember any metadata (stages generated, tasks generated, etc.). Periodic cleanups will ensure that metadata older than this duration will be forgotten. |
| twTotWindowDurationMillis | NO   | Duration of the window. Both the window duration and the slide duration must be multiples of the batch interval. Data window on which analysis will be made. |
| twTotWindowSlidingIntervalMillis | NO   | Window sliding interval. The interval at which the window will slide or move forward. (set equal to the twTotWindowDurationMillis to avoid unexpected behaviour ) |
| busConnImplClass | NO   | Java class that implements the BusConnection interface for the interconnection with the internal stream bus (default: com.tilab.ca.sda.consumer.utils.stream.BusConnectionKafkaImpl) |
