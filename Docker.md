SpamScope comes with two docker. All these dockers read mails from disk with a dedicated `spout`. They are the better choice if you want to use only a Apache Storm node up & running, with `Zookeeper`, `Nimbus` and a `Supervisor`. 

However, if you want to use a cluster of Apache Storm nodes (more **supervisors**), you should build a custom `spout` that it uses a `broker` like [RabbitMQ](https://www.rabbitmq.com/), where the mails live.


  - **fmantuano/spamscope-debug**