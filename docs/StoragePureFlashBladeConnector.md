# StoragePureFlashBladeConnector

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.PureFlashBladeConnector"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.PureFlashBladeConnector"]
**ConnectorType** | Pointer to **string** | Type of the hardware connector. | [optional] [readonly] 
**LaneSpeed** | Pointer to **int64** | Speed of the connector lane in bits per second. | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the hardware connector (for example, CH1.FM1.ETH1). | [optional] [readonly] 
**PortCount** | Pointer to **int64** | Number of ports on the connector. | [optional] [readonly] 
**TransceiverType** | Pointer to **string** | Type of transceiver used by the connector. | [optional] [readonly] 
**Array** | Pointer to [**NullableStoragePureFlashBladeSystemRelationship**](StoragePureFlashBladeSystemRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStoragePureFlashBladeConnector

`func NewStoragePureFlashBladeConnector(classId string, objectType string, ) *StoragePureFlashBladeConnector`

NewStoragePureFlashBladeConnector instantiates a new StoragePureFlashBladeConnector object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureFlashBladeConnectorWithDefaults

`func NewStoragePureFlashBladeConnectorWithDefaults() *StoragePureFlashBladeConnector`

NewStoragePureFlashBladeConnectorWithDefaults instantiates a new StoragePureFlashBladeConnector object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StoragePureFlashBladeConnector) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StoragePureFlashBladeConnector) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StoragePureFlashBladeConnector) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StoragePureFlashBladeConnector) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StoragePureFlashBladeConnector) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StoragePureFlashBladeConnector) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetConnectorType

`func (o *StoragePureFlashBladeConnector) GetConnectorType() string`

GetConnectorType returns the ConnectorType field if non-nil, zero value otherwise.

### GetConnectorTypeOk

`func (o *StoragePureFlashBladeConnector) GetConnectorTypeOk() (*string, bool)`

GetConnectorTypeOk returns a tuple with the ConnectorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectorType

`func (o *StoragePureFlashBladeConnector) SetConnectorType(v string)`

SetConnectorType sets ConnectorType field to given value.

### HasConnectorType

`func (o *StoragePureFlashBladeConnector) HasConnectorType() bool`

HasConnectorType returns a boolean if a field has been set.

### GetLaneSpeed

`func (o *StoragePureFlashBladeConnector) GetLaneSpeed() int64`

GetLaneSpeed returns the LaneSpeed field if non-nil, zero value otherwise.

### GetLaneSpeedOk

`func (o *StoragePureFlashBladeConnector) GetLaneSpeedOk() (*int64, bool)`

GetLaneSpeedOk returns a tuple with the LaneSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLaneSpeed

`func (o *StoragePureFlashBladeConnector) SetLaneSpeed(v int64)`

SetLaneSpeed sets LaneSpeed field to given value.

### HasLaneSpeed

`func (o *StoragePureFlashBladeConnector) HasLaneSpeed() bool`

HasLaneSpeed returns a boolean if a field has been set.

### GetName

`func (o *StoragePureFlashBladeConnector) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StoragePureFlashBladeConnector) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StoragePureFlashBladeConnector) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StoragePureFlashBladeConnector) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPortCount

`func (o *StoragePureFlashBladeConnector) GetPortCount() int64`

GetPortCount returns the PortCount field if non-nil, zero value otherwise.

### GetPortCountOk

`func (o *StoragePureFlashBladeConnector) GetPortCountOk() (*int64, bool)`

GetPortCountOk returns a tuple with the PortCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPortCount

`func (o *StoragePureFlashBladeConnector) SetPortCount(v int64)`

SetPortCount sets PortCount field to given value.

### HasPortCount

`func (o *StoragePureFlashBladeConnector) HasPortCount() bool`

HasPortCount returns a boolean if a field has been set.

### GetTransceiverType

`func (o *StoragePureFlashBladeConnector) GetTransceiverType() string`

GetTransceiverType returns the TransceiverType field if non-nil, zero value otherwise.

### GetTransceiverTypeOk

`func (o *StoragePureFlashBladeConnector) GetTransceiverTypeOk() (*string, bool)`

GetTransceiverTypeOk returns a tuple with the TransceiverType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransceiverType

`func (o *StoragePureFlashBladeConnector) SetTransceiverType(v string)`

SetTransceiverType sets TransceiverType field to given value.

### HasTransceiverType

`func (o *StoragePureFlashBladeConnector) HasTransceiverType() bool`

HasTransceiverType returns a boolean if a field has been set.

### GetArray

`func (o *StoragePureFlashBladeConnector) GetArray() StoragePureFlashBladeSystemRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StoragePureFlashBladeConnector) GetArrayOk() (*StoragePureFlashBladeSystemRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StoragePureFlashBladeConnector) SetArray(v StoragePureFlashBladeSystemRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StoragePureFlashBladeConnector) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StoragePureFlashBladeConnector) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StoragePureFlashBladeConnector) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetRegisteredDevice

`func (o *StoragePureFlashBladeConnector) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StoragePureFlashBladeConnector) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StoragePureFlashBladeConnector) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StoragePureFlashBladeConnector) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StoragePureFlashBladeConnector) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StoragePureFlashBladeConnector) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


