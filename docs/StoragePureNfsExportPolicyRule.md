# StoragePureNfsExportPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureNfsExportPolicyRule"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureNfsExportPolicyRule"]
**Access** | Pointer to **string** | Access type for this rule (allow or deny). | [optional] [readonly] 
**AnonymousGid** | Pointer to **string** | Numeric group ID used for anonymous requests. | [optional] [readonly] 
**AnonymousUid** | Pointer to **string** | Numeric user ID used for anonymous requests. | [optional] [readonly] 
**Atime** | Pointer to **bool** | Whether the file access time (atime) is updated when files are read under this rule. Disabling atime updates can reduce overhead and improve read performance. | [optional] [readonly] 
**Client** | Pointer to **string** | Client specification (IP address or CIDR block) this rule applies to. | [optional] [readonly] 
**Fileid32bit** | Pointer to **bool** | Whether to use 32-bit file IDs for this rule. | [optional] [readonly] 
**Index** | Pointer to **int64** | Index of the rule determining evaluation order. | [optional] [readonly] 
**Permission** | Pointer to **string** | Permissions granted by this rule (r, w, x combinations). | [optional] [readonly] 
**Secure** | Pointer to **bool** | Whether this rule requires secure NFS (e.g., Kerberos). | [optional] [readonly] 
**Security** | Pointer to **[]string** |  | [optional] 

## Methods

### NewStoragePureNfsExportPolicyRule

`func NewStoragePureNfsExportPolicyRule(classId string, objectType string, ) *StoragePureNfsExportPolicyRule`

NewStoragePureNfsExportPolicyRule instantiates a new StoragePureNfsExportPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureNfsExportPolicyRuleWithDefaults

`func NewStoragePureNfsExportPolicyRuleWithDefaults() *StoragePureNfsExportPolicyRule`

NewStoragePureNfsExportPolicyRuleWithDefaults instantiates a new StoragePureNfsExportPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureNfsExportPolicyRule) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureNfsExportPolicyRule) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureNfsExportPolicyRule) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureNfsExportPolicyRule) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureNfsExportPolicyRule) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureNfsExportPolicyRule) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAccess

`func (o *StoragePureNfsExportPolicyRule) GetAccess() string`

GetAccess returns the Access field if non-nil, zero value otherwise.

### GetAccessOk

`func (o *StoragePureNfsExportPolicyRule) GetAccessOk() (*string, bool)`

GetAccessOk returns a tuple with the Access field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccess

`func (o *StoragePureNfsExportPolicyRule) SetAccess(v string)`

SetAccess sets Access field to given value.

### HasAccess

`func (o *StoragePureNfsExportPolicyRule) HasAccess() bool`

HasAccess returns a boolean if a field has been set.

### GetAnonymousGid

`func (o *StoragePureNfsExportPolicyRule) GetAnonymousGid() string`

GetAnonymousGid returns the AnonymousGid field if non-nil, zero value otherwise.

### GetAnonymousGidOk

`func (o *StoragePureNfsExportPolicyRule) GetAnonymousGidOk() (*string, bool)`

GetAnonymousGidOk returns a tuple with the AnonymousGid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnonymousGid

`func (o *StoragePureNfsExportPolicyRule) SetAnonymousGid(v string)`

SetAnonymousGid sets AnonymousGid field to given value.

### HasAnonymousGid

`func (o *StoragePureNfsExportPolicyRule) HasAnonymousGid() bool`

HasAnonymousGid returns a boolean if a field has been set.

### GetAnonymousUid

`func (o *StoragePureNfsExportPolicyRule) GetAnonymousUid() string`

GetAnonymousUid returns the AnonymousUid field if non-nil, zero value otherwise.

### GetAnonymousUidOk

`func (o *StoragePureNfsExportPolicyRule) GetAnonymousUidOk() (*string, bool)`

GetAnonymousUidOk returns a tuple with the AnonymousUid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnonymousUid

`func (o *StoragePureNfsExportPolicyRule) SetAnonymousUid(v string)`

SetAnonymousUid sets AnonymousUid field to given value.

### HasAnonymousUid

`func (o *StoragePureNfsExportPolicyRule) HasAnonymousUid() bool`

HasAnonymousUid returns a boolean if a field has been set.

### GetAtime

`func (o *StoragePureNfsExportPolicyRule) GetAtime() bool`

GetAtime returns the Atime field if non-nil, zero value otherwise.

### GetAtimeOk

`func (o *StoragePureNfsExportPolicyRule) GetAtimeOk() (*bool, bool)`

GetAtimeOk returns a tuple with the Atime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAtime

`func (o *StoragePureNfsExportPolicyRule) SetAtime(v bool)`

SetAtime sets Atime field to given value.

### HasAtime

`func (o *StoragePureNfsExportPolicyRule) HasAtime() bool`

HasAtime returns a boolean if a field has been set.

### GetClient

`func (o *StoragePureNfsExportPolicyRule) GetClient() string`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *StoragePureNfsExportPolicyRule) GetClientOk() (*string, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *StoragePureNfsExportPolicyRule) SetClient(v string)`

SetClient sets Client field to given value.

### HasClient

`func (o *StoragePureNfsExportPolicyRule) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetFileid32bit

`func (o *StoragePureNfsExportPolicyRule) GetFileid32bit() bool`

GetFileid32bit returns the Fileid32bit field if non-nil, zero value otherwise.

### GetFileid32bitOk

`func (o *StoragePureNfsExportPolicyRule) GetFileid32bitOk() (*bool, bool)`

GetFileid32bitOk returns a tuple with the Fileid32bit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileid32bit

`func (o *StoragePureNfsExportPolicyRule) SetFileid32bit(v bool)`

SetFileid32bit sets Fileid32bit field to given value.

### HasFileid32bit

`func (o *StoragePureNfsExportPolicyRule) HasFileid32bit() bool`

HasFileid32bit returns a boolean if a field has been set.

### GetIndex

`func (o *StoragePureNfsExportPolicyRule) GetIndex() int64`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *StoragePureNfsExportPolicyRule) GetIndexOk() (*int64, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *StoragePureNfsExportPolicyRule) SetIndex(v int64)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *StoragePureNfsExportPolicyRule) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetPermission

`func (o *StoragePureNfsExportPolicyRule) GetPermission() string`

GetPermission returns the Permission field if non-nil, zero value otherwise.

### GetPermissionOk

`func (o *StoragePureNfsExportPolicyRule) GetPermissionOk() (*string, bool)`

GetPermissionOk returns a tuple with the Permission field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermission

`func (o *StoragePureNfsExportPolicyRule) SetPermission(v string)`

SetPermission sets Permission field to given value.

### HasPermission

`func (o *StoragePureNfsExportPolicyRule) HasPermission() bool`

HasPermission returns a boolean if a field has been set.

### GetSecure

`func (o *StoragePureNfsExportPolicyRule) GetSecure() bool`

GetSecure returns the Secure field if non-nil, zero value otherwise.

### GetSecureOk

`func (o *StoragePureNfsExportPolicyRule) GetSecureOk() (*bool, bool)`

GetSecureOk returns a tuple with the Secure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecure

`func (o *StoragePureNfsExportPolicyRule) SetSecure(v bool)`

SetSecure sets Secure field to given value.

### HasSecure

`func (o *StoragePureNfsExportPolicyRule) HasSecure() bool`

HasSecure returns a boolean if a field has been set.

### GetSecurity

`func (o *StoragePureNfsExportPolicyRule) GetSecurity() []string`

GetSecurity returns the Security field if non-nil, zero value otherwise.

### GetSecurityOk

`func (o *StoragePureNfsExportPolicyRule) GetSecurityOk() (*[]string, bool)`

GetSecurityOk returns a tuple with the Security field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurity

`func (o *StoragePureNfsExportPolicyRule) SetSecurity(v []string)`

SetSecurity sets Security field to given value.

### HasSecurity

`func (o *StoragePureNfsExportPolicyRule) HasSecurity() bool`

HasSecurity returns a boolean if a field has been set.

### SetSecurityNil

`func (o *StoragePureNfsExportPolicyRule) SetSecurityNil(b bool)`

 SetSecurityNil sets the value for Security to be an explicit nil

### UnsetSecurity
`func (o *StoragePureNfsExportPolicyRule) UnsetSecurity()`

UnsetSecurity ensures that no value is present for Security, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


