> **NOTE**: This section is a work in progress. Please check back regularly for updates.

> **NOTICE:** This software (or technical data) was produced for the U.S. Government under contract, and is subject to the Rights in Data-General Clause 52.227-14, Alt. IV (DEC 2007). Copyright 2016 The MITRE Corporation. All Rights Reserved.

# Table of Contents

<!-- toc -->

- [C++ Component API Overview](#c-component-api-overview)
	- [How Components Integrate into OpenMPF](#how-components-integrate-into-openmpf)
	- [Getting Started](#getting-started)
- [API Specification](#api-specification)
	- [MPFComponent API](#mpfcomponent-api)
		- [Init()](#init)
		- [Close()](#close)
		- [GetComponentType()](#getcomponenttype)
		- [GetRunDirectory()](#getrundirectory)
		- [SetRunDirectory(string)](#setrundirectorystring)
		- [C++ Detection Component Factory Functions](#c-detection-component-factory-functions)
	- [MPFDetectionComponent API](#mpfdetectioncomponent-api)
		- [MPFDetectionComponent Member Functions](#mpfdetectioncomponent-member-functions)
			- [Supports(MPFDetectionDataType)](#supportsmpfdetectiondatatype)
			- [GetDetectionType()](#getdetectiontype)
			- [GetDetections(MPFVideoJob …)](#getdetectionsmpfvideojob)
			- [GetDetections(MPFImageJob …)](#getdetectionsmpfimagejob)
			- [GetDetections(MPFAudioJob …)](#getdetectionsmpfaudiojob)
		- [MPFDetectionComponent Data Structures](#mpfdetectioncomponent-data-structures)
			- [MPFJob](#mpfjob)
			- [MPFImageJob](#mpfimagejob)
			- [MPFVideoJob](#mpfvideojob)
			- [MPFAudioJob](#mpfaudiojob)
			- [MPFImageLocation](#mpfimagelocation)
			- [MPFVideoTrack](#mpfvideotrack)
			- [MPFAudioTrack](#mpfaudiotrack)
			- [Job and Media Properties](#job-and-media-properties)
			- [Detection Properties](#detection-properties)
			- [MPFDetectionError](#mpfdetectionerror)
- [C++ Component Build Environment](#c-component-build-environment)
- [Component Development Best Practices](#component-development-best-practices)
	- [Single-threaded Operation](#single-threaded-operation)
	- [Stateless Behavior](#stateless-behavior)
	- [Logging](#logging)

<!-- tocstop -->

# C++ Component API Overview

The OpenMPF C++ Component API provides the ability for developers to integrate custom components into OpenMPF.
This API can be utilized to develop components which provide:
* Detection (Localizing an object)
* Tracking (Localizing an object across multiple frames)
* Classification (Detecting the type of object and localizing that object)

A developer implements a component by extending [`MPFDetectionComponent`](#mpfdetectioncomponent-api).

## How Components Integrate into OpenMPF

Components are integrated into MPF through the use of  OpenMPF's *Component Executable* which components are linked against to service requests sent by OpenMPF.

A work unit in OpenMPF is referred to as a *job*.

The *Component Executable*:
1. Receives and parses requests from OpenMPF jobs
2. Invokes functions on the component to obtain detection results
3. Populates and sends the respective responses to OpenMPF

The basic psuedocode for the *Component Executable* is as follows:
```C++
component->SetRunDirectory(...)
component->Init()
while(true) {
  job = ReceiveJob()
  if(component->Supports(job.data_type))
    detection_engine->GetDetections(...)
}
component->Close()
```

## Getting Started

The quickest way to get started with the OpenMPF Component API is to review the OpenMPF *Hello World* Component: [**here**](/openmpf/openmpf/tree/master/mpf_components/CPP/detection/hello)

To develop a component, you will be required to extend [`MPFDetectionComponent`](#mpfdetectioncomponent-api) and implement the following functions:

* [`Init()`](#init)
* [`Close()`](#close)
* [`Supports(MPFDetectionDataType)`](#supportsmpfdetectiondatatype)
* [`GetDetectionType()`](#getdetectiontype)
* [`GetDetections(MPFVideoJob …)`](#getdetectionsmpfvideojob-)
* [`GetDetections(MPFAudioJob …)`](#getdetectionsmpfaudiojob-)
* [`GetDetections(MPFImageJob …)`](#getdetectionsmpfimagejob-)

>**IMPORTANT:** Each detection component must implement all of the `GetDetections()` functions or extend from a superclass which provides implementations for them.
>
>If your component does not support a particular datatype, it should simply:
>`return MPF_UNSUPPORTED_DATA_TYPE;`


**Utility Classes:**
For convenience, the OpenMPF provides the `MPFImageReader` ([source](https://github.com/openmpf/openmpf/blob/master/mpf_components/CPP/detection/detectionComponentAPI/include/MPFImageReader.h)) and `MPFVideoCapture` ([source](https://github.com/openmpf/openmpf/blob/master/mpf_components/CPP/detection/detectionComponentAPI/include/MPFVideoCapture.h)) utility classes to perform horizontal flipping, rotation, and cropping to a region of interest. When using these classes, the component will need to perform a reverse transform to convert the transformed pixel coordinates back to the original (e.g. pre-flipped, pre-rotated, and pre-cropped) coordinate space. Component developers are expected to use these utility classes to transform the image and video data if an appropriate component adapter isn’t used.

# API Specification

The OpenMPF API consists of two Classes:

* [`MPFComponent`](#mpfcomponent-api) - An abstract base class for components
* [`MPFDetectionComponent`](#mpfdetectioncomponent-api) extends [`MPFComponent`](#mpfcomponent-api) - An abstract class that should be extended by all MPF detection components

Contained within these classes are the following data structures which contain details about a specific job (work unit):
* [`MPFJob`](#mpfjob)
* [`MPFImageJob`](#mpfjob) extends [`MPFJob`](#mpfjob)
* [`MPFVideoJob`](#mpfjob) extends [`MPFJob`](#mpfjob)
* [`MPFAudioJob`](#mpfjob) extends [`MPFJob`](#mpfjob)

And the following data structures which contain details about a components detection results:

* [`MPFImageLocation`](#mpfimagelocation)
* [`MPFVideoTrack`](#mpfvideotrack)
* [`MPFAudioTrack`](#mpfaudiotrack)

Components must also include two [Component Factory Functions](#c-detection-component-factory-functions).

## MPFComponent API
The [`MPFComponent`](#mpfcomponent-api) class is the abstract base class utilized by all MPF components.

**[See the latest source here.](/openmpf/openmpf/blob/master/mpf_components/CPP/componentInterface/include/MPFComponentInterface.h)**


>**Note:** [`MPFComponent`](#mpfcomponent-api) is extended by [`MPFDetectionComponent`](#mpfdetectioncomponent-api). Component developers should extend [`MPFDetectionComponent`](#mpfdetectioncomponent-api).

### Init()

The component should perform all initialization operations in the `Init` member function.
`Init` will be called once by the OpenMPF Component Executable before any other member functions.

* Function Definition:
`bool Init()`
* Parameters: none
* Returns: (bool) Return true if initialization is successful, otherwise return false.
* Example:
```C++
bool SampleComponent::Init() {
  //Get Component Paths
  string run_dir = GetRunDirectory();
  string plugin_path = run_dir + "/SampleComponent";
  string config_path = plugin_path + "/config";

  // Setup logger,Load data models, etc.

  return true;
}
```

### Close()

The component should perform all shutdown operations in the `Close` member function.
`Close` will be called once by the OpenMPF Component Executable prior to component shutdown.

This method is called before the component instance is deleted (see [Component Factory Functions](https://github.com/openmpf/openmpf/wiki/CPP-Component-API/_edit#c-detection-component-factory-functions)).

* Function Definition:
`bool Close()`
* Parameters: none
* Returns: (bool) Return true if successful, otherwise return false.
* Example:
```C++
bool SampleComponent::Close() {
    //Free memory, etc.
    return true;
}
```

### GetComponentType()

The GetComponentType() member function allows the MPF Component API to determine the component "type." Currently `MPF_DETECTION_COMPONENT` is the only supported component type. APIs for other component types may be developed in the future.

* Function Definition:
`MPFComponentType GetComponentType()`
* Parameters: none
* Returns: (MPFComponentType) Currently, `MPF_DETECTION_COMPONENT` is the only supported return value.
* Example:
```C++
MPFComponentType SampleComponent::GetComponentType() {
    return MPF_DETECTION_COMPONENT;
};
```

### GetRunDirectory()

Returns the value of the private `run_directory` data member which contains the full path of the parent folder above where the component was installed.

* Function Definition:
`string GetRunDirectory()`
* Parameters: none
* Returns: (string) Full path of the parent folder above where the component was installed.
* Example:
```C++
string run_dir = GetRunDirectory();
string plugin_path = run_dir + "/SampleComponent";
string config_path = plugin_path + "/config";
string logconfig_file = config_path + "/Log4cxxConfig.xml";
```

### SetRunDirectory(string)

Sets the value of the private `run_directory` data member which contains the full path of the parent folder above where the component was installed.

* Function Definition:
`void SetRunDirectory(const string &run_dir)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| run_dir  | const string &  | Full path of the parent folder above where the component was installed. |
* Returns: void

>**IMPORTANT:** `SetRunDirectory` is called by the Component Executable to set the correct path. It is not necessary to call this function in your component implementation.

### C++ Detection Component Factory Functions
Every detection component must include the following macros in its implementation:

`MPF_COMPONENT_CREATOR(TYPENAME);`

`MPF_COMPONENT_DELETER();`

The creator macro takes the `TYPENAME` of the detection component (for example, “HelloWorldComponent”). This macro creates the factory function that the OpenMPF Component Executable will call in order to instantiate the detection component. The creation function is called once, to obtain an instance of the component, after the component library has been loaded into memory.

The deleter macro creates the factory function that the Component Executable will use to delete that instance of the detection component. These macros must be used outside of a class declaration, preferably at the bottom or top of a component header file.

**Example:**

```C++
MPF_COMPONENT_CREATOR(ComponentNameHere); //Do not put the TypeName/Class Name in quotes
MPF_COMPONENT_DELETER();
```

## MPFDetectionComponent API

The [`MPFDetectionComponent`](#mpfdetectioncomponent-api) class is the abstract class utilized by all MPF detection components. This class provides functions for developers to integrate detection logic into OpenMPF.

[**See the latest source here.**](/openmpf/openmpf/blob/master/mpf_components/CPP/detection/detectionComponentAPI/include/detection_base.h)


**Component Adapters:**
As an alternative to extending [`MPFDetectionComponent`](#mpfdetectioncomponent-api) directly,  developers may extend one of several convenience adapter classes provided by OpenMPF or write their own component-specific adapter. These adapters provide default implementations of one or more of the methods in [`MPFDetectionComponent`](#mpfdetectioncomponent-api) and ensure that the component's logic properly extends from the Component API. This enables developers to concentrate on implementation of the detection algorithm.

>**Component Adapters Sample Use Case - Using Adaptors to Provide Simple Image and Video Handling:**
>A simple detector that operates on videos may simply go through the video frame-by-frame, extract each frame’s data, and perform detections on that data as though it were processing a new unrelated image each time. As each frame is processed, one or more `MPFImageLocations` are generated.
>
>Generally, it is preferred that a detection component that supports `VIDEO` data is able to perform tracking across video frames to appropriately correlate `MPFImageLocation` detections across frames.
>
>An adapters could be developed to perform simple tracking. This would correlate `MPFImageLocation` detections across frames by naïvely looking for bounding box regions in each contiguous frame that overlap by a given threshold such as 50%.


### MPFDetectionComponent Member Functions

#### Supports(MPFDetectionDataType)

Returns the supported data types of the component.

* Function Definition:
`bool Supports(MPFDetectionDataType data_type)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| data_type| `MPFDetectionDataType `  | The data type to verify. Allowable values are {UNKNOWN, VIDEO, IMAGE, AUDIO, INVALID_TYPE}, but component should only return true for IMAGE, VIDEO, and/or AUDIO. |

* Returns: (bool) True if the component supports the data type, otherwise false.
* Example:
```C++
//Sample Component that supports only image and video files
bool SampleComponent::Supports(MPFDetectionDataType data_type) {
    return data_type == MPFDetectionDataType::IMAGE || data_type == MPFDetectionDataType::VIDEO;
}
```

#### GetDetectionType()

Returns the type of object detected by the component.

* Function Definition:
`string GetDetectionType()`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| data_type| `MPFDetectionDataType `  | The data type to verify. Allowable values are {UNKNOWN, VIDEO, IMAGE, AUDIO, INVALID_TYPE}, but component should only return true for IMAGE, VIDEO, and/or AUDIO. |

* Returns: (string) The type of object detected by the component. Should be in all CAPS. Examples include: `FACE`, `MOTION`, `PERSON`, `SPEECH`, `CLASS` (for object classification), or `TEXT`.
* Example:
```C++
string SampleComponent::GetDetectionType() {
    return "FACE";
}
```


#### GetDetections(MPFVideoJob …)

Used to detect objects in a video. Prior to being sent to the component, videos are split into logical "segment" of video data and each segment (containing a range of frames) is assigned to a different job. Components are not guaranteed to receive requests in any order. For example, the first request processed by a component might receive a request for frames 300-399 of a Video A, while the next request may cover frames 900-999 of a Video B.

* Function Definition:
`MPFDetectionError SampleComponent::GetDetections(const MPFVideoJob &job, vector<MPFVideoTrack> &tracks)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| job  | `const MPFVideoJob &`  |   |
| tracks  | `vector<MPFVideoTrack>`  |   |

* Returns: MPFDetectionError
* Example:
```C++
MPFDetectionError SampleComponent::GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

#### GetDetections(MPFImageJob …)

Used to detect objects in image files. The MPFImageJob structure contains the data_uri specifying the location of the image file.

* Function Definition:
`MPFDetectionError GetDetections(const MPFImageJob &job, vector<MPFImageLocation> &locations)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
|  job | `const MPFImageJob &`  |   |
|  locations | `vector<MPFImageLocation>`  | The `MPFImageLocation` data for each detected object   |

* Returns: MPFDetectionError
* Example:
```C++
MPFDetectionError SampleComponent::GetDetections(const MPFImageJob &job, vector<MPFImageLocation> &locations) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

#### GetDetections(MPFAudioJob …)

Used to detect objects in audio files. The MPFAudioJob structure contains the data_uri specifying the location of the audio file. Future capabilities may allow for segmentation of audio files. See Section 2.3.2.1 for descriptions of job_properties and job_name.

The component must look for detections across the entire time segment. The GetDetections(MPFAudioJob …) function must populate a vector of MPFAudioTrack structures, one for each track found in the audio file. The start and stop times in the MPFAudioTrack structure are the first and last times in which the object was detected, inclusive. MPFAudioTracks also have a confidence field and detection_properties map. There is no restriction on the keys or the number of entries that can be added to the detection_properties map. For example, a speech detection component may add an entry to the map where the key is TRANSCRIPTION and the value is a string representing the text found in the audio segment. For best practice, keys should be in all caps.

* Function Definition:
`MPFDetectionError GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| job  | `const MPFAudioJob &`  |   |
| tracks  | `vector<MPFAudioTrack>`  |   |
|   |   |   |

* Returns: `MPFDetectionError`
* Example:
```C++
MPFDetectionError GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

### MPFDetectionComponent Data Structures

The `MPFDetectionComponent` data structures are broken down into those which contain details about a specific job (work unit):
* [`MPFJob`](#mpfjob)
* [`MPFImageJob`](#mpfjob) extends [`MPFJob`](#mpfjob)
* [`MPFVideoJob`](#mpfjob) extends [`MPFJob`](#mpfjob)
* [`MPFAudioJob`](#mpfjob) extends [`MPFJob`](#mpfjob)

And those which contain details about a components detection results:

* [`MPFImageLocation`](#mpfimagelocation)
* [`MPFVideoTrack`](#mpfvideotrack)
* [`MPFAudioTrack`](#mpfaudiotrack)

#### MPFJob

Structure containing data used for detection of objects.

* Constructor:

```
MPFJob(const string &job_name, const string &data_uri,
        const Properties &job_properties, const Properties media_properties)
```

* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  job_name | const string  | A specific name given to the job by the OpenMPF Framework. This value may be used, for example, for logging and debugging purposes.  |
| data_uri  | const string  | The URI of the input media file to be processed. e.g., `file://path/to/file`  |
| job_properties  | const Properties  | Contains a map of <`string`,`string`> which represents the property name and the property value.   |
| media_properties  | const Properties  | Contains a map of metadata about the media associated with the job.   |


#### MPFImageJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in image files.

* Constructor:
```
 MPFImageJob(const string &job_name, const string &data_uri,
        const Properties &job_properties, const Properties &media_properties)
```
* Members: N/A

#### MPFVideoJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in video files.

* Constructor:
```
MPFVideoJob(const string &job_name, const string &data_uri,
        int start_frame, int stop_frame, const Properties &job_properties,
        const Properties &media_properties)`
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  start_frame | const int  | The first frame number (0-based index) of the video that should be processed to look for detections.  |
| stop_frame  | const int  | The last frame number (0-based index) of the video that should be processed to look for detections. |
Note: The component must look for detections in every frame starting from start_frame and ending with stop_frame, unless a frame interval greater than 1 is provided in the job_properties map. The first frame in the video is defined to be frame number 0.

>**IMPORTANT:** For frame intervals greater than 1, the component must look for detections starting with the first frame, and then skip frames as specified by the frame interval, until or before it reaches the stop frame. For example, given a start frame of 0, a stop frame of 99, and a frame interval of 2, then the detection component must look for objects in frames numbered 0, 2, 4, 6, ..., 98.


#### MPFAudioJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in video files.

* Constructor:

```
MPFAudioJob(const string &job_name, const string &data_uri,
        int start_time, int stop_time, const Properties &job_properties,
        const Properties &media_properties)
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  start_time | const int  | The time (0-based index, in ms) associated with the beginning of the segment of the audio file that should be processed to look for detections.  |
| stop_time  | const int  | The time (0-based index, in ms) associated with the end of the segment of the audio file that should be processed to look for detections. |


#### MPFImageLocation

Structure used to store the location of detected objects in an image.

* Constructor:

```
MPFImageLocation()
MPFImageLocation(int x_left_upper, int y_left_upper, int width, int height,
        float confidence = -1, const Properties &detection_properties = {})

```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| x_left_upper| int | Upper left X coordinate of the detected object. |
| y_left_upper | int | Upper left Y coordinate of the detected object. |
| width | int | Pixel width of the detected object. |
| height | int | Pixel height of the detected object. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detected object. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

#### MPFVideoTrack

Structure used to store the location of detected objects in an image.

* Constructor:

```
MPFVideoTrack()
MPFVideoTrack(int start, int stop, float confidence = -1, const Properties &detection_properties = {})

```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| start_frame| int | The first frame number (0-based index) that contained the detected object. |
| stop_frame| int | The last frame number (0-based index) that contained the detected object. |
| frame_locations| map<int, MPFImageLocation> | The key of the map indicates the frame number in which the object was detected. The value indicates the location of the detected object at the associated frame. Note that a key-value pair is *not* required for every frame between the track start frame and track stop frame. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detected object. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

#### MPFAudioTrack

Structure used to store the location of detected objects in an image.

* Constructor:

```
MPFAudioTrack()
MPFAudioTrack(int start, int stop, float confidence = -1,const Properties &detection_properties = {})
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| start_time| int | The time (0-based index, in ms) when the audio detection event started.  |
| stop_time| int | The time (0-based index, in ms) when the audio detection event stopped. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detection. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

#### Job and Media Properties
The job_properties map contains a`string` representing the property name and the a `string` representing the property value. These names correspond to the property names specified in the component registration file described in "Installing and Registering a Component"<TODO>. The values are determined when the user creates the job’s pipeline through the WFM.

Note: Only those property values specified by the user will be in the job_properties map; for properties not contained in the map, the component must use a default value.

Furthermore, each job is given a media_properties map that contains metadata about the media associated with the job. The number and kind of entries in the map vary depending on the job type:

MPFVideoJob.media_properties
* `DURATION` : length of video in milliseconds
* `FPS` : frames per second (averaged for variable frame rate video)

MPFImageJob.media_properties
* `ROTATION` : 0, 90, 180, or 270 degrees
* `HORIZONTAL_FLIP` : TRUE if the image is mirrored across the Y-axis; FALSE otherwise
* `EXIF_ORIENTATION` : the standard EXIF orientation tag; a value between 1 and 8

MPFAudioJob.media_properties
* `DURATION` : length of audio file in milliseconds

#### Detection Properties
The `detection_properties` map may be used by a component to specify information about the detected object. For example, a component that detects text may add an entry to this map where the key is `TRANSCRIPTION` and the value is a string representing the text found in the video segment. There is no restriction on the keys or the number of entries that can be added to this map. For best practice, keys should be in all caps.

Each `MPFImageLocation` structure represents the location of a single detection object in a single video frame or image. The `x_upper_left` and `y_upper_left` fields indicate the location, in pixels, of the upper left corner of the bounding box. The width and height fields indicate the width and height of the bounding box in pixels. MPFImageLocations also have a confidence field and `detection_properties` map. For video frames, the number of the frame in which the object was detected is used as the key for the associated `MPFImageLocation` value in the `frame_locations` map of the `MPFVideoTrack`. For some tracks, it is possible that the object was not detected in every single frame between the track start frame and track stop frame.

#### MPFDetectionError

Enum used to indicate the status of a `GetDetections` call. A component is not required to support all error types .

|  ENUM  |   Description  |
|---|---|---|
| MPF_DETECTION_SUCCESS  |  |
| MPF_OTHER_DETECTION_ERROR_TYPE |  |
| MPF_DETECTION_NOT_INITIALIZED |  |
| MPF_UNRECOGNIZED_DATA_TYPE |  |
| MPF_UNSUPPORTED_DATA_TYPE |  |
| MPF_INVALID_DATAFILE_URI |  |
| MPF_COULD_NOT_OPEN_DATAFILE |  |
| MPF_COULD_NOT_READ_DATAFILE |  |
| MPF_FILE_WRITE_ERROR |  |
| MPF_IMAGE_READ_ERROR |  |
| MPF_BAD_FRAME_SIZE |  |
| MPF_BOUNDING_BOX_SIZE_ERROR |  |
| MPF_INVALID_FRAME_INTERVAL |  |
| MPF_INVALID_START_FRAME |  |
| MPF_INVALID_STOP_FRAME |  |
| MPF_DETECTION_FAILED |  |
| MPF_DETECTION_TRACKING_FAILED |  |
| MPF_INVALID_PROPERTY |  |
| MPF_MISSING_PROPERTY |  |
| MPF_JOB_PROPERTY_IS_NOT_INT |  |
| MPF_JOB_PROPERTY_IS_NOT_FLOAT |  |
| MPF_INVALID_ROTATION |  |
| MPF_MEMORY_ALLOCATION_FAILED |  |

# C++ Component Build Environment
A C++ component library must be built for the same C++ compiler and Linux version that is used by the MPF Component Executable. This is to ensure compatibility between the executable and the library functions at the Application Binary Interface (ABI) level. At this writing, the MPF runs on CentOS 7.2-1511 (kernel version 3.10.0-327), and the MPF C++ component executable is built with g++ (GCC) 4.8.5 20150623 (Red Hat 4.8.5-4).

Components should be supplied as a tar file, which includes not only the component library, but any other libraries or files needed for execution. This includes all other non-standard libraries used by the component (aside from the standard Linux and C++ libraries), and any configuration or data files.

# Component Development Best Practices

## Single-threaded Operation

Implementations are encouraged to operate in single-threaded mode. OpenMPF will parallelize components through multiple instantiations of the component.

## Stateless Behavior
OpenMPF components should be stateless in operation and give identical output for a provided input.

## Logging
TODO
