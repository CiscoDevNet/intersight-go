# StorageActionCode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.ActionCode"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.ActionCode"]
**AccLocation** | Pointer to **string** | Acc location defines the specific hardware component where the alert or fault occurred. | [optional] [readonly] 
**ActionCode** | Pointer to **string** | Action code is a specific diagnostic identifier generated from system logs, Service Information Messages (SIMs), or sense data to pinpoint the most likely failed hardware parts or required service actions. | [optional] [readonly] 
**PossibleFailureParts** | Pointer to **string** | Possible Failure Parts associated with the alerts. | [optional] [readonly] 

## Methods

### NewStorageActionCode

`func NewStorageActionCode(classId string, objectType string, ) *StorageActionCode`

NewStorageActionCode instantiates a new StorageActionCode object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStorageActionCodeWithDefaults

`func NewStorageActionCodeWithDefaults() *StorageActionCode`

NewStorageActionCodeWithDefaults instantiates a new StorageActionCode object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StorageActionCode) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StorageActionCode) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StorageActionCode) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StorageActionCode) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StorageActionCode) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StorageActionCode) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAccLocation

`func (o *StorageActionCode) GetAccLocation() string`

GetAccLocation returns the AccLocation field if non-nil, zero value otherwise.

### GetAccLocationOk

`func (o *StorageActionCode) GetAccLocationOk() (*string, bool)`

GetAccLocationOk returns a tuple with the AccLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccLocation

`func (o *StorageActionCode) SetAccLocation(v string)`

SetAccLocation sets AccLocation field to given value.

### HasAccLocation

`func (o *StorageActionCode) HasAccLocation() bool`

HasAccLocation returns a boolean if a field has been set.

### GetActionCode

`func (o *StorageActionCode) GetActionCode() string`

GetActionCode returns the ActionCode field if non-nil, zero value otherwise.

### GetActionCodeOk

`func (o *StorageActionCode) GetActionCodeOk() (*string, bool)`

GetActionCodeOk returns a tuple with the ActionCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionCode

`func (o *StorageActionCode) SetActionCode(v string)`

SetActionCode sets ActionCode field to given value.

### HasActionCode

`func (o *StorageActionCode) HasActionCode() bool`

HasActionCode returns a boolean if a field has been set.

### GetPossibleFailureParts

`func (o *StorageActionCode) GetPossibleFailureParts() string`

GetPossibleFailureParts returns the PossibleFailureParts field if non-nil, zero value otherwise.

### GetPossibleFailurePartsOk

`func (o *StorageActionCode) GetPossibleFailurePartsOk() (*string, bool)`

GetPossibleFailurePartsOk returns a tuple with the PossibleFailureParts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPossibleFailureParts

`func (o *StorageActionCode) SetPossibleFailureParts(v string)`

SetPossibleFailureParts sets PossibleFailureParts field to given value.

### HasPossibleFailureParts

`func (o *StorageActionCode) HasPossibleFailureParts() bool`

HasPossibleFailureParts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


