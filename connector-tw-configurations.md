# SETTING UP CONNECTOR-TW

## CONFIGURATIONS

Under the folder *sda\confs\connector-tw* you will find 3 configuration files:

* **log4j.properties:** the properties for log4j. Set where you want the connector log. Edit this file following your needs.
* **twstats.cfg.xml**: configuration file for hibernate. Edit it if you compiled the GE with the DAO default implementation. If you provide a different implementation you can leave this file as is or delete it.
Edit the following fields with your database configuration:
```
<property name="connection.url"></property>
<property name="connection.username"> </property>
<property name="connection.password"> </property>
```
You can find the model of the default DAO in social-data-aggregator/data_model in the project directory.

* **TwStreamConnector.properties:**
** **Twitter Configurations:** In this section of the configuration file there are all the properties regarding the connection with Twitter:

| Key Name | Optional | Description |
| -------- | -------- | -------- |
| twConsumerKey   | NO   | Consumer Key of the twitter application |
| twConsumerSecret   | NO   | Consumer Secret of the twitter application |
| twToken   | NO   | User token |
| twTokenSecret   | NO   | User token secret |
