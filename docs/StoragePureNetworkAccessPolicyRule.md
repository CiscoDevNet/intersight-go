# StoragePureNetworkAccessPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureNetworkAccessPolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureNetworkAccessPolicyRule"]
**Client** | Pointer to **string** | Client specification (IP address or CIDR block) this rule applies to. | [optional] [readonly] 
**Effect** | Pointer to **string** | Effect of this rule (allow or deny). | [optional] [readonly] 
**Index** | Pointer to **int64** | Index of the rule determining evaluation order (lower index evaluated first). | [optional] [readonly] 
**Interfaces** | Pointer to **[]string** |  | [optional] 
**PolicyVersion** | Pointer to **string** | Version of the network access policy when this rule was last updated. | [optional] [readonly] 

## Methods

### NewStoragePureNetworkAccessPolicyRule

`func NewStoragePureNetworkAccessPolicyRule(classId string, objectType string, ) *StoragePureNetworkAccessPolicyRule`

NewStoragePureNetworkAccessPolicyRule instantiates a new StoragePureNetworkAccessPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureNetworkAccessPolicyRuleWithDefaults

`func NewStoragePureNetworkAccessPolicyRuleWithDefaults() *StoragePureNetworkAccessPolicyRule`

NewStoragePureNetworkAccessPolicyRuleWithDefaults instantiates a new StoragePureNetworkAccessPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureNetworkAccessPolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureNetworkAccessPolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureNetworkAccessPolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureNetworkAccessPolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureNetworkAccessPolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureNetworkAccessPolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetClient

`func (o *StoragePureNetworkAccessPolicyRule) GetClient() string`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *StoragePureNetworkAccessPolicyRule) GetClientOk() (*string, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *StoragePureNetworkAccessPolicyRule) SetClient(v string)`

SetClient sets Client field to given value.

### HasClient

`func (o *StoragePureNetworkAccessPolicyRule) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetEffect

`func (o *StoragePureNetworkAccessPolicyRule) GetEffect() string`

GetEffect returns the Effect field if non-nil, zero value otherwise.

### GetEffectOk

`func (o *StoragePureNetworkAccessPolicyRule) GetEffectOk() (*string, bool)`

GetEffectOk returns a tuple with the Effect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffect

`func (o *StoragePureNetworkAccessPolicyRule) SetEffect(v string)`

SetEffect sets Effect field to given value.

### HasEffect

`func (o *StoragePureNetworkAccessPolicyRule) HasEffect() bool`

HasEffect returns a boolean if a field has been set.

### GetIndex

`func (o *StoragePureNetworkAccessPolicyRule) GetIndex() int64`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *StoragePureNetworkAccessPolicyRule) GetIndexOk() (*int64, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *StoragePureNetworkAccessPolicyRule) SetIndex(v int64)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *StoragePureNetworkAccessPolicyRule) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetInterfaces

`func (o *StoragePureNetworkAccessPolicyRule) GetInterfaces() []string`

GetInterfaces returns the Interfaces field if non-nil, zero value otherwise.

### GetInterfacesOk

`func (o *StoragePureNetworkAccessPolicyRule) GetInterfacesOk() (*[]string, bool)`

GetInterfacesOk returns a tuple with the Interfaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterfaces

`func (o *StoragePureNetworkAccessPolicyRule) SetInterfaces(v []string)`

SetInterfaces sets Interfaces field to given value.

### HasInterfaces

`func (o *StoragePureNetworkAccessPolicyRule) HasInterfaces() bool`

HasInterfaces returns a boolean if a field has been set.

### SetInterfacesNil

`func (o *StoragePureNetworkAccessPolicyRule) SetInterfacesNil(b bool)`

 SetInterfacesNil sets the value for Interfaces to be an explicit nil

### UnsetInterfaces
`func (o *StoragePureNetworkAccessPolicyRule) UnsetInterfaces()`

UnsetInterfaces ensures that no value is present for Interfaces, not even an explicit nil
### GetPolicyVersion

`func (o *StoragePureNetworkAccessPolicyRule) GetPolicyVersion() string`

GetPolicyVersion returns the PolicyVersion field if non-nil, zero value otherwise.

### GetPolicyVersionOk

`func (o *StoragePureNetworkAccessPolicyRule) GetPolicyVersionOk() (*string, bool)`

GetPolicyVersionOk returns a tuple with the PolicyVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyVersion

`func (o *StoragePureNetworkAccessPolicyRule) SetPolicyVersion(v string)`

SetPolicyVersion sets PolicyVersion field to given value.

### HasPolicyVersion

`func (o *StoragePureNetworkAccessPolicyRule) HasPolicyVersion() bool`

HasPolicyVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


