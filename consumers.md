# CONSUMERS
Consumers are modules that retrieve from the storage raw data collected by the connectors or from the internal stream bus and produces different kind of analytics from gathered data.

Examples of analytics provided from the Social Data Aggregator are:
* **Basic Aggregations:** calculation of the ppm (posts per minute) or number of posts in a time range, grouped by keywords or belonging to specific geo located areas, to recognize trending topics ([consumer-tw-tot](https://github.com/FiwareTIConsoft/social-data-aggregator/wiki/Setting-up-consumer-tw-tot)).
* **Gender Recognition:** this feature is useful for social networks that don’t provide information about the gender of the user (twitter for example). Recognizing a user gender from his profile is a challenging task.
* **Sentiment Analysis:** sentiment analysis aims to determine the attitude of a commenter upon a specific topic. It is used by the SDA to infere the mood of users with respect to a monitored topic. 

By subscribing to a target topic and looking for a particular key, consumers can retrieve only the information that they really need, discarding any data when not relevant to their analytics. Result data can be saved on storage rather then re-injected to the internal bus to be processed from other consumers capable of other types of analytics. 
