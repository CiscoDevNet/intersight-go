# StoragePureObjectStoreAccessPolicyRuleConditions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureObjectStoreAccessPolicyRuleConditions"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureObjectStoreAccessPolicyRuleConditions"]
**S3Delimiters** | Pointer to **[]string** |  | [optional] 
**S3Prefixes** | Pointer to **[]string** |  | [optional] 
**SourceIps** | Pointer to **[]string** |  | [optional] 

## Methods

### NewStoragePureObjectStoreAccessPolicyRuleConditions

`func NewStoragePureObjectStoreAccessPolicyRuleConditions(classId string, objectType string, ) *StoragePureObjectStoreAccessPolicyRuleConditions`

NewStoragePureObjectStoreAccessPolicyRuleConditions instantiates a new StoragePureObjectStoreAccessPolicyRuleConditions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureObjectStoreAccessPolicyRuleConditionsWithDefaults

`func NewStoragePureObjectStoreAccessPolicyRuleConditionsWithDefaults() *StoragePureObjectStoreAccessPolicyRuleConditions`

NewStoragePureObjectStoreAccessPolicyRuleConditionsWithDefaults instantiates a new StoragePureObjectStoreAccessPolicyRuleConditions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetS3Delimiters

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetS3Delimiters() []string`

GetS3Delimiters returns the S3Delimiters field if non-nil, zero value otherwise.

### GetS3DelimitersOk

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetS3DelimitersOk() (*[]string, bool)`

GetS3DelimitersOk returns a tuple with the S3Delimiters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetS3Delimiters

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetS3Delimiters(v []string)`

SetS3Delimiters sets S3Delimiters field to given value.

### HasS3Delimiters

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) HasS3Delimiters() bool`

HasS3Delimiters returns a boolean if a field has been set.

### SetS3DelimitersNil

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetS3DelimitersNil(b bool)`

 SetS3DelimitersNil sets the value for S3Delimiters to be an explicit nil

### UnsetS3Delimiters
`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) UnsetS3Delimiters()`

UnsetS3Delimiters ensures that no value is present for S3Delimiters, not even an explicit nil
### GetS3Prefixes

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetS3Prefixes() []string`

GetS3Prefixes returns the S3Prefixes field if non-nil, zero value otherwise.

### GetS3PrefixesOk

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetS3PrefixesOk() (*[]string, bool)`

GetS3PrefixesOk returns a tuple with the S3Prefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetS3Prefixes

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetS3Prefixes(v []string)`

SetS3Prefixes sets S3Prefixes field to given value.

### HasS3Prefixes

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) HasS3Prefixes() bool`

HasS3Prefixes returns a boolean if a field has been set.

### SetS3PrefixesNil

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetS3PrefixesNil(b bool)`

 SetS3PrefixesNil sets the value for S3Prefixes to be an explicit nil

### UnsetS3Prefixes
`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) UnsetS3Prefixes()`

UnsetS3Prefixes ensures that no value is present for S3Prefixes, not even an explicit nil
### GetSourceIps

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetSourceIps() []string`

GetSourceIps returns the SourceIps field if non-nil, zero value otherwise.

### GetSourceIpsOk

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) GetSourceIpsOk() (*[]string, bool)`

GetSourceIpsOk returns a tuple with the SourceIps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceIps

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetSourceIps(v []string)`

SetSourceIps sets SourceIps field to given value.

### HasSourceIps

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) HasSourceIps() bool`

HasSourceIps returns a boolean if a field has been set.

### SetSourceIpsNil

`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) SetSourceIpsNil(b bool)`

 SetSourceIpsNil sets the value for SourceIps to be an explicit nil

### UnsetSourceIps
`func (o *StoragePureObjectStoreAccessPolicyRuleConditions) UnsetSourceIps()`

UnsetSourceIps ensures that no value is present for SourceIps, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


