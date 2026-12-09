# StoragePureFlashBladeBasePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. The enum values provides the list of concrete types that can be instantiated from this abstract type. | 
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. The enum values provides the list of concrete types that can be instantiated from this abstract type. | 
**Account** | Pointer to [**NullableStoragePureFlashBladeResourceReference**](StoragePureFlashBladeResourceReference.md) |  | [optional] 
**CreatedTime** | Pointer to **int64** | Creation timestamp in milliseconds since epoch. | [optional] [readonly] 
**Description** | Pointer to **string** | Description of the FlashBlade policy. | [optional] [readonly] 
**IsEnabled** | Pointer to **bool** | Whether the policy is enabled. | [optional] [readonly] 
**IsLocal** | Pointer to **bool** | Whether the policy is defined on this array vs remote/replicated. | [optional] [readonly] 
**Location** | Pointer to [**NullableStoragePureFlashBladeResourceReference**](StoragePureFlashBladeResourceReference.md) |  | [optional] 
**Name** | Pointer to **string** | Canonical name of the FlashBlade policy. | [optional] [readonly] 
**PolicyId** | Pointer to **string** | Globally unique identifier (UUID) of the policy. | [optional] [readonly] 
**PolicyType** | Pointer to **string** | Logical type of the policy (e.g., snapshot, NFS, qos, object-store-access). | [optional] [readonly] 
**ResourceType** | Pointer to **string** | Resource type of the policy (e.g., object-store-access-policies, qos-policies). | [optional] [readonly] 
**UpdatedTime** | Pointer to **int64** | Last update timestamp in milliseconds since epoch. | [optional] [readonly] 

## Methods

### NewStoragePureFlashBladeBasePolicy

`func NewStoragePureFlashBladeBasePolicy(classId string, objectType string, ) *StoragePureFlashBladeBasePolicy`

NewStoragePureFlashBladeBasePolicy instantiates a new StoragePureFlashBladeBasePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureFlashBladeBasePolicyWithDefaults

`func NewStoragePureFlashBladeBasePolicyWithDefaults() *StoragePureFlashBladeBasePolicy`

NewStoragePureFlashBladeBasePolicyWithDefaults instantiates a new StoragePureFlashBladeBasePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureFlashBladeBasePolicy) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureFlashBladeBasePolicy) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureFlashBladeBasePolicy) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureFlashBladeBasePolicy) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureFlashBladeBasePolicy) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureFlashBladeBasePolicy) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAccount

`func (o *StoragePureFlashBladeBasePolicy) GetAccount() StoragePureFlashBladeResourceReference`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *StoragePureFlashBladeBasePolicy) GetAccountOk() (*StoragePureFlashBladeResourceReference, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *StoragePureFlashBladeBasePolicy) SetAccount(v StoragePureFlashBladeResourceReference)`

SetAccount sets Account field to given value.

### HasAccount

`func (o *StoragePureFlashBladeBasePolicy) HasAccount() bool`

HasAccount returns a boolean if a field has been set.

### SetAccountNil

`func (o *StoragePureFlashBladeBasePolicy) SetAccountNil(b bool)`

 SetAccountNil sets the value for Account to be an explicit nil

### UnsetAccount
`func (o *StoragePureFlashBladeBasePolicy) UnsetAccount()`

UnsetAccount ensures that no value is present for Account, not even an explicit nil
### GetCreatedTime

`func (o *StoragePureFlashBladeBasePolicy) GetCreatedTime() int64`

GetCreatedTime returns the CreatedTime field if non-nil, zero value otherwise.

### GetCreatedTimeOk

`func (o *StoragePureFlashBladeBasePolicy) GetCreatedTimeOk() (*int64, bool)`

GetCreatedTimeOk returns a tuple with the CreatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTime

`func (o *StoragePureFlashBladeBasePolicy) SetCreatedTime(v int64)`

SetCreatedTime sets CreatedTime field to given value.

### HasCreatedTime

`func (o *StoragePureFlashBladeBasePolicy) HasCreatedTime() bool`

HasCreatedTime returns a boolean if a field has been set.

### GetDescription

`func (o *StoragePureFlashBladeBasePolicy) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *StoragePureFlashBladeBasePolicy) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *StoragePureFlashBladeBasePolicy) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *StoragePureFlashBladeBasePolicy) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetIsEnabled

`func (o *StoragePureFlashBladeBasePolicy) GetIsEnabled() bool`

GetIsEnabled returns the IsEnabled field if non-nil, zero value otherwise.

### GetIsEnabledOk

`func (o *StoragePureFlashBladeBasePolicy) GetIsEnabledOk() (*bool, bool)`

GetIsEnabledOk returns a tuple with the IsEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEnabled

`func (o *StoragePureFlashBladeBasePolicy) SetIsEnabled(v bool)`

SetIsEnabled sets IsEnabled field to given value.

### HasIsEnabled

`func (o *StoragePureFlashBladeBasePolicy) HasIsEnabled() bool`

HasIsEnabled returns a boolean if a field has been set.

### GetIsLocal

`func (o *StoragePureFlashBladeBasePolicy) GetIsLocal() bool`

GetIsLocal returns the IsLocal field if non-nil, zero value otherwise.

### GetIsLocalOk

`func (o *StoragePureFlashBladeBasePolicy) GetIsLocalOk() (*bool, bool)`

GetIsLocalOk returns a tuple with the IsLocal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLocal

`func (o *StoragePureFlashBladeBasePolicy) SetIsLocal(v bool)`

SetIsLocal sets IsLocal field to given value.

### HasIsLocal

`func (o *StoragePureFlashBladeBasePolicy) HasIsLocal() bool`

HasIsLocal returns a boolean if a field has been set.

### GetLocation

`func (o *StoragePureFlashBladeBasePolicy) GetLocation() StoragePureFlashBladeResourceReference`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *StoragePureFlashBladeBasePolicy) GetLocationOk() (*StoragePureFlashBladeResourceReference, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *StoragePureFlashBladeBasePolicy) SetLocation(v StoragePureFlashBladeResourceReference)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *StoragePureFlashBladeBasePolicy) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### SetLocationNil

`func (o *StoragePureFlashBladeBasePolicy) SetLocationNil(b bool)`

 SetLocationNil sets the value for Location to be an explicit nil

### UnsetLocation
`func (o *StoragePureFlashBladeBasePolicy) UnsetLocation()`

UnsetLocation ensures that no value is present for Location, not even an explicit nil
### GetName

`func (o *StoragePureFlashBladeBasePolicy) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureFlashBladeBasePolicy) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureFlashBladeBasePolicy) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureFlashBladeBasePolicy) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPolicyId

`func (o *StoragePureFlashBladeBasePolicy) GetPolicyId() string`

GetPolicyId returns the PolicyId field if non-nil, zero value otherwise.

### GetPolicyIdOk

`func (o *StoragePureFlashBladeBasePolicy) GetPolicyIdOk() (*string, bool)`

GetPolicyIdOk returns a tuple with the PolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyId

`func (o *StoragePureFlashBladeBasePolicy) SetPolicyId(v string)`

SetPolicyId sets PolicyId field to given value.

### HasPolicyId

`func (o *StoragePureFlashBladeBasePolicy) HasPolicyId() bool`

HasPolicyId returns a boolean if a field has been set.

### GetPolicyType

`func (o *StoragePureFlashBladeBasePolicy) GetPolicyType() string`

GetPolicyType returns the PolicyType field if non-nil, zero value otherwise.

### GetPolicyTypeOk

`func (o *StoragePureFlashBladeBasePolicy) GetPolicyTypeOk() (*string, bool)`

GetPolicyTypeOk returns a tuple with the PolicyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyType

`func (o *StoragePureFlashBladeBasePolicy) SetPolicyType(v string)`

SetPolicyType sets PolicyType field to given value.

### HasPolicyType

`func (o *StoragePureFlashBladeBasePolicy) HasPolicyType() bool`

HasPolicyType returns a boolean if a field has been set.

### GetResourceType

`func (o *StoragePureFlashBladeBasePolicy) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *StoragePureFlashBladeBasePolicy) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *StoragePureFlashBladeBasePolicy) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.

### HasResourceType

`func (o *StoragePureFlashBladeBasePolicy) HasResourceType() bool`

HasResourceType returns a boolean if a field has been set.

### GetUpdatedTime

`func (o *StoragePureFlashBladeBasePolicy) GetUpdatedTime() int64`

GetUpdatedTime returns the UpdatedTime field if non-nil, zero value otherwise.

### GetUpdatedTimeOk

`func (o *StoragePureFlashBladeBasePolicy) GetUpdatedTimeOk() (*int64, bool)`

GetUpdatedTimeOk returns a tuple with the UpdatedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTime

`func (o *StoragePureFlashBladeBasePolicy) SetUpdatedTime(v int64)`

SetUpdatedTime sets UpdatedTime field to given value.

### HasUpdatedTime

`func (o *StoragePureFlashBladeBasePolicy) HasUpdatedTime() bool`

HasUpdatedTime returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


