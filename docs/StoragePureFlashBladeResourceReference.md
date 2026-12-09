# StoragePureFlashBladeResourceReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureFlashBladeResourceReference"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureFlashBladeResourceReference"]
**Id** | Pointer to **string** | Unique identifier of the referenced resource. | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the referenced resource. | [optional] [readonly] 
**ResourceType** | Pointer to **string** | Resource type (e.g., arrays, remote-arrays, object-store-accounts, realms). | [optional] [readonly] 

## Methods

### NewStoragePureFlashBladeResourceReference

`func NewStoragePureFlashBladeResourceReference(classId string, objectType string, ) *StoragePureFlashBladeResourceReference`

NewStoragePureFlashBladeResourceReference instantiates a new StoragePureFlashBladeResourceReference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureFlashBladeResourceReferenceWithDefaults

`func NewStoragePureFlashBladeResourceReferenceWithDefaults() *StoragePureFlashBladeResourceReference`

NewStoragePureFlashBladeResourceReferenceWithDefaults instantiates a new StoragePureFlashBladeResourceReference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureFlashBladeResourceReference) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureFlashBladeResourceReference) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureFlashBladeResourceReference) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureFlashBladeResourceReference) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureFlashBladeResourceReference) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureFlashBladeResourceReference) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetId

`func (o *StoragePureFlashBladeResourceReference) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StoragePureFlashBladeResourceReference) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StoragePureFlashBladeResourceReference) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *StoragePureFlashBladeResourceReference) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *StoragePureFlashBladeResourceReference) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureFlashBladeResourceReference) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureFlashBladeResourceReference) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureFlashBladeResourceReference) HasName() bool`

HasName returns a boolean if a field has been set.

### GetResourceType

`func (o *StoragePureFlashBladeResourceReference) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *StoragePureFlashBladeResourceReference) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *StoragePureFlashBladeResourceReference) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.

### HasResourceType

`func (o *StoragePureFlashBladeResourceReference) HasResourceType() bool`

HasResourceType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


