# StoragePureBucketAccessPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureBucketAccessPolicy"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureBucketAccessPolicy"]
**BucketName** | Pointer to **string** | Name of the bucket this access policy belongs to. | [optional] [readonly] 
**Rules** | Pointer to [**[]StoragePureBucketAccessPolicyRule**](StoragePureBucketAccessPolicyRule.md) |  | [optional] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**Bucket** | Pointer to [**NullableStoragePureObjectBucketRelationship**](StoragePureObjectBucketRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureBucketAccessPolicy

`func NewStoragePureBucketAccessPolicy(classId string, objectType string, ) *StoragePureBucketAccessPolicy`

NewStoragePureBucketAccessPolicy instantiates a new StoragePureBucketAccessPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureBucketAccessPolicyWithDefaults

`func NewStoragePureBucketAccessPolicyWithDefaults() *StoragePureBucketAccessPolicy`

NewStoragePureBucketAccessPolicyWithDefaults instantiates a new StoragePureBucketAccessPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureBucketAccessPolicy) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureBucketAccessPolicy) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureBucketAccessPolicy) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureBucketAccessPolicy) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureBucketAccessPolicy) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureBucketAccessPolicy) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetBucketName

`func (o *StoragePureBucketAccessPolicy) GetBucketName() string`

GetBucketName returns the BucketName field if non-nil, zero value otherwise.

### GetBucketNameOk

`func (o *StoragePureBucketAccessPolicy) GetBucketNameOk() (*string, bool)`

GetBucketNameOk returns a tuple with the BucketName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucketName

`func (o *StoragePureBucketAccessPolicy) SetBucketName(v string)`

SetBucketName sets BucketName field to given value.

### HasBucketName

`func (o *StoragePureBucketAccessPolicy) HasBucketName() bool`

HasBucketName returns a boolean if a field has been set.

### GetRules

`func (o *StoragePureBucketAccessPolicy) GetRules() []StoragePureBucketAccessPolicyRule`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *StoragePureBucketAccessPolicy) GetRulesOk() (*[]StoragePureBucketAccessPolicyRule, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *StoragePureBucketAccessPolicy) SetRules(v []StoragePureBucketAccessPolicyRule)`

SetRules sets Rules field to given value.

### HasRules

`func (o *StoragePureBucketAccessPolicy) HasRules() bool`

HasRules returns a boolean if a field has been set.

### SetRulesNil

`func (o *StoragePureBucketAccessPolicy) SetRulesNil(b bool)`

 SetRulesNil sets the value for Rules to be an explicit nil

### UnsetRules
`func (o *StoragePureBucketAccessPolicy) UnsetRules()`

UnsetRules ensures that no value is present for Rules, not even an explicit nil
### GetArray

`func (o *StoragePureBucketAccessPolicy) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureBucketAccessPolicy) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureBucketAccessPolicy) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureBucketAccessPolicy) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureBucketAccessPolicy) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureBucketAccessPolicy) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetBucket

`func (o *StoragePureBucketAccessPolicy) GetBucket() StoragePureObjectBucketRelationship`

GetBucket returns the Bucket field if non-nil, zero value otherwise.

### GetBucketOk

`func (o *StoragePureBucketAccessPolicy) GetBucketOk() (*StoragePureObjectBucketRelationship, bool)`

GetBucketOk returns a tuple with the Bucket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucket

`func (o *StoragePureBucketAccessPolicy) SetBucket(v StoragePureObjectBucketRelationship)`

SetBucket sets Bucket field to given value.

### HasBucket

`func (o *StoragePureBucketAccessPolicy) HasBucket() bool`

HasBucket returns a boolean if a field has been set.

### SetBucketNil

`func (o *StoragePureBucketAccessPolicy) SetBucketNil(b bool)`

 SetBucketNil sets the value for Bucket to be an explicit nil

### UnsetBucket
`func (o *StoragePureBucketAccessPolicy) UnsetBucket()`

UnsetBucket ensures that no value is present for Bucket, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureBucketAccessPolicy) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureBucketAccessPolicy) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureBucketAccessPolicy) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureBucketAccessPolicy) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureBucketAccessPolicy) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureBucketAccessPolicy) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


