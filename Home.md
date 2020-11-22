### Welcome to the NotificationSystem wiki!

It is a centralized generic service for notification that can be used by a variety
consuming application for their notification needs. 
It accepts messages in a generic format. currently it has only Email processor but the design it capable of easily adding various types of messages.

Dependencies : 
Kafka

Configurations : 
This service has 2 configurations. Below is the default configurations.
      
      server:
       port: 8080
      email:
       reciepient.limit : 10
       mock.sender : false
       processor: 
        enable: true
        retryCount : 3
        retryInterval : 3
      spring:
       profile.active: local
       main.allow-bean-definition-overriding: true
       kafka:
        consumer:
         enable.kafka: true
         bootstrap-servers: localhost:9092
         auto-offset-reset: earliest
         group-id: Notification
         key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
         value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
         enable.auto.commit: false
         allow.auto.create.topics: false
        topics:
         -
          name: Notification_Q
          num-partitions: 10
          replication-factor: 1
          auto-create: true


