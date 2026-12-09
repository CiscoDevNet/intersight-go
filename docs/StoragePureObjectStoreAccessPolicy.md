# StoragePureObjectStoreAccessPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureObjectStoreAccessPolicy"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureObjectStoreAccessPolicy"]
**Arn** | Pointer to **string** | Amazon Resource Name (ARN) of the policy. | [optional] [readonly] 
**Rules** | Pointer to [**[]StoragePureObjectStoreAccessPolicyRule**](StoragePureObjectStoreAccessPolicyRule.md) |  | [optional] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**ObjectStoreUsers** | Pointer to [**[]StoragePureObjectStoreUserRelationship**](StoragePureObjectStoreUserRelationship.md) | An array of relationships to storagePureObjectStoreUser resources. | [optional] [readonly] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureObjectStoreAccessPolicy

`func NewStoragePureObjectStoreAccessPolicy(classId string, objectType string, ) *StoragePureObjectStoreAccessPolicy`

NewStoragePureObjectStoreAccessPolicy instantiates a new StoragePureObjectStoreAccessPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureObjectStoreAccessPolicyWithDefaults

`func NewStoragePureObjectStoreAccessPolicyWithDefaults() *StoragePureObjectStoreAccessPolicy`

NewStoragePureObjectStoreAccessPolicyWithDefaults instantiates a new StoragePureObjectStoreAccessPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureObjectStoreAccessPolicy) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureObjectStoreAccessPolicy) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureObjectStoreAccessPolicy) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureObjectStoreAccessPolicy) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureObjectStoreAccessPolicy) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureObjectStoreAccessPolicy) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetArn

`func (o *StoragePureObjectStoreAccessPolicy) GetArn() string`

GetArn returns the Arn field if non-nil, zero value otherwise.

### GetArnOk

`func (o *StoragePureObjectStoreAccessPolicy) GetArnOk() (*string, bool)`

GetArnOk returns a tuple with the Arn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArn

`func (o *StoragePureObjectStoreAccessPolicy) SetArn(v string)`

SetArn sets Arn field to given value.

### HasArn

`func (o *StoragePureObjectStoreAccessPolicy) HasArn() bool`

HasArn returns a boolean if a field has been set.

### GetRules

`func (o *StoragePureObjectStoreAccessPolicy) GetRules() []StoragePureObjectStoreAccessPolicyRule`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *StoragePureObjectStoreAccessPolicy) GetRulesOk() (*[]StoragePureObjectStoreAccessPolicyRule, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *StoragePureObjectStoreAccessPolicy) SetRules(v []StoragePureObjectStoreAccessPolicyRule)`

SetRules sets Rules field to given value.

### HasRules

`func (o *StoragePureObjectStoreAccessPolicy) HasRules() bool`

HasRules returns a boolean if a field has been set.

### SetRulesNil

`func (o *StoragePureObjectStoreAccessPolicy) SetRulesNil(b bool)`

 SetRulesNil sets the value for Rules to be an explicit nil

### UnsetRules
`func (o *StoragePureObjectStoreAccessPolicy) UnsetRules()`

UnsetRules ensures that no value is present for Rules, not even an explicit nil
### GetArray

`func (o *StoragePureObjectStoreAccessPolicy) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureObjectStoreAccessPolicy) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureObjectStoreAccessPolicy) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureObjectStoreAccessPolicy) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureObjectStoreAccessPolicy) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureObjectStoreAccessPolicy) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetObjectStoreUsers

`func (o *StoragePureObjectStoreAccessPolicy) GetObjectStoreUsers() []StoragePureObjectStoreUserRelationship`

GetObjectStoreUsers returns the ObjectStoreUsers field if non-nil, zero value otherwise.

### GetObjectStoreUsersOk

`func (o *StoragePureObjectStoreAccessPolicy) GetObjectStoreUsersOk() (*[]StoragePureObjectStoreUserRelationship, bool)`

GetObjectStoreUsersOk returns a tuple with the ObjectStoreUsers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectStoreUsers

`func (o *StoragePureObjectStoreAccessPolicy) SetObjectStoreUsers(v []StoragePureObjectStoreUserRelationship)`

SetObjectStoreUsers sets ObjectStoreUsers field to given value.

### HasObjectStoreUsers

`func (o *StoragePureObjectStoreAccessPolicy) HasObjectStoreUsers() bool`

HasObjectStoreUsers returns a boolean if a field has been set.

### SetObjectStoreUsersNil

`func (o *StoragePureObjectStoreAccessPolicy) SetObjectStoreUsersNil(b bool)`

 SetObjectStoreUsersNil sets the value for ObjectStoreUsers to be an explicit nil

### UnsetObjectStoreUsers
`func (o *StoragePureObjectStoreAccessPolicy) UnsetObjectStoreUsers()`

UnsetObjectStoreUsers ensures that no value is present for ObjectStoreUsers, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureObjectStoreAccessPolicy) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureObjectStoreAccessPolicy) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureObjectStoreAccessPolicy) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureObjectStoreAccessPolicy) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureObjectStoreAccessPolicy) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureObjectStoreAccessPolicy) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


