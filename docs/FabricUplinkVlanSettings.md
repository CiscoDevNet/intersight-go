# FabricUplinkVlanSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "fabric.UplinkVlanSettings"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "fabric.UplinkVlanSettings"]
**AllowedUvfTags** | Pointer to **string** | Allowed UVF tags on the uplink.The outer tag that identifies the service provider&#39;s VLAN. Valid values range from 2 to 4093. If this field is not configured, all UVF tags are allowed on the uplink by default.Applicable only when UVF tagging is configured on the switch. | [optional] 

## Methods

### NewFabricUplinkVlanSettings

`func NewFabricUplinkVlanSettings(classId string, objectType string, ) *FabricUplinkVlanSettings`

NewFabricUplinkVlanSettings instantiates a new FabricUplinkVlanSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFabricUplinkVlanSettingsWithDefaults

`func NewFabricUplinkVlanSettingsWithDefaults() *FabricUplinkVlanSettings`

NewFabricUplinkVlanSettingsWithDefaults instantiates a new FabricUplinkVlanSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *FabricUplinkVlanSettings) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *FabricUplinkVlanSettings) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *FabricUplinkVlanSettings) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *FabricUplinkVlanSettings) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *FabricUplinkVlanSettings) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *FabricUplinkVlanSettings) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAllowedUvfTags

`func (o *FabricUplinkVlanSettings) GetAllowedUvfTags() string`

GetAllowedUvfTags returns the AllowedUvfTags field if non-nil, zero value otherwise.

### GetAllowedUvfTagsOk

`func (o *FabricUplinkVlanSettings) GetAllowedUvfTagsOk() (*string, bool)`

GetAllowedUvfTagsOk returns a tuple with the AllowedUvfTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedUvfTags

`func (o *FabricUplinkVlanSettings) SetAllowedUvfTags(v string)`

SetAllowedUvfTags sets AllowedUvfTags field to given value.

### HasAllowedUvfTags

`func (o *FabricUplinkVlanSettings) HasAllowedUvfTags() bool`

HasAllowedUvfTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


