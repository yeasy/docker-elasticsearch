Docker-Elasticsearch
===

> This image is retired. The files and commands below are for historical reference only.
> For supported ingestion options, see the [NetFlow migration notes](https://github.com/yeasy/docker-compose-files/tree/master/elk_netflow).

Docker images for the elasticsearch.


# Historical tags and Dockerfiles

* [`2.0` (latest/Dockerfile)](https://github.com/yeasy/docker-elasticsearch/blob/2.0/Dockerfile)
* [`1.7` (latest/Dockerfile)](https://github.com/yeasy/docker-elasticsearch/blob/1.7/Dockerfile)
* [`latest` (latest/Dockerfile)](https://github.com/yeasy/docker-elasticsearch/blob/master/Dockerfile)

For more information about this image and its history, please see the relevant manifest file in the [`yeasy/docker-elasticsearch` GitHub repo](https://github.com/yeasy/docker-elasticsearch).

# What is docker-elasticsearch?
Docker image with elasticsearch installed. The image is built based on [elasticsearch 1.7](https://hub.docker.com/_/elasticsearch/).

# Original usage
Historical image: [yeasy/elasticsearch](https://hub.docker.com/r/yeasy/elasticsearch).


## In Dockerfile
```sh
FROM yeasy/elasticsearch:latest
```

## Local Run
```sh
$ docker run -d -v "$PWD/config":/usr/share/elasticsearch/config -v "$PWD/esdata":/usr/share/elasticsearch/data yeasy/elasticsearch
```

# Which image is based on?
The image is based on official `elasticsearch:1.7`.

# What has been changed?

## add useful plugins
Add the [head](https://github.com/mobz/elasticsearch-head), [bigdesk](http://bigdesk.org/), [marvel](https://www.elastic.co/guide/en/marvel/current/index.html) plugins.

## add netflow template
Netflow event from the logstash can be automatically put into the db.
