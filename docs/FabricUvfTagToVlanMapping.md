# FabricUvfTagToVlanMapping

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "fabric.UvfTagToVlanMapping"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "fabric.UvfTagToVlanMapping"]
**VlanRange** | Pointer to **string** | The inner VLAN tag that identifies the customer&#39;s VLAN. Valid values range from 1 to 4093. If \&quot;All\&quot; is specified, all VLANs in the valid range are included in the mapping. | [optional] 

## Methods

### NewFabricUvfTagToVlanMapping

`func NewFabricUvfTagToVlanMapping(classId string, objectType string, ) *FabricUvfTagToVlanMapping`

NewFabricUvfTagToVlanMapping instantiates a new FabricUvfTagToVlanMapping object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFabricUvfTagToVlanMappingWithDefaults

`func NewFabricUvfTagToVlanMappingWithDefaults() *FabricUvfTagToVlanMapping`

NewFabricUvfTagToVlanMappingWithDefaults instantiates a new FabricUvfTagToVlanMapping object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *FabricUvfTagToVlanMapping) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *FabricUvfTagToVlanMapping) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *FabricUvfTagToVlanMapping) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *FabricUvfTagToVlanMapping) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *FabricUvfTagToVlanMapping) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *FabricUvfTagToVlanMapping) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetVlanRange

`func (o *FabricUvfTagToVlanMapping) GetVlanRange() string`

GetVlanRange returns the VlanRange field if non-nil, zero value otherwise.

### GetVlanRangeOk

`func (o *FabricUvfTagToVlanMapping) GetVlanRangeOk() (*string, bool)`

GetVlanRangeOk returns a tuple with the VlanRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVlanRange

`func (o *FabricUvfTagToVlanMapping) SetVlanRange(v string)`

SetVlanRange sets VlanRange field to given value.

### HasVlanRange

`func (o *FabricUvfTagToVlanMapping) HasVlanRange() bool`

HasVlanRange returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


