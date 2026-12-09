# StoragePureObjectStoreAccessPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureObjectStoreAccessPolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureObjectStoreAccessPolicyRule"]
**Actions** | Pointer to **[]string** |  | [optional] 
**Conditions** | Pointer to [**NullableStoragePureObjectStoreAccessPolicyRuleConditions**](StoragePureObjectStoreAccessPolicyRuleConditions.md) |  | [optional] 
**Effect** | Pointer to **string** | Effect of this rule. When allow, the rule allows the given actions to be performed on the given resources, subject to the given conditions. | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object store access policy rule. | [optional] [readonly] 
**Policy** | Pointer to [**NullableStoragePureFlashBladeResourceReference**](StoragePureFlashBladeResourceReference.md) |  | [optional] 
**Resources** | Pointer to **[]string** |  | [optional] 

## Methods

### NewStoragePureObjectStoreAccessPolicyRule

`func NewStoragePureObjectStoreAccessPolicyRule(classId string, objectType string, ) *StoragePureObjectStoreAccessPolicyRule`

NewStoragePureObjectStoreAccessPolicyRule instantiates a new StoragePureObjectStoreAccessPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureObjectStoreAccessPolicyRuleWithDefaults

`func NewStoragePureObjectStoreAccessPolicyRuleWithDefaults() *StoragePureObjectStoreAccessPolicyRule`

NewStoragePureObjectStoreAccessPolicyRuleWithDefaults instantiates a new StoragePureObjectStoreAccessPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureObjectStoreAccessPolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureObjectStoreAccessPolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureObjectStoreAccessPolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureObjectStoreAccessPolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetActions

`func (o *StoragePureObjectStoreAccessPolicyRule) GetActions() []string`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetActionsOk() (*[]string, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *StoragePureObjectStoreAccessPolicyRule) SetActions(v []string)`

SetActions sets Actions field to given value.

### HasActions

`func (o *StoragePureObjectStoreAccessPolicyRule) HasActions() bool`

HasActions returns a boolean if a field has been set.

### SetActionsNil

`func (o *StoragePureObjectStoreAccessPolicyRule) SetActionsNil(b bool)`

 SetActionsNil sets the value for Actions to be an explicit nil

### UnsetActions
`func (o *StoragePureObjectStoreAccessPolicyRule) UnsetActions()`

UnsetActions ensures that no value is present for Actions, not even an explicit nil
### GetConditions

`func (o *StoragePureObjectStoreAccessPolicyRule) GetConditions() StoragePureObjectStoreAccessPolicyRuleConditions`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetConditionsOk() (*StoragePureObjectStoreAccessPolicyRuleConditions, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *StoragePureObjectStoreAccessPolicyRule) SetConditions(v StoragePureObjectStoreAccessPolicyRuleConditions)`

SetConditions sets Conditions field to given value.

### HasConditions

`func (o *StoragePureObjectStoreAccessPolicyRule) HasConditions() bool`

HasConditions returns a boolean if a field has been set.

### SetConditionsNil

`func (o *StoragePureObjectStoreAccessPolicyRule) SetConditionsNil(b bool)`

 SetConditionsNil sets the value for Conditions to be an explicit nil

### UnsetConditions
`func (o *StoragePureObjectStoreAccessPolicyRule) UnsetConditions()`

UnsetConditions ensures that no value is present for Conditions, not even an explicit nil
### GetEffect

`func (o *StoragePureObjectStoreAccessPolicyRule) GetEffect() string`

GetEffect returns the Effect field if non-nil, zero value otherwise.

### GetEffectOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetEffectOk() (*string, bool)`

GetEffectOk returns a tuple with the Effect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffect

`func (o *StoragePureObjectStoreAccessPolicyRule) SetEffect(v string)`

SetEffect sets Effect field to given value.

### HasEffect

`func (o *StoragePureObjectStoreAccessPolicyRule) HasEffect() bool`

HasEffect returns a boolean if a field has been set.

### GetName

`func (o *StoragePureObjectStoreAccessPolicyRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureObjectStoreAccessPolicyRule) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureObjectStoreAccessPolicyRule) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPolicy

`func (o *StoragePureObjectStoreAccessPolicyRule) GetPolicy() StoragePureFlashBladeResourceReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetPolicyOk() (*StoragePureFlashBladeResourceReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *StoragePureObjectStoreAccessPolicyRule) SetPolicy(v StoragePureFlashBladeResourceReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *StoragePureObjectStoreAccessPolicyRule) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.

### SetPolicyNil

`func (o *StoragePureObjectStoreAccessPolicyRule) SetPolicyNil(b bool)`

 SetPolicyNil sets the value for Policy to be an explicit nil

### UnsetPolicy
`func (o *StoragePureObjectStoreAccessPolicyRule) UnsetPolicy()`

UnsetPolicy ensures that no value is present for Policy, not even an explicit nil
### GetResources

`func (o *StoragePureObjectStoreAccessPolicyRule) GetResources() []string`

GetResources returns the Resources field if non-nil, zero value otherwise.

### GetResourcesOk

`func (o *StoragePureObjectStoreAccessPolicyRule) GetResourcesOk() (*[]string, bool)`

GetResourcesOk returns a tuple with the Resources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResources

`func (o *StoragePureObjectStoreAccessPolicyRule) SetResources(v []string)`

SetResources sets Resources field to given value.

### HasResources

`func (o *StoragePureObjectStoreAccessPolicyRule) HasResources() bool`

HasResources returns a boolean if a field has been set.

### SetResourcesNil

`func (o *StoragePureObjectStoreAccessPolicyRule) SetResourcesNil(b bool)`

 SetResourcesNil sets the value for Resources to be an explicit nil

### UnsetResources
`func (o *StoragePureObjectStoreAccessPolicyRule) UnsetResources()`

UnsetResources ensures that no value is present for Resources, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


