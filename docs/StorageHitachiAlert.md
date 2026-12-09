# StorageHitachiAlert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "storage.HitachiAlert"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "storage.HitachiAlert"]
**ActionCodes** | Pointer to [**[]StorageActionCode**](StorageActionCode.md) |  | [optional] 
**AlertId** | Pointer to **int64** | Alert identifier reported by the storage system. | [optional] [readonly] 
**AlertIndex** | Pointer to **string** | A unique character string identifier used to distinctively track, reference, and query specific storage system alerts. | [optional] [readonly] 
**ErrorDetail** | Pointer to **string** | Detailed error information for the alert. | [optional] [readonly] 
**ErrorLevel** | Pointer to **string** | Error level defines the serverity and urgency of an alert. | [optional] [readonly] 
**ErrorSection** | Pointer to **string** | Error Section identifies the specific subsystem or component where the issue occurred. | [optional] [readonly] 
**Location** | Pointer to **string** | Location associated with the alert. | [optional] [readonly] 
**Model** | Pointer to **string** | Storage model information for the alert. | [optional] [readonly] 
**OccurenceTime** | Pointer to **string** | Time when the alert occurred. | [optional] [readonly] 
**ReferenceCode** | Pointer to **string** | Reference code associated with the alert. | [optional] [readonly] 
**SerialNumber** | Pointer to **string** | Storage serial number information for the alert. | [optional] [readonly] 
**Array** | Pointer to [**NullableStorageHitachiArrayRelationship**](StorageHitachiArrayRelationship.md) |  | [optional] 
**RegisteredDevice** | Pointer to [**NullableAssetDeviceRegistrationRelationship**](AssetDeviceRegistrationRelationship.md) |  | [optional] 

## Methods

### NewStorageHitachiAlert

`func NewStorageHitachiAlert(classId string, objectType string, ) *StorageHitachiAlert`

NewStorageHitachiAlert instantiates a new StorageHitachiAlert object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStorageHitachiAlertWithDefaults

`func NewStorageHitachiAlertWithDefaults() *StorageHitachiAlert`

NewStorageHitachiAlertWithDefaults instantiates a new StorageHitachiAlert object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *StorageHitachiAlert) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *StorageHitachiAlert) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *StorageHitachiAlert) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *StorageHitachiAlert) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *StorageHitachiAlert) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *StorageHitachiAlert) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetActionCodes

`func (o *StorageHitachiAlert) GetActionCodes() []StorageActionCode`

GetActionCodes returns the ActionCodes field if non-nil, zero value otherwise.

### GetActionCodesOk

`func (o *StorageHitachiAlert) GetActionCodesOk() (*[]StorageActionCode, bool)`

GetActionCodesOk returns a tuple with the ActionCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionCodes

`func (o *StorageHitachiAlert) SetActionCodes(v []StorageActionCode)`

SetActionCodes sets ActionCodes field to given value.

### HasActionCodes

`func (o *StorageHitachiAlert) HasActionCodes() bool`

HasActionCodes returns a boolean if a field has been set.

### SetActionCodesNil

`func (o *StorageHitachiAlert) SetActionCodesNil(b bool)`

 SetActionCodesNil sets the value for ActionCodes to be an explicit nil

### UnsetActionCodes
`func (o *StorageHitachiAlert) UnsetActionCodes()`

UnsetActionCodes ensures that no value is present for ActionCodes, not even an explicit nil
### GetAlertId

`func (o *StorageHitachiAlert) GetAlertId() int64`

GetAlertId returns the AlertId field if non-nil, zero value otherwise.

### GetAlertIdOk

`func (o *StorageHitachiAlert) GetAlertIdOk() (*int64, bool)`

GetAlertIdOk returns a tuple with the AlertId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertId

`func (o *StorageHitachiAlert) SetAlertId(v int64)`

SetAlertId sets AlertId field to given value.

### HasAlertId

`func (o *StorageHitachiAlert) HasAlertId() bool`

HasAlertId returns a boolean if a field has been set.

### GetAlertIndex

`func (o *StorageHitachiAlert) GetAlertIndex() string`

GetAlertIndex returns the AlertIndex field if non-nil, zero value otherwise.

### GetAlertIndexOk

`func (o *StorageHitachiAlert) GetAlertIndexOk() (*string, bool)`

GetAlertIndexOk returns a tuple with the AlertIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertIndex

`func (o *StorageHitachiAlert) SetAlertIndex(v string)`

SetAlertIndex sets AlertIndex field to given value.

### HasAlertIndex

`func (o *StorageHitachiAlert) HasAlertIndex() bool`

HasAlertIndex returns a boolean if a field has been set.

### GetErrorDetail

`func (o *StorageHitachiAlert) GetErrorDetail() string`

GetErrorDetail returns the ErrorDetail field if non-nil, zero value otherwise.

### GetErrorDetailOk

`func (o *StorageHitachiAlert) GetErrorDetailOk() (*string, bool)`

GetErrorDetailOk returns a tuple with the ErrorDetail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorDetail

`func (o *StorageHitachiAlert) SetErrorDetail(v string)`

SetErrorDetail sets ErrorDetail field to given value.

### HasErrorDetail

`func (o *StorageHitachiAlert) HasErrorDetail() bool`

HasErrorDetail returns a boolean if a field has been set.

### GetErrorLevel

`func (o *StorageHitachiAlert) GetErrorLevel() string`

GetErrorLevel returns the ErrorLevel field if non-nil, zero value otherwise.

### GetErrorLevelOk

`func (o *StorageHitachiAlert) GetErrorLevelOk() (*string, bool)`

GetErrorLevelOk returns a tuple with the ErrorLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorLevel

`func (o *StorageHitachiAlert) SetErrorLevel(v string)`

SetErrorLevel sets ErrorLevel field to given value.

### HasErrorLevel

`func (o *StorageHitachiAlert) HasErrorLevel() bool`

HasErrorLevel returns a boolean if a field has been set.

### GetErrorSection

`func (o *StorageHitachiAlert) GetErrorSection() string`

GetErrorSection returns the ErrorSection field if non-nil, zero value otherwise.

### GetErrorSectionOk

`func (o *StorageHitachiAlert) GetErrorSectionOk() (*string, bool)`

GetErrorSectionOk returns a tuple with the ErrorSection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorSection

`func (o *StorageHitachiAlert) SetErrorSection(v string)`

SetErrorSection sets ErrorSection field to given value.

### HasErrorSection

`func (o *StorageHitachiAlert) HasErrorSection() bool`

HasErrorSection returns a boolean if a field has been set.

### GetLocation

`func (o *StorageHitachiAlert) GetLocation() string`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *StorageHitachiAlert) GetLocationOk() (*string, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *StorageHitachiAlert) SetLocation(v string)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *StorageHitachiAlert) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetModel

`func (o *StorageHitachiAlert) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *StorageHitachiAlert) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *StorageHitachiAlert) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *StorageHitachiAlert) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetOccurenceTime

`func (o *StorageHitachiAlert) GetOccurenceTime() string`

GetOccurenceTime returns the OccurenceTime field if non-nil, zero value otherwise.

### GetOccurenceTimeOk

`func (o *StorageHitachiAlert) GetOccurenceTimeOk() (*string, bool)`

GetOccurenceTimeOk returns a tuple with the OccurenceTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurenceTime

`func (o *StorageHitachiAlert) SetOccurenceTime(v string)`

SetOccurenceTime sets OccurenceTime field to given value.

### HasOccurenceTime

`func (o *StorageHitachiAlert) HasOccurenceTime() bool`

HasOccurenceTime returns a boolean if a field has been set.

### GetReferenceCode

`func (o *StorageHitachiAlert) GetReferenceCode() string`

GetReferenceCode returns the ReferenceCode field if non-nil, zero value otherwise.

### GetReferenceCodeOk

`func (o *StorageHitachiAlert) GetReferenceCodeOk() (*string, bool)`

GetReferenceCodeOk returns a tuple with the ReferenceCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReferenceCode

`func (o *StorageHitachiAlert) SetReferenceCode(v string)`

SetReferenceCode sets ReferenceCode field to given value.

### HasReferenceCode

`func (o *StorageHitachiAlert) HasReferenceCode() bool`

HasReferenceCode returns a boolean if a field has been set.

### GetSerialNumber

`func (o *StorageHitachiAlert) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *StorageHitachiAlert) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *StorageHitachiAlert) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.

### HasSerialNumber

`func (o *StorageHitachiAlert) HasSerialNumber() bool`

HasSerialNumber returns a boolean if a field has been set.

### GetArray

`func (o *StorageHitachiAlert) GetArray() StorageHitachiArrayRelationship`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *StorageHitachiAlert) GetArrayOk() (*StorageHitachiArrayRelationship, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *StorageHitachiAlert) SetArray(v StorageHitachiArrayRelationship)`

SetArray sets Array field to given value.

### HasArray

`func (o *StorageHitachiAlert) HasArray() bool`

HasArray returns a boolean if a field has been set.

### SetArrayNil

`func (o *StorageHitachiAlert) SetArrayNil(b bool)`

 SetArrayNil sets the value for Array to be an explicit nil

### UnsetArray
`func (o *StorageHitachiAlert) UnsetArray()`

UnsetArray ensures that no value is present for Array, not even an explicit nil
### GetRegisteredDevice

`func (o *StorageHitachiAlert) GetRegisteredDevice() AssetDeviceRegistrationRelationship`

GetRegisteredDevice returns the RegisteredDevice field if non-nil, zero value otherwise.

### GetRegisteredDeviceOk

`func (o *StorageHitachiAlert) GetRegisteredDeviceOk() (*AssetDeviceRegistrationRelationship, bool)`

GetRegisteredDeviceOk returns a tuple with the RegisteredDevice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredDevice

`func (o *StorageHitachiAlert) SetRegisteredDevice(v AssetDeviceRegistrationRelationship)`

SetRegisteredDevice sets RegisteredDevice field to given value.

### HasRegisteredDevice

`func (o *StorageHitachiAlert) HasRegisteredDevice() bool`

HasRegisteredDevice returns a boolean if a field has been set.

### SetRegisteredDeviceNil

`func (o *StorageHitachiAlert) SetRegisteredDeviceNil(b bool)`

 SetRegisteredDeviceNil sets the value for RegisteredDevice to be an explicit nil

### UnsetRegisteredDevice
`func (o *StorageHitachiAlert) UnsetRegisteredDevice()`

UnsetRegisteredDevice ensures that no value is present for RegisteredDevice, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


