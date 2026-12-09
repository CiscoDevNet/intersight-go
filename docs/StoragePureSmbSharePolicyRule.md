# StoragePureSmbSharePolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureSmbSharePolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureSmbSharePolicyRule"]
**Change** | Pointer to **string** | Whether this rule allows changes to the SMB share. | [optional] [readonly] 
**FullControl** | Pointer to **string** | Whether this rule grants full control permissions. | [optional] [readonly] 
**Principal** | Pointer to **string** | Principal (user or group) this rule applies to. | [optional] [readonly] 
**Read** | Pointer to **string** | Whether this rule allows read access to the SMB share. | [optional] [readonly] 

## Methods

### NewStoragePureSmbSharePolicyRule

`func NewStoragePureSmbSharePolicyRule(classId string, objectType string, ) *StoragePureSmbSharePolicyRule`

NewStoragePureSmbSharePolicyRule instantiates a new StoragePureSmbSharePolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureSmbSharePolicyRuleWithDefaults

`func NewStoragePureSmbSharePolicyRuleWithDefaults() *StoragePureSmbSharePolicyRule`

NewStoragePureSmbSharePolicyRuleWithDefaults instantiates a new StoragePureSmbSharePolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureSmbSharePolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureSmbSharePolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureSmbSharePolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureSmbSharePolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureSmbSharePolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureSmbSharePolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetChange

`func (o *StoragePureSmbSharePolicyRule) GetChange() string`

GetChange returns the Change field if non-nil, zero value otherwise.

### GetChangeOk

`func (o *StoragePureSmbSharePolicyRule) GetChangeOk() (*string, bool)`

GetChangeOk returns a tuple with the Change field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChange

`func (o *StoragePureSmbSharePolicyRule) SetChange(v string)`

SetChange sets Change field to given value.

### HasChange

`func (o *StoragePureSmbSharePolicyRule) HasChange() bool`

HasChange returns a boolean if a field has been set.

### GetFullControl

`func (o *StoragePureSmbSharePolicyRule) GetFullControl() string`

GetFullControl returns the FullControl field if non-nil, zero value otherwise.

### GetFullControlOk

`func (o *StoragePureSmbSharePolicyRule) GetFullControlOk() (*string, bool)`

GetFullControlOk returns a tuple with the FullControl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullControl

`func (o *StoragePureSmbSharePolicyRule) SetFullControl(v string)`

SetFullControl sets FullControl field to given value.

### HasFullControl

`func (o *StoragePureSmbSharePolicyRule) HasFullControl() bool`

HasFullControl returns a boolean if a field has been set.

### GetPrincipal

`func (o *StoragePureSmbSharePolicyRule) GetPrincipal() string`

GetPrincipal returns the Principal field if non-nil, zero value otherwise.

### GetPrincipalOk

`func (o *StoragePureSmbSharePolicyRule) GetPrincipalOk() (*string, bool)`

GetPrincipalOk returns a tuple with the Principal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipal

`func (o *StoragePureSmbSharePolicyRule) SetPrincipal(v string)`

SetPrincipal sets Principal field to given value.

### HasPrincipal

`func (o *StoragePureSmbSharePolicyRule) HasPrincipal() bool`

HasPrincipal returns a boolean if a field has been set.

### GetRead

`func (o *StoragePureSmbSharePolicyRule) GetRead() string`

GetRead returns the Read field if non-nil, zero value otherwise.

### GetReadOk

`func (o *StoragePureSmbSharePolicyRule) GetReadOk() (*string, bool)`

GetReadOk returns a tuple with the Read field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRead

`func (o *StoragePureSmbSharePolicyRule) SetRead(v string)`

SetRead sets Read field to given value.

### HasRead

`func (o *StoragePureSmbSharePolicyRule) HasRead() bool`

HasRead returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


