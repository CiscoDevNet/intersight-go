# EquipmentSlamLatchInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "equipment.SlamLatchInfo"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "equipment.SlamLatchInfo"]
**Nfc** | Pointer to [**NullableEquipmentNfcInfo**](EquipmentNfcInfo.md) |  | [optional] 
**Present** | Pointer to **bool** | Indicates whether a slam latch is present in the chassis. | [optional] [readonly] 
**Version** | Pointer to **string** | The version of the slam latch hardware (for example, V25). | [optional] [readonly] 

## Methods

### NewEquipmentSlamLatchInfo

`func NewEquipmentSlamLatchInfo(classId string, objectType string, ) *EquipmentSlamLatchInfo`

NewEquipmentSlamLatchInfo instantiates a new EquipmentSlamLatchInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEquipmentSlamLatchInfoWithDefaults

`func NewEquipmentSlamLatchInfoWithDefaults() *EquipmentSlamLatchInfo`

NewEquipmentSlamLatchInfoWithDefaults instantiates a new EquipmentSlamLatchInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *EquipmentSlamLatchInfo) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *EquipmentSlamLatchInfo) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *EquipmentSlamLatchInfo) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *EquipmentSlamLatchInfo) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *EquipmentSlamLatchInfo) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *EquipmentSlamLatchInfo) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetNfc

`func (o *EquipmentSlamLatchInfo) GetNfc() EquipmentNfcInfo`

GetNfc returns the Nfc field if non-nil, zero value otherwise.

### GetNfcOk

`func (o *EquipmentSlamLatchInfo) GetNfcOk() (*EquipmentNfcInfo, bool)`

GetNfcOk returns a tuple with the Nfc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNfc

`func (o *EquipmentSlamLatchInfo) SetNfc(v EquipmentNfcInfo)`

SetNfc sets Nfc field to given value.

### HasNfc

`func (o *EquipmentSlamLatchInfo) HasNfc() bool`

HasNfc returns a boolean if a field has been set.

### SetNfcNil

`func (o *EquipmentSlamLatchInfo) SetNfcNil(b bool)`

 SetNfcNil sets the value for Nfc to be an explicit nil

### UnsetNfc
`func (o *EquipmentSlamLatchInfo) UnsetNfc()`

UnsetNfc ensures that no value is present for Nfc, not even an explicit nil
### GetPresent

`func (o *EquipmentSlamLatchInfo) GetPresent() bool`

GetPresent returns the Present field if non-nil, zero value otherwise.

### GetPresentOk

`func (o *EquipmentSlamLatchInfo) GetPresentOk() (*bool, bool)`

GetPresentOk returns a tuple with the Present field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresent

`func (o *EquipmentSlamLatchInfo) SetPresent(v bool)`

SetPresent sets Present field to given value.

### HasPresent

`func (o *EquipmentSlamLatchInfo) HasPresent() bool`

HasPresent returns a boolean if a field has been set.

### GetVersion

`func (o *EquipmentSlamLatchInfo) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *EquipmentSlamLatchInfo) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *EquipmentSlamLatchInfo) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *EquipmentSlamLatchInfo) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


