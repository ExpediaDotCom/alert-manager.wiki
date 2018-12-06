# Alert Manager (AM) wiki

Welcome to the Alert Manager wiki. 

## Goals

We're creating AM with several goals in mind:

- It should be able **configure alert subscription** rules in an easy manner.
- It should provide integration points to commonly used **notification channels**.
- Alerts received should be **persisted and queryable**. If needed, we should be able to add custom store implementations in a pluggable fashion.
- It should provision the capability to **group and silence/prohibit** alerts. This feature should be extendable whenever needed.

## Design

Alert Manager receives all the alerts in a **kafka** topic, and all dependent capabilities like notification, storage etc are implemented in separate applications which are hooked up to kafka. This helps us to add more features to Alert Manager in a scalable fashion for AM. Kafka will act as the nervous system.
Subscription rules are stored in elastic search.

![](         alert-manager/alert-manager-design.png       )