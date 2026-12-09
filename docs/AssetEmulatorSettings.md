# AssetEmulatorSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "asset.EmulatorSettings"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "asset.EmulatorSettings"]
**EmulatorServerLimit** | Pointer to **int64** | The number of claimed emulated servers allowed to connect in the account, assigned in claim order. Disconnected claimed servers still consume an allowance position; unclaiming an earlier server frees a position for a later-ranked server. This field must be supplied when creating EmulatorSettings. A value of 0 disables the limit. When no EmulatorSettings object exists for the account, the service-wide default applies instead. | [optional] 
**Account** | Pointer to [**NullableIamAccountRelationship**](IamAccountRelationship.md) |  | [optional] 

## Methods

### NewAssetEmulatorSettings

`func NewAssetEmulatorSettings(classId string, objectType string, ) *AssetEmulatorSettings`

NewAssetEmulatorSettings instantiates a new AssetEmulatorSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssetEmulatorSettingsWithDefaults

`func NewAssetEmulatorSettingsWithDefaults() *AssetEmulatorSettings`

NewAssetEmulatorSettingsWithDefaults instantiates a new AssetEmulatorSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *AssetEmulatorSettings) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *AssetEmulatorSettings) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *AssetEmulatorSettings) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *AssetEmulatorSettings) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *AssetEmulatorSettings) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *AssetEmulatorSettings) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetEmulatorServerLimit

`func (o *AssetEmulatorSettings) GetEmulatorServerLimit() int64`

GetEmulatorServerLimit returns the EmulatorServerLimit field if non-nil, zero value otherwise.

### GetEmulatorServerLimitOk

`func (o *AssetEmulatorSettings) GetEmulatorServerLimitOk() (*int64, bool)`

GetEmulatorServerLimitOk returns a tuple with the EmulatorServerLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmulatorServerLimit

`func (o *AssetEmulatorSettings) SetEmulatorServerLimit(v int64)`

SetEmulatorServerLimit sets EmulatorServerLimit field to given value.

### HasEmulatorServerLimit

`func (o *AssetEmulatorSettings) HasEmulatorServerLimit() bool`

HasEmulatorServerLimit returns a boolean if a field has been set.

### GetAccount

`func (o *AssetEmulatorSettings) GetAccount() IamAccountRelationship`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *AssetEmulatorSettings) GetAccountOk() (*IamAccountRelationship, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *AssetEmulatorSettings) SetAccount(v IamAccountRelationship)`

SetAccount sets Account field to given value.

### HasAccount

`func (o *AssetEmulatorSettings) HasAccount() bool`

HasAccount returns a boolean if a field has been set.

### SetAccountNil

`func (o *AssetEmulatorSettings) SetAccountNil(b bool)`

 SetAccountNil sets the value for Account to be an explicit nil

### UnsetAccount
`func (o *AssetEmulatorSettings) UnsetAccount()`

UnsetAccount ensures that no value is present for Account, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


