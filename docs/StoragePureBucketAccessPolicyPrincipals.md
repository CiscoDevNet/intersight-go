# StoragePureBucketAccessPolicyPrincipals

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureBucketAccessPolicyPrincipals"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureBucketAccessPolicyPrincipals"]
**All** | Pointer to **bool** | Whether this rule applies to all principals. | [optional] [readonly] 

## Methods

### NewStoragePureBucketAccessPolicyPrincipals

`func NewStoragePureBucketAccessPolicyPrincipals(classId string, objectType string, ) *StoragePureBucketAccessPolicyPrincipals`

NewStoragePureBucketAccessPolicyPrincipals instantiates a new StoragePureBucketAccessPolicyPrincipals object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureBucketAccessPolicyPrincipalsWithDefaults

`func NewStoragePureBucketAccessPolicyPrincipalsWithDefaults() *StoragePureBucketAccessPolicyPrincipals`

NewStoragePureBucketAccessPolicyPrincipalsWithDefaults instantiates a new StoragePureBucketAccessPolicyPrincipals object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureBucketAccessPolicyPrincipals) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureBucketAccessPolicyPrincipals) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureBucketAccessPolicyPrincipals) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureBucketAccessPolicyPrincipals) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureBucketAccessPolicyPrincipals) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureBucketAccessPolicyPrincipals) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAll

`func (o *StoragePureBucketAccessPolicyPrincipals) GetAll() bool`

GetAll returns the All field if non-nil, zero value otherwise.

### GetAllOk

`func (o *StoragePureBucketAccessPolicyPrincipals) GetAllOk() (*bool, bool)`

GetAllOk returns a tuple with the All field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAll

`func (o *StoragePureBucketAccessPolicyPrincipals) SetAll(v bool)`

SetAll sets All field to given value.

### HasAll

`func (o *StoragePureBucketAccessPolicyPrincipals) HasAll() bool`

HasAll returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


