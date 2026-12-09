# StoragePureSmbClientPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureSmbClientPolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureSmbClientPolicyRule"]
**Client** | Pointer to **string** | Client specification (IP address or CIDR block) this rule applies to. | [optional] [readonly] 
**Encryption** | Pointer to **string** | SMB encryption mode for this rule (optional, required, or disabled). | [optional] [readonly] 
**Index** | Pointer to **int64** | Index of the rule determining evaluation order (lower index evaluated first). | [optional] [readonly] 
**Permission** | Pointer to **string** | Permissions granted by this rule (r, w, x combinations). | [optional] [readonly] 

## Methods

### NewStoragePureSmbClientPolicyRule

`func NewStoragePureSmbClientPolicyRule(classId string, objectType string, ) *StoragePureSmbClientPolicyRule`

NewStoragePureSmbClientPolicyRule instantiates a new StoragePureSmbClientPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureSmbClientPolicyRuleWithDefaults

`func NewStoragePureSmbClientPolicyRuleWithDefaults() *StoragePureSmbClientPolicyRule`

NewStoragePureSmbClientPolicyRuleWithDefaults instantiates a new StoragePureSmbClientPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureSmbClientPolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureSmbClientPolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureSmbClientPolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureSmbClientPolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureSmbClientPolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureSmbClientPolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetClient

`func (o *StoragePureSmbClientPolicyRule) GetClient() string`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *StoragePureSmbClientPolicyRule) GetClientOk() (*string, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *StoragePureSmbClientPolicyRule) SetClient(v string)`

SetClient sets Client field to given value.

### HasClient

`func (o *StoragePureSmbClientPolicyRule) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetEncryption

`func (o *StoragePureSmbClientPolicyRule) GetEncryption() string`

GetEncryption returns the Encryption field if non-nil, zero value otherwise.

### GetEncryptionOk

`func (o *StoragePureSmbClientPolicyRule) GetEncryptionOk() (*string, bool)`

GetEncryptionOk returns a tuple with the Encryption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncryption

`func (o *StoragePureSmbClientPolicyRule) SetEncryption(v string)`

SetEncryption sets Encryption field to given value.

### HasEncryption

`func (o *StoragePureSmbClientPolicyRule) HasEncryption() bool`

HasEncryption returns a boolean if a field has been set.

### GetIndex

`func (o *StoragePureSmbClientPolicyRule) GetIndex() int64`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *StoragePureSmbClientPolicyRule) GetIndexOk() (*int64, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *StoragePureSmbClientPolicyRule) SetIndex(v int64)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *StoragePureSmbClientPolicyRule) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetPermission

`func (o *StoragePureSmbClientPolicyRule) GetPermission() string`

GetPermission returns the Permission field if non-nil, zero value otherwise.

### GetPermissionOk

`func (o *StoragePureSmbClientPolicyRule) GetPermissionOk() (*string, bool)`

GetPermissionOk returns a tuple with the Permission field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermission

`func (o *StoragePureSmbClientPolicyRule) SetPermission(v string)`

SetPermission sets Permission field to given value.

### HasPermission

`func (o *StoragePureSmbClientPolicyRule) HasPermission() bool`

HasPermission returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


