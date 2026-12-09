# SoftwarerepositoryLocalMachine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "softwarerepository.LocalMachine"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "softwarerepository.LocalMachine"]
**DownloadUrl** | Pointer to **string** | When the import action in the file MO is updated with &#39;GeneratePreSignedDownloadUrl&#39;, Intersight returns a pre-signed URL in this property as part of the patch response. The user is expected to subsequently download the file using this URL. | [optional] [readonly] 
**PartSize** | Pointer to **int64** | The chunk size (in bytes) for each part of the file to be uploaded. | [optional] 
**UploadUrl** | Pointer to **string** | A pre-signed upload URL returned only in the response that creates a file with &#39;LocalMachine&#39; as its source and &#39;GeneratePreSignedUploadUrl&#39; as its import action. The URL is not stored or returned by subsequent reads or updates and cannot be supplied by the client. Upload the file content using this URL, then set the file&#39;s import action to &#39;CompleteImportProcess&#39;. | [optional] 
**UploadUrls** | Pointer to **[]string** |  | [optional] 

## Methods

### NewSoftwarerepositoryLocalMachine

`func NewSoftwarerepositoryLocalMachine(classId string, objectType string, ) *SoftwarerepositoryLocalMachine`

NewSoftwarerepositoryLocalMachine instantiates a new SoftwarerepositoryLocalMachine object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSoftwarerepositoryLocalMachineWithDefaults

`func NewSoftwarerepositoryLocalMachineWithDefaults() *SoftwarerepositoryLocalMachine`

NewSoftwarerepositoryLocalMachineWithDefaults instantiates a new SoftwarerepositoryLocalMachine object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *SoftwarerepositoryLocalMachine) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *SoftwarerepositoryLocalMachine) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *SoftwarerepositoryLocalMachine) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *SoftwarerepositoryLocalMachine) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *SoftwarerepositoryLocalMachine) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *SoftwarerepositoryLocalMachine) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetDownloadUrl

`func (o *SoftwarerepositoryLocalMachine) GetDownloadUrl() string`

GetDownloadUrl returns the DownloadUrl field if non-nil, zero value otherwise.

### GetDownloadUrlOk

`func (o *SoftwarerepositoryLocalMachine) GetDownloadUrlOk() (*string, bool)`

GetDownloadUrlOk returns a tuple with the DownloadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadUrl

`func (o *SoftwarerepositoryLocalMachine) SetDownloadUrl(v string)`

SetDownloadUrl sets DownloadUrl field to given value.

### HasDownloadUrl

`func (o *SoftwarerepositoryLocalMachine) HasDownloadUrl() bool`

HasDownloadUrl returns a boolean if a field has been set.

### GetPartSize

`func (o *SoftwarerepositoryLocalMachine) GetPartSize() int64`

GetPartSize returns the PartSize field if non-nil, zero value otherwise.

### GetPartSizeOk

`func (o *SoftwarerepositoryLocalMachine) GetPartSizeOk() (*int64, bool)`

GetPartSizeOk returns a tuple with the PartSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartSize

`func (o *SoftwarerepositoryLocalMachine) SetPartSize(v int64)`

SetPartSize sets PartSize field to given value.

### HasPartSize

`func (o *SoftwarerepositoryLocalMachine) HasPartSize() bool`

HasPartSize returns a boolean if a field has been set.

### GetUploadUrl

`func (o *SoftwarerepositoryLocalMachine) GetUploadUrl() string`

GetUploadUrl returns the UploadUrl field if non-nil, zero value otherwise.

### GetUploadUrlOk

`func (o *SoftwarerepositoryLocalMachine) GetUploadUrlOk() (*string, bool)`

GetUploadUrlOk returns a tuple with the UploadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadUrl

`func (o *SoftwarerepositoryLocalMachine) SetUploadUrl(v string)`

SetUploadUrl sets UploadUrl field to given value.

### HasUploadUrl

`func (o *SoftwarerepositoryLocalMachine) HasUploadUrl() bool`

HasUploadUrl returns a boolean if a field has been set.

### GetUploadUrls

`func (o *SoftwarerepositoryLocalMachine) GetUploadUrls() []string`

GetUploadUrls returns the UploadUrls field if non-nil, zero value otherwise.

### GetUploadUrlsOk

`func (o *SoftwarerepositoryLocalMachine) GetUploadUrlsOk() (*[]string, bool)`

GetUploadUrlsOk returns a tuple with the UploadUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadUrls

`func (o *SoftwarerepositoryLocalMachine) SetUploadUrls(v []string)`

SetUploadUrls sets UploadUrls field to given value.

### HasUploadUrls

`func (o *SoftwarerepositoryLocalMachine) HasUploadUrls() bool`

HasUploadUrls returns a boolean if a field has been set.

### SetUploadUrlsNil

`func (o *SoftwarerepositoryLocalMachine) SetUploadUrlsNil(b bool)`

 SetUploadUrlsNil sets the value for UploadUrls to be an explicit nil

### UnsetUploadUrls
`func (o *SoftwarerepositoryLocalMachine) UnsetUploadUrls()`

UnsetUploadUrls ensures that no value is present for UploadUrls, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


