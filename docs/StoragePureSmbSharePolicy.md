# StoragePureSmbSharePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureSmbSharePolicy"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureSmbSharePolicy"]
**FullControl** | Pointer to **bool** | Whether the policy grants full control permissions. | [optional] [readonly] 
**Rules** | Pointer to [**[]StoragePureSmbSharePolicyRule**](StoragePureSmbSharePolicyRule.md) |  | [optional] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureSmbSharePolicy

`func NewStoragePureSmbSharePolicy(classId string, objectType string, ) *StoragePureSmbSharePolicy`

NewStoragePureSmbSharePolicy instantiates a new StoragePureSmbSharePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureSmbSharePolicyWithDefaults

`func NewStoragePureSmbSharePolicyWithDefaults() *StoragePureSmbSharePolicy`

NewStoragePureSmbSharePolicyWithDefaults instantiates a new StoragePureSmbSharePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureSmbSharePolicy) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureSmbSharePolicy) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureSmbSharePolicy) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureSmbSharePolicy) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureSmbSharePolicy) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureSmbSharePolicy) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetFullControl

`func (o *StoragePureSmbSharePolicy) GetFullControl() bool`

GetFullControl returns the FullControl field if non-nil, zero value otherwise.

### GetFullControlOk

`func (o *StoragePureSmbSharePolicy) GetFullControlOk() (*bool, bool)`

GetFullControlOk returns a tuple with the FullControl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullControl

`func (o *StoragePureSmbSharePolicy) SetFullControl(v bool)`

SetFullControl sets FullControl field to given value.

### HasFullControl

`func (o *StoragePureSmbSharePolicy) HasFullControl() bool`

HasFullControl returns a boolean if a field has been set.

### GetRules

`func (o *StoragePureSmbSharePolicy) GetRules() []StoragePureSmbSharePolicyRule`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *StoragePureSmbSharePolicy) GetRulesOk() (*[]StoragePureSmbSharePolicyRule, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *StoragePureSmbSharePolicy) SetRules(v []StoragePureSmbSharePolicyRule)`

SetRules sets Rules field to given value.

### HasRules

`func (o *StoragePureSmbSharePolicy) HasRules() bool`

HasRules returns a boolean if a field has been set.

### SetRulesNil

`func (o *StoragePureSmbSharePolicy) SetRulesNil(b bool)`

 SetRulesNil sets the value for Rules to be an explicit nil

### UnsetRules
`func (o *StoragePureSmbSharePolicy) UnsetRules()`

UnsetRules ensures that no value is present for Rules, not even an explicit nil
### GetArray

`func (o *StoragePureSmbSharePolicy) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureSmbSharePolicy) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureSmbSharePolicy) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureSmbSharePolicy) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureSmbSharePolicy) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureSmbSharePolicy) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureSmbSharePolicy) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureSmbSharePolicy) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureSmbSharePolicy) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureSmbSharePolicy) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureSmbSharePolicy) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureSmbSharePolicy) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


