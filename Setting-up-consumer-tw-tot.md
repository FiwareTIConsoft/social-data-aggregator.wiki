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

