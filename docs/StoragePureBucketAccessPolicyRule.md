# StoragePureBucketAccessPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureBucketAccessPolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureBucketAccessPolicyRule"]
**Actions** | Pointer to **[]string** |  | [optional] 
**Effect** | Pointer to **string** | Effect of this rule (allow or deny). | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the bucket access policy rule. | [optional] [readonly] 
**Principals** | Pointer to [**NullableStoragePureBucketAccessPolicyPrincipals**](StoragePureBucketAccessPolicyPrincipals.md) |  | [optional] 
**Resources** | Pointer to **[]string** |  | [optional] 

## Methods

### NewStoragePureBucketAccessPolicyRule

`func NewStoragePureBucketAccessPolicyRule(classId string, objectType string, ) *StoragePureBucketAccessPolicyRule`

NewStoragePureBucketAccessPolicyRule instantiates a new StoragePureBucketAccessPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureBucketAccessPolicyRuleWithDefaults

`func NewStoragePureBucketAccessPolicyRuleWithDefaults() *StoragePureBucketAccessPolicyRule`

NewStoragePureBucketAccessPolicyRuleWithDefaults instantiates a new StoragePureBucketAccessPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureBucketAccessPolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureBucketAccessPolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureBucketAccessPolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureBucketAccessPolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureBucketAccessPolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureBucketAccessPolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetActions

`func (o *StoragePureBucketAccessPolicyRule) GetActions() []string`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *StoragePureBucketAccessPolicyRule) GetActionsOk() (*[]string, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *StoragePureBucketAccessPolicyRule) SetActions(v []string)`

SetActions sets Actions field to given value.

### HasActions

`func (o *StoragePureBucketAccessPolicyRule) HasActions() bool`

HasActions returns a boolean if a field has been set.

### SetActionsNil

`func (o *StoragePureBucketAccessPolicyRule) SetActionsNil(b bool)`

 SetActionsNil sets the value for Actions to be an explicit nil

### UnsetActions
`func (o *StoragePureBucketAccessPolicyRule) UnsetActions()`

UnsetActions ensures that no value is present for Actions, not even an explicit nil
### GetEffect

`func (o *StoragePureBucketAccessPolicyRule) GetEffect() string`

GetEffect returns the Effect field if non-nil, zero value otherwise.

### GetEffectOk

`func (o *StoragePureBucketAccessPolicyRule) GetEffectOk() (*string, bool)`

GetEffectOk returns a tuple with the Effect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffect

`func (o *StoragePureBucketAccessPolicyRule) SetEffect(v string)`

SetEffect sets Effect field to given value.

### HasEffect

`func (o *StoragePureBucketAccessPolicyRule) HasEffect() bool`

HasEffect returns a boolean if a field has been set.

### GetName

`func (o *StoragePureBucketAccessPolicyRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureBucketAccessPolicyRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureBucketAccessPolicyRule) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureBucketAccessPolicyRule) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPrincipals

`func (o *StoragePureBucketAccessPolicyRule) GetPrincipals() StoragePureBucketAccessPolicyPrincipals`

GetPrincipals returns the Principals field if non-nil, zero value otherwise.

### GetPrincipalsOk

`func (o *StoragePureBucketAccessPolicyRule) GetPrincipalsOk() (*StoragePureBucketAccessPolicyPrincipals, bool)`

GetPrincipalsOk returns a tuple with the Principals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipals

`func (o *StoragePureBucketAccessPolicyRule) SetPrincipals(v StoragePureBucketAccessPolicyPrincipals)`

SetPrincipals sets Principals field to given value.

### HasPrincipals

`func (o *StoragePureBucketAccessPolicyRule) HasPrincipals() bool`

HasPrincipals returns a boolean if a field has been set.

### SetPrincipalsNil

`func (o *StoragePureBucketAccessPolicyRule) SetPrincipalsNil(b bool)`

 SetPrincipalsNil sets the value for Principals to be an explicit nil

### UnsetPrincipals
`func (o *StoragePureBucketAccessPolicyRule) UnsetPrincipals()`

UnsetPrincipals ensures that no value is present for Principals, not even an explicit nil
### GetResources

`func (o *StoragePureBucketAccessPolicyRule) GetResources() []string`

GetResources returns the Resources field if non-nil, zero value otherwise.

### GetResourcesOk

`func (o *StoragePureBucketAccessPolicyRule) GetResourcesOk() (*[]string, bool)`

GetResourcesOk returns a tuple with the Resources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResources

`func (o *StoragePureBucketAccessPolicyRule) SetResources(v []string)`

SetResources sets Resources field to given value.

### HasResources

`func (o *StoragePureBucketAccessPolicyRule) HasResources() bool`

HasResources returns a boolean if a field has been set.

### SetResourcesNil

`func (o *StoragePureBucketAccessPolicyRule) SetResourcesNil(b bool)`

 SetResourcesNil sets the value for Resources to be an explicit nil

### UnsetResources
`func (o *StoragePureBucketAccessPolicyRule) UnsetResources()`

UnsetResources ensures that no value is present for Resources, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


