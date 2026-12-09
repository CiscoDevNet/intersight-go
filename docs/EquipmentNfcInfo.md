# EquipmentNfcInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "equipment.NfcInfo"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "equipment.NfcInfo"]
**PartNumber** | Pointer to **string** | The part number of the NFC chip. | [optional] [readonly] 
**SerialNumber** | Pointer to **string** | The serial number of the NFC chip. | [optional] [readonly] 
**State** | Pointer to **string** | The operational state of the NFC chip (for example, Enabled). Maps to the Redfish assembly Status.State. | [optional] [readonly] 

## Methods

### NewEquipmentNfcInfo

`func NewEquipmentNfcInfo(classId string, objectType string, ) *EquipmentNfcInfo`

NewEquipmentNfcInfo instantiates a new EquipmentNfcInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEquipmentNfcInfoWithDefaults

`func NewEquipmentNfcInfoWithDefaults() *EquipmentNfcInfo`

NewEquipmentNfcInfoWithDefaults instantiates a new EquipmentNfcInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *EquipmentNfcInfo) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *EquipmentNfcInfo) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *EquipmentNfcInfo) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *EquipmentNfcInfo) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *EquipmentNfcInfo) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *EquipmentNfcInfo) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetPartNumber

`func (o *EquipmentNfcInfo) GetPartNumber() string`

GetPartNumber returns the PartNumber field if non-nil, zero value otherwise.

### GetPartNumberOk

`func (o *EquipmentNfcInfo) GetPartNumberOk() (*string, bool)`

GetPartNumberOk returns a tuple with the PartNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartNumber

`func (o *EquipmentNfcInfo) SetPartNumber(v string)`

SetPartNumber sets PartNumber field to given value.

### HasPartNumber

`func (o *EquipmentNfcInfo) HasPartNumber() bool`

HasPartNumber returns a boolean if a field has been set.

### GetSerialNumber

`func (o *EquipmentNfcInfo) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *EquipmentNfcInfo) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *EquipmentNfcInfo) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.

### HasSerialNumber

`func (o *EquipmentNfcInfo) HasSerialNumber() bool`

HasSerialNumber returns a boolean if a field has been set.

### GetState

`func (o *EquipmentNfcInfo) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *EquipmentNfcInfo) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *EquipmentNfcInfo) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *EquipmentNfcInfo) HasState() bool`

HasState returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


