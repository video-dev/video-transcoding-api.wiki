This document aims to describe the steps to integrate a transcoding provider with the Video Transcoding API. In a high level, an encoding provider should be able to store **Presets** and run encoding **Jobs**. 

# TranscodingProvider Interface

### func (t *TranscodingProvider) CreatePreset([db.Preset](https://github.com/NYTimes/video-transcoding-api/blob/master/db/types.go)) (string, error)

A Preset consists of a set of configurations such as _codec_, _resolution_, _bitrate_, _GOP size_ and others. The Transcoding API will be responsible to call the `CreatePreset()` method and map the `presetID` returned by the call in an internal **PresetMap** so the same Preset can be reused across all providers.

Alternatively, if your encoding provider doesn't support the creation and handling of presets, you can use the API's `LocalPreset` which leverages our internal database to save them. For an example on how to do it, you can checkout [Zencoder integration](https://github.com/NYTimes/video-transcoding-api/blob/master/provider/zencoder/zencoder.go#L364-L385).

You can check the [presets being used](github.com/nytimes/video-presets) at The New York Times.

### func (t *TranscodingProvider) DeletePreset(presetID string) error

Delete the preset on the provider.

### func (t *TranscodingProvider) GetPreset(presetID string) (interface{}, error)

Returns a interface{} with the provider's preset.

### func (t *TranscodingProvider) Transcode([db.Job](https://github.com/NYTimes/video-transcoding-api/blob/master/db/types.go)) ([JobStatus](https://github.com/NYTimes/video-transcoding-api/blob/master/provider/provider.go), error)

This is the main function for the integration. When triggering a new job, the Transcoding API will call this function 

### func (t *TranscodingProvider) JobStatus([db.Job](https://github.com/NYTimes/video-transcoding-api/blob/master/db/types.go)) ([JobStatus](https://github.com/NYTimes/video-transcoding-api/blob/master/provider/provider.go), error)

#### func (t *TranscodingProvider) CancelJob(jobID string) error

#### func (t *TranscodingProvider) Healthcheck() error
Healthcheck should return nil if the provider is currently available for transcoding videos, otherwise it should return an error explaining what's going on.

### func (t *TranscodingProvider) Capabilities() Capabilities


# Structs

Here you can see the most important structs for the integration. You can always look at the [types](https://github.com/NYTimes/video-transcoding-api/blob/master/db/types.go#L12) file and [provider structs](https://github.com/NYTimes/video-transcoding-api/blob/master/provider/provider.go).

### Job

```go
type Job struct {
	ID              string `redis-hash:"jobID" json:"jobId"`
	ProviderName    string `redis-hash:"providerName" json:"providerName"`
	ProviderJobID   string `redis-hash:"providerJobID" json:"providerJobId"`
	StreamingParams StreamingParams `redis-hash:"streamingparams,expand" json:"streamingParams,omitempty"`
	CreationTime    time.Time `redis-hash:"creationTime" json:"creationTime"`
	SourceMedia     string `redis-hash:"source" json:"source"`
	Outputs         []TranscodeOutput `redis-hash:"-" json:"outputs"`
}
```

### StreamingParams

This struct is used when the Job has HLS outputs.

```go
type StreamingParams struct {
	SegmentDuration uint `redis-hash:"segmentDuration" json:"segmentDuration"`
	Protocol string `redis-hash:"protocol" json:"protocol"`
	PlaylistFileName string `redis-hash:"playlistFileName" json:"playlistFileName,omitempty"`
}
```

### TranscodeOutput

TranscodeOutput represents a transcoding output. It's a combination of the preset and the output file name.

```go
type TranscodeOutput struct {
	Preset PresetMap `redis-hash:"presetmap,expand" json:"presetmap"`
	FileName string `redis-hash:"filename" json:"filename"`
```

### JobStatus

```go
type JobStatus struct {
	ProviderJobID  string                 `json:"providerJobId,omitempty"`
	Status         Status                 `json:"status,omitempty"`
	ProviderName   string                 `json:"providerName,omitempty"`
	StatusMessage  string                 `json:"statusMessage,omitempty"`
	Progress       float64                `json:"progress"`
	ProviderStatus map[string]interface{} `json:"providerStatus,omitempty"`
	Output         JobOutput              `json:"output"`
	SourceInfo     SourceInfo             `json:"sourceInfo,omitempty"`
}
```

