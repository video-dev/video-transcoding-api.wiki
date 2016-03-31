# Video Transcoding API

The video transcoding API provides an agnostic API to transcode media assets across different cloud services. Currently, it supports the following providers:

- [Elemental Conductor](http://www.elementaltechnologies.com/products/elemental-conductor)
- [Encoding.com](encoding.com)
- [Amazon Elastic Transcoder](https://aws.amazon.com/elastictranscoder/)


## Setting Up

With [Go](https://golang.org/dl/) installed, make sure to export the follow environment variables:

#### For [Elemental Conductor](http://www.elementaltechnologies.com/products/elemental-conductor)

```
export ELEMENTALCONDUCTOR_HOST=https://conductor-address.cloud.elementaltechnologies.com/
export ELEMENTALCONDUCTOR_USER_LOGIN=your.login
export ELEMENTALCONDUCTOR_API_KEY=your.api.key
export ELEMENTALCONDUCTOR_AUTH_EXPIRES=30
export ELEMENTALCONDUCTOR_AWS_ACCESS_KEY_ID=your.access.key.id
export ELEMENTALCONDUCTOR_AWS_SECRET_ACCESS_KEY=your.secret.access.key
export ELEMENTALCONDUCTOR_DESTINATION=s3://your-s3-bucket/
```

#### For [Encoding.com](encoding.com)

```
export ENCODINGCOM_USER_ID=your.user.id
export ENCODINGCOM_USER_KEY=your.user.key
export ENCODINGCOM_DESTINATION=http://access.key.id:secret.access.key@your-s3-bucket.s3.amazonaws.com/
export ENCODINGCOM_REGION="us-east-1"
```

#### For [Amazon Elastic Transcoder](https://aws.amazon.com/elastictranscoder/)

```
export AWS_ACCESS_KEY_ID=your.access.key.id
export AWS_SECRET_ACCESS_KEY=your.secret.access.key
export AWS_REGION="us-east-1"
```

In order to store preset maps, job statuses and callback URL's we also need to have a Redis instance running. Learn how to setup and run a Redis [here](http://redis.io/topics/quickstart).

With the Redis instance running, set its configuration variables:

````
export REDIS_ADDR=200.221.14.140
export REDIS_PASSWORD=p4ssw0rd.here

```
If you are running Redis in the same host of the API and on the default port (6379) the API will automatically find the instance and connect to it. 

With all environment variables set and redis up and running, clone the repository and run:

```
$ git clone https://github.com/nytm/video-transcoding-api.git
$ make run
```

## Running tests

```
$ make test
```

## Using the API

### Creating a Preset

```
{
  "providers": ["elastictranscoder", "elementalconductor", "encodingcom"],
  "preset": {
    "name": "Preset_Test",
    "description": "This is an example preset",
    "container": "m3u8",
    "height": "720",
    "videoCodec": "h264",
    "videoBitrate": "1000000",
    "gopSize": "90",
    "gopMode": "fixed",
    "profile": "Main",
    "profileLevel": "3.1",
    "rateControl": "VBR",
    "interlaceMode": "progressive",
    "audioCodec": "aac",
    "audioBitrate": "64000"
  }
}
```

```
curl -X POST -d @preset.json http://api.host.com/presets
```

```
{
  "PresetMap": "Preset_Test",
  "Results": {
    "elastictranscoder": {
      "Error": "",
      "PresetID": "1459293696042-8p8hak"
    },
    "elementalconductor": {
      "Error": "",
      "PresetID": "Preset_Test"
    },
    "encodingcom": {
      "Error": "creating preset: CreatePreset is not implemented in Encoding.com provider",
      "PresetID": ""
    }
  }
}
```

### Creating a Job

```
curl -XPOST -H "Content-Type: application/json" -d '{ "source":"http://nyt-encodingcom-tests.s3.amazonaws.com/vid-diesel/edit300s_h264.mov?nocopy", "presets":["preset_1", "preset_2"], "provider":"encodingcom", "streamingParams":{}, "statusCallbackURL": "http://localhost:8000/status", "statusCallbackInterval":5, "completionCallbackURL":"http://localhost:8000/done" }' http://localhost:8080/jobs
```
