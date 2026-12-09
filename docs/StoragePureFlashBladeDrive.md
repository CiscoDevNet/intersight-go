# StoragePureFlashBladeDrive

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureFlashBladeDrive"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureFlashBladeDrive"]
**DriveId** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system. | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the drive (e.g., CH1.FB1.BAY1). | [optional] [readonly] 
**RawCapacity** | Pointer to **int64** | Raw storage capacity of the drive in bytes. | [optional] [readonly] 
**Status** | Pointer to **string** | Current status of the drive. Valid values are evacuated, evacuating, healthy, unhealthy, unused, and updating. | [optional] [readonly] 
**Type** | Pointer to **string** | The type of the drive module. Valid values are DFM and DFMe. | [optional] [readonly] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureFlashBladeDrive

`func NewStoragePureFlashBladeDrive(classId string, objectType string, ) *StoragePureFlashBladeDrive`

NewStoragePureFlashBladeDrive instantiates a new StoragePureFlashBladeDrive object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureFlashBladeDriveWithDefaults

`func NewStoragePureFlashBladeDriveWithDefaults() *StoragePureFlashBladeDrive`

NewStoragePureFlashBladeDriveWithDefaults instantiates a new StoragePureFlashBladeDrive object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureFlashBladeDrive) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureFlashBladeDrive) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureFlashBladeDrive) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureFlashBladeDrive) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureFlashBladeDrive) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureFlashBladeDrive) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetDriveId

`func (o *StoragePureFlashBladeDrive) GetDriveId() string`

GetDriveId returns the DriveId field if non-nil, zero value otherwise.

### GetDriveIdOk

`func (o *StoragePureFlashBladeDrive) GetDriveIdOk() (*string, bool)`

GetDriveIdOk returns a tuple with the DriveId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriveId

`func (o *StoragePureFlashBladeDrive) SetDriveId(v string)`

SetDriveId sets DriveId field to given value.

### HasDriveId

`func (o *StoragePureFlashBladeDrive) HasDriveId() bool`

HasDriveId returns a boolean if a field has been set.

### GetName

`func (o *StoragePureFlashBladeDrive) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureFlashBladeDrive) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureFlashBladeDrive) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureFlashBladeDrive) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRawCapacity

`func (o *StoragePureFlashBladeDrive) GetRawCapacity() int64`

GetRawCapacity returns the RawCapacity field if non-nil, zero value otherwise.

### GetRawCapacityOk

`func (o *StoragePureFlashBladeDrive) GetRawCapacityOk() (*int64, bool)`

GetRawCapacityOk returns a tuple with the RawCapacity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRawCapacity

`func (o *StoragePureFlashBladeDrive) SetRawCapacity(v int64)`

SetRawCapacity sets RawCapacity field to given value.

### HasRawCapacity

`func (o *StoragePureFlashBladeDrive) HasRawCapacity() bool`

HasRawCapacity returns a boolean if a field has been set.

### GetStatus

`func (o *StoragePureFlashBladeDrive) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *StoragePureFlashBladeDrive) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *StoragePureFlashBladeDrive) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *StoragePureFlashBladeDrive) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetType

`func (o *StoragePureFlashBladeDrive) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *StoragePureFlashBladeDrive) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *StoragePureFlashBladeDrive) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *StoragePureFlashBladeDrive) HasType() bool`

HasType returns a boolean if a field has been set.

### GetArray

`func (o *StoragePureFlashBladeDrive) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureFlashBladeDrive) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureFlashBladeDrive) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureFlashBladeDrive) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureFlashBladeDrive) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureFlashBladeDrive) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureFlashBladeDrive) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureFlashBladeDrive) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureFlashBladeDrive) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureFlashBladeDrive) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureFlashBladeDrive) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureFlashBladeDrive) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


