> **NOTICE:** This software (or technical data) was produced for the U.S. Government under contract, and is subject to the Rights in Data-General Clause 52.227-14, Alt. IV (DEC 2007). Copyright 2016 The MITRE Corporation. All Rights Reserved.


> NOTE: The OpenMPF C++ API Documentation is a work in progress and will undergo change in the coming weeks (12-30-16).

# Table of Contents

<!-- toc -->

- [Table of Contents](#table-of-contents)
- [C++ Component API Overview](#c-component-api-overview)
	- [Getting Started](#getting-started)
	- [How Components Integrate into OpenMPF](#how-components-integrate-into-openmpf)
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
			- [GetDetections(MPFImageJob …)](#getdetectionsmpfimagejob)
			- [GetDetections(MPFVideoJob …)](#getdetectionsmpfvideojob)
			- [GetDetections(MPFAudioJob …)](#getdetectionsmpfaudiojob)
		- [MPFDetectionComponent Data Structures](#mpfdetectioncomponent-data-structures)
			- [MPFJob](#mpfjob)
			- [MPFImageJob](#mpfimagejob)
			- [MPFVideoJob](#mpfvideojob)
			- [MPFAudioJob](#mpfaudiojob)
			- [MPFImageLocation](#mpfimagelocation)
			- [MPFVideoTrack](#mpfvideotrack)
			- [MPFAudioTrack](#mpfaudiotrack)
		- [MPFDetectionComponent Members](#mpfdetectioncomponent-members)
			- [MPFDetectionError](#mpfdetectionerror)
- [C++ Component Build Environment](#c-component-build-environment)
- [Component Development Best Practices](#component-development-best-practices)
	- [Single-threaded Operation](#single-threaded-operation)
	- [Stateless Behavior](#stateless-behavior)
	- [Component Directory Structure](#component-directory-structure)
	- [Logging](#logging)

<!-- tocstop -->

# C++ Component API Overview

The OpenMPF C++ Component API provides the ability for developers to integrate custom components into OpenMPF.

Currently, this API can be utilized to develop *detection* components which provide:
* Detection (Localizing an object)
* Tracking (Localizing an object across multiple frames)
* Classification (Detecting the type of object and localizing that object)

A developer implements a detection component by extending [`MPFDetectionComponent`](#mpfdetectioncomponent-api).

## Getting Started

The quickest way to get started with the OpenMPF Component API is to review the OpenMPF *Hello World* Detection Component: [**here**](/openmpf/openmpf/tree/master/mpf_components/CPP/detection/hello)

The only currently supported type of component is an OpenMPF *detection* component. To develop a detection component, you will be required to extend [`MPFDetectionComponent`](#mpfdetectioncomponent-api) and implement the following member functions:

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


## How Components Integrate into OpenMPF

Components are integrated into OpenMPF through the use of  OpenMPF's *Component Executable* which components are linked against to service requests sent by OpenMPF.

A work unit in OpenMPF is referred to as a *job*.

The *Component Executable*:

1. Receives and parses requests from OpenMPF jobs
2. Invokes functions on the component to obtain detection results
3. Populates and sends the respective responses to OpenMPF

The basic psuedocode for the *Component Executable* is as follows:
```c++
component->SetRunDirectory(...)
component->Init()
while(true) {
  job = ReceiveJob()
  if(component->Supports(job.data_type))
    detection_engine->GetDetections(...)
}
component->Close()
```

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

>**IMPORTANT:** This interface should not be directly implemented, because no mechanism exists for launching components based off of it. Instead, it defines the contract that all types of components must follow. Currently, the only supported type of component is "DETECTION", and all components should extend should extend [`MPFDetectionComponent`](#mpfdetectioncomponent-api).

### Init()

The component should perform all initialization operations in the `Init` member function.
`Init` will be called once by the OpenMPF Component Executable before any other member functions.

* Function Definition:
`bool Init()`
* Parameters: none
* Returns: (bool) Return true if initialization is successful, otherwise return false.
* Example:
```c++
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
```c++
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
```c++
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
* Sample Usage:
```c++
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

```c++
//Note: Do not put the TypeName/Class Name in quotes
MPF_COMPONENT_CREATOR(ComponentNameHere);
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
| data_type| `MPFDetectionDataType`  | Component should only return true for IMAGE, VIDEO, and/or AUDIO. |

* Returns: (bool) True if the component supports the data type, otherwise false.
* Example:
```c++
//Sample Component that supports only image and video files
bool SampleComponent::Supports(MPFDetectionDataType data_type) {
    return data_type == MPFDetectionDataType::IMAGE || data_type == MPFDetectionDataType::VIDEO;
}
```

#### GetDetectionType()

Returns the type of object detected by the component.

* Function Definition:
`string GetDetectionType()`
* Parameters: None

* Returns: (string) The type of object detected by the component. Should be in all CAPS. Examples include: `FACE`, `MOTION`, `PERSON`, `SPEECH`, `CLASS` (for object classification), or `TEXT`.
* Example:
```c++
string SampleComponent::GetDetectionType() {
    return "FACE";
}
```

#### GetDetections(MPFImageJob …)

Used to detect objects in image files. The MPFImageJob structure contains the data_uri specifying the location of the image file.

* Function Definition:
`MPFDetectionError GetDetections(const MPFImageJob &job, vector<MPFImageLocation> &locations)`
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
|  job | `const MPFImageJob &`  | Structure containing details about the work to be performed. See [`MPFImageJob`](#mpfimagejob) |
|  locations | `vector<MPFImageLocation>`  | The [`MPFImageLocation`](#mpfimagelocation) data for each detected object.   |

* Returns: MPFDetectionError
* Example:
```c++
MPFDetectionError SampleComponent::GetDetections(const MPFImageJob &job, vector<MPFImageLocation> &locations) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

#### GetDetections(MPFVideoJob …)

Used to detect objects in a video. Prior to being sent to the component, videos are split into logical "segment" of video data and each segment (containing a range of frames) is assigned to a different job. Components are not guaranteed to receive requests in any order. For example, the first request processed by a component might receive a request for frames 300-399 of a Video A, while the next request may cover frames 900-999 of a Video B.

* Function Definition:
```c++
MPFDetectionError getDetections(const MPFVideoJob &job, vector<MPFVideoTrack> tracks);
```
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| job  | `const MPFVideoJob &`  |  Structure containing details about the work to be performed. See [`MPFVideoJob`](#mpfvideojob) |
| tracks  | `vector<MPFVideoTrack>`  | The [`MPFVideoTrack`](#mpfvideotrack) data for each detected object.  |

* Returns: MPFDetectionError
* Example:
```c++
MPFDetectionError SampleComponent::GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

#### GetDetections(MPFAudioJob …)

Used to detect objects in audio files. Currently, audio files are not logically segmented, so a job will contain the entirety of the audio file.

* Function Definition:
```c++
MPFDetectionError GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks)
```
* Parameters:

| Parameter  | Data Type  | Description  |
|---|---|---|
| job  | `const MPFAudioJob &`  | Structure containing details about the work to be performed. See [`MPFAudioJob`](#mpfaudiojob) |
| tracks  | `vector<MPFAudioTrack>`  |  The [`MPFAudioTrack`](#mpfaudiotrack) data for each detected object  |

* Returns: `MPFDetectionError`
* Example:
```c++
MPFDetectionError GetDetections(const MPFAudioJob &job, vector<MPFAudioTrack> &tracks) {
    //Parse job
    //Generate tracks
    return MPF_DETECTION_SUCCESS;
}
```

### MPFDetectionComponent Data Structures

The `MPFDetectionComponent` data structures include those which contain details about a specific job (work unit):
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

```c++
MPFJob(
  const string &job_name,
  const string &data_uri,
  const Properties &job_properties,
  const Properties media_properties)
```

* Members:


| Member  | Data Type  | Description  |
|---|---|---|
|  job_name <a name="job-name"></a> | const string  | A specific name given to the job by the OpenMPF Framework. This value may be used, for example, for logging and debugging purposes.  |
| data_uri <a name="data-uri"></a> | const string  | The URI of the input media file to be processed. e.g., `file://path/to/file`  |
| job_properties <a name="job-properties"></a> | const Properties  | Contains a map of <`string,string`> which represents the property name and the property value. The key corresponds to the property name specified in the component registration file described in "Installing and Registering a Component". Values are determined by an end user when creating a pipeline. <br /><br /> Note: Only those property values specified by the user will be in the job_properties map; for properties not contained in the map, the component must use a default value. |
| media_properties <a name="media-properties"></a> | const Properties  | Contains a map of `<string,string`> of metadata about the media associated with the job. The entries in the map vary depend on the job type and are defined in the specific Job`s API description. |


#### MPFImageJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in image files.

* Constructor:
```c++
 MPFImageJob(
   const string &job_name,
   const string &data_uri,
   const Properties &job_properties,
   const Properties &media_properties)
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  job_name | const string  | See [MPFJob.job_name](#job-name) for description.  |
| data_uri  | const string  | See [MPFJob.data_uri](#data-uri) for description. |
| job_properties | const Properties | See [MPFJob.job_properties](#job-properties) for description. |
| media_properties | const Properties | See [MPFJob.media_properties](#media-properties) for description.<br /><br />Includes the following key-value pairs:<ul><li>`ROTATION` : 0, 90, 180, or 270 degrees</li><li>`HORIZONTAL_FLIP` : true if the image is mirrored across the Y-axis, otherwise false</li><li>`EXIF_ORIENTATION` : the standard EXIF orientation tag; a value between 1 and 8</li></ul> |

#### MPFVideoJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in video files.

* Constructor:
```c++
MPFVideoJob(
  const string &job_name,
  const string &data_uri,
  int start_frame,
  int stop_frame,
  const Properties &job_properties,
  const Properties &media_properties)
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  job_name | const string  | See [MPFJob.job_name](#job-name) for description.  |
| data_uri  | const string  | See [MPFJob.data_uri](#data-uri) for description. |
|  start_frame | const int  | The first frame number (0-based index) of the video that should be processed to look for detections.  |
| stop_frame  | const int  | The last frame number (0-based index) of the video that should be processed to look for detections.|
| job_properties | const Properties | See [MPFJob.job_properties](#job-properties) for description. |
| media_properties | const Properties | See [MPFJob.media_properties](#media-properties) for description.<br /> <br />Includes the following key-value pairs:<ul><li>`DURATION` : length of video in milliseconds</li><li>`FPS` : frames per second (averaged for variable frame rate video)</li></ul> |


>**IMPORTANT:** For frame intervals greater than 1, the component must look for detections starting with the first frame, and then skip frames as specified by the frame interval, until or before it reaches the stop frame. For example, given a start frame of 0, a stop frame of 99, and a frame interval of 2, then the detection component must look for objects in frames numbered 0, 2, 4, 6, ..., 98.


#### MPFAudioJob
Extends [`MPFJob`](#mpfjob)

Structure containing data used for detection of objects in video files.

* Constructor:

```c++
MPFAudioJob(
  const string &job_name,
  const string &data_uri,
  int start_time,
  int stop_time,
  const Properties &job_properties,
  const Properties &media_properties)
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
|  job_name | const string  | See [MPFJob.job_name](#job-name) for description.  |
| data_uri  | const string  | See [MPFJob.data_uri](#data-uri) for description. |
|  start_time | const int  | The time (0-based index, in ms) associated with the beginning of the segment of the audio file that should be processed to look for detections.  |
| stop_time  | const int  | The time (0-based index, in ms) associated with the end of the segment of the audio file that should be processed to look for detections. |
| job_properties | const Properties | See [MPFJob.job_properties](#job-properties) for description. |
| media_properties | const Properties | See [MPFJob.media_properties](#media-properties) for description.<br /> <br />Includes the following key-value pair:<ul><li>`DURATION` : length of audio file in milliseconds</li></ul> |


#### MPFImageLocation

Structure used to store the location of detected objects in an image.

* Constructor:

```c++
MPFImageLocation()
MPFImageLocation(
  int x_left_upper,
  int y_left_upper,
  int width,
  int height,
  float confidence = -1,
  const Properties &detection_properties = {})

```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| x_left_upper| int | Upper left X coordinate of the detected object. |
| y_left_upper | int | Upper left Y coordinate of the detected object. |
| width | int | The width of the detected object. If the detection consists of the entire image, use 0. |
| height | int | The height of the detected object. If the detection consists of the entire image, use 0. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detected object. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

> **EXAMPLE - Using detection_properties**: A component that performs generic object classification could add an entry to the detection_properties which corresponds to the type of object detected.

#### MPFVideoTrack

Structure used to store the location of detected objects in an image.

* Constructor:

```c++
MPFVideoTrack()
MPFVideoTrack(
  int start,
  int stop,
  float confidence = -1,
  const Properties &detection_properties = {})

```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| start_frame| int | The first frame number (0-based index) that contained the detected object. |
| stop_frame| int | The last frame number (0-based index) that contained the detected object. |
| frame_locations| map<int, MPFImageLocation> | A map of individual detections. The key for each map entry is the frame number where the detection was generated, and the value is a [`MPFImageLocation`](mpfimagelocation) calculated as if that frame was a still image. Note that a key-value pair is *not* required for every frame between the track start frame and track stop frame. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detected object. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

> **EXAMPLE - Using detection_properties**: A component that detects text could add an entry to the detection_properties map where the key is `TRANSCRIPTION` and the value is a string representing the text found in the video segment.

#### MPFAudioTrack

Structure used to store the location of detected objects in an image.

* Constructor:

```c++
MPFAudioTrack()
MPFAudioTrack(
  int start,
  int stop,
  float confidence = -1,
  const Properties &detection_properties = {})
```
* Members:

| Member  | Data Type  | Description  |
|---|---|---|
| start_time| int | The time (0-based index, in ms) when the audio detection event started.  |
| stop_time| int | The time (0-based index, in ms) when the audio detection event stopped. |
| confidence | float | Represents the "quality" of the detection. Range:[0.0(low-quality), 1.0(high-quality)]. If the component is unable to supply a confidence value, it should return -1.0. |
| detection_properties | Properties | Optional additional information about the detection. There is no restriction on the keys or the number of entries that can be added to the Properties map. For best practice, keys should be in all CAPS. |

### MPFDetectionComponent Members

#### MPFDetectionError

Enum used to indicate the status of a `GetDetections` call. A component is not required to support all error types .

|  ENUM  |   Description  |
|---|---|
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

## Component Directory Structure
It is recommended that C++ components follow the following directory structure:

```
componentName/
  config/
    //Logging and other component-specific configuration
  descriptor/
    componentName.json
  lib/
    libComponentName.so //Compiled component library
```  


## Logging

It is recommended to use [Apache log4cxx](https://logging.apache.org/log4cxx/) for OpenMPF Component logging. Multiple instances of the same component can log to the same file. Logging content can span multiple lines.

Log files should be output to:
`${MPF_LOG_PATH}/${THIS_MPF_NODE}/log/<componentName>.log`

Each log statement must take the form:
`DATE TIME LEVEL CONTENT`

 The following log LEVELs are supported:
 `FATAL, ERROR, WARN,  INFO,  DEBUG, TRACE`.

For example:
`2016-02-09 13:42:42,341 INFO - Starting sample-component: [  OK  ]`

The following configuration can be used to match the format of other OpenMPF logs:

```xml
<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">

  <!-- Output the log message to log file-->
  <appender name="SAMPLECOMPONENT-FILE" class="org.apache.log4j.DailyRollingFileAppender">
    <param name="file" value="${MPF_LOG_PATH}/${THIS_MPF_NODE}/log/<componentName>.log" />
    <param name="DatePattern" value="'.'yyyy-MM-dd" />
    <layout class="org.apache.log4j.PatternLayout">
      <param name="ConversionPattern" value="%d %p [%t] %c{36}:%L - %m%n" />
    </layout>
  </appender>

  <logger name= "SampleComponent" additivity="false">
    <level value="INFO"/>
    <appender-ref ref="SAMPLECOMPONENT-FILE"/>
  </logger>

</log4j:configuration>
```