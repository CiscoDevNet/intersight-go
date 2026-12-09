# StoragePureSnapshotPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureSnapshotPolicy"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureSnapshotPolicy"]
**Interval** | Pointer to **int64** | How often to take a snapshot, in milliseconds. | [optional] [readonly] 
**Retention** | Pointer to **int64** | How long to keep snapshots taken by this rule, in milliseconds. | [optional] [readonly] 
**SnapshotTime** | Pointer to **int64** | Time of day to take a snapshot, in milliseconds since midnight. | [optional] [readonly] 
**TimeZone** | Pointer to **string** | Timezone for the snapshot schedule, in TZ database format (e.g. America/Los_Angeles). | [optional] [readonly] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureSnapshotPolicy

`func NewStoragePureSnapshotPolicy(classId string, objectType string, ) *StoragePureSnapshotPolicy`

NewStoragePureSnapshotPolicy instantiates a new StoragePureSnapshotPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureSnapshotPolicyWithDefaults

`func NewStoragePureSnapshotPolicyWithDefaults() *StoragePureSnapshotPolicy`

NewStoragePureSnapshotPolicyWithDefaults instantiates a new StoragePureSnapshotPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureSnapshotPolicy) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureSnapshotPolicy) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureSnapshotPolicy) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureSnapshotPolicy) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureSnapshotPolicy) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureSnapshotPolicy) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetInterval

`func (o *StoragePureSnapshotPolicy) GetInterval() int64`

GetInterval returns the Interval field if non-nil, zero value otherwise.

### GetIntervalOk

`func (o *StoragePureSnapshotPolicy) GetIntervalOk() (*int64, bool)`

GetIntervalOk returns a tuple with the Interval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterval

`func (o *StoragePureSnapshotPolicy) SetInterval(v int64)`

SetInterval sets Interval field to given value.

### HasInterval

`func (o *StoragePureSnapshotPolicy) HasInterval() bool`

HasInterval returns a boolean if a field has been set.

### GetRetention

`func (o *StoragePureSnapshotPolicy) GetRetention() int64`

GetRetention returns the Retention field if non-nil, zero value otherwise.

### GetRetentionOk

`func (o *StoragePureSnapshotPolicy) GetRetentionOk() (*int64, bool)`

GetRetentionOk returns a tuple with the Retention field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetention

`func (o *StoragePureSnapshotPolicy) SetRetention(v int64)`

SetRetention sets Retention field to given value.

### HasRetention

`func (o *StoragePureSnapshotPolicy) HasRetention() bool`

HasRetention returns a boolean if a field has been set.

### GetSnapshotTime

`func (o *StoragePureSnapshotPolicy) GetSnapshotTime() int64`

GetSnapshotTime returns the SnapshotTime field if non-nil, zero value otherwise.

### GetSnapshotTimeOk

`func (o *StoragePureSnapshotPolicy) GetSnapshotTimeOk() (*int64, bool)`

GetSnapshotTimeOk returns a tuple with the SnapshotTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnapshotTime

`func (o *StoragePureSnapshotPolicy) SetSnapshotTime(v int64)`

SetSnapshotTime sets SnapshotTime field to given value.

### HasSnapshotTime

`func (o *StoragePureSnapshotPolicy) HasSnapshotTime() bool`

HasSnapshotTime returns a boolean if a field has been set.

### GetTimeZone

`func (o *StoragePureSnapshotPolicy) GetTimeZone() string`

GetTimeZone returns the TimeZone field if non-nil, zero value otherwise.

### GetTimeZoneOk

`func (o *StoragePureSnapshotPolicy) GetTimeZoneOk() (*string, bool)`

GetTimeZoneOk returns a tuple with the TimeZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeZone

`func (o *StoragePureSnapshotPolicy) SetTimeZone(v string)`

SetTimeZone sets TimeZone field to given value.

### HasTimeZone

`func (o *StoragePureSnapshotPolicy) HasTimeZone() bool`

HasTimeZone returns a boolean if a field has been set.

### GetArray

`func (o *StoragePureSnapshotPolicy) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureSnapshotPolicy) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureSnapshotPolicy) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureSnapshotPolicy) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureSnapshotPolicy) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureSnapshotPolicy) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureSnapshotPolicy) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureSnapshotPolicy) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureSnapshotPolicy) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureSnapshotPolicy) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureSnapshotPolicy) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureSnapshotPolicy) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


