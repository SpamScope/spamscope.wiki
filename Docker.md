SpamScope comes with two docker images. With these images you can create containers that they read mails from disk with a dedicated `spout`. They are the better choice if you want to use only an Apache Storm node __up & running__, with `Zookeeper`, `Nimbus` and a `Supervisor` all in one. You can't use these images to make a cluster because the `files-mails` spout is incompatible with it.

However, if you want to use a cluster of Apache Storm nodes (more **supervisors**), you should build a custom `spout` that it uses a `broker` like [RabbitMQ](https://www.rabbitmq.com/), where the mails live. Then you can create more supervisors that they have SpamScope code.

The two docker images are:

  - **[fmantuano/spamscope-debug](https://hub.docker.com/r/fmantuano/spamscope-debug/)**: with this image you can create a container that it reads the mails from disk and it makes JSON output file.

  - **[fmantuano/spamscope-elasticsearch](https://hub.docker.com/r/fmantuano/spamscope-elasticsearch/)**: with this image you can create a container that it reads the mails from disk and it puts the output in Elasticsearch. You must have an Elasticsearch istance up & running.

I suggest to use **[Docker Compose](https://docs.docker.com/compose/)**. You can configure your volumes, your images (SpamScope + Elasticsearch + Kibana), etc.
There are some examples **[here](https://github.com/SpamScope/spamscope-docker-compose)**.