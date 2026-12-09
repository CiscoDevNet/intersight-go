# StoragePureFlashBladeConnectorList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | Pointer to **int32** | The total number of &#39;storage.PureFlashBladeConnector&#39; resources matching the request, accross all pages. The &#39;Count&#39; attribute is included when the HTTP GET request includes the &#39;$inlinecount&#39; parameter. | [optional] 
**Results** | Pointer to [**[]StoragePureFlashBladeConnector**](StoragePureFlashBladeConnector.md) | The array of &#39;storage.PureFlashBladeConnector&#39; resources matching the request. | [optional] 

## Methods

### NewStoragePureFlashBladeConnectorList

`func NewStoragePureFlashBladeConnectorList() *StoragePureFlashBladeConnectorList`

NewStoragePureFlashBladeConnectorList instantiates a new StoragePureFlashBladeConnectorList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePureFlashBladeConnectorListWithDefaults

`func NewStoragePureFlashBladeConnectorListWithDefaults() *StoragePureFlashBladeConnectorList`

NewStoragePureFlashBladeConnectorListWithDefaults instantiates a new StoragePureFlashBladeConnectorList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *StoragePureFlashBladeConnectorList) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *StoragePureFlashBladeConnectorList) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *StoragePureFlashBladeConnectorList) SetCount(v int32)`

SetCount sets Count field to given value.

### HasCount

`func (o *StoragePureFlashBladeConnectorList) HasCount() bool`

HasCount returns a boolean if a field has been set.

### GetResults

`func (o *StoragePureFlashBladeConnectorList) GetResults() []StoragePureFlashBladeConnector`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *StoragePureFlashBladeConnectorList) GetResultsOk() (*[]StoragePureFlashBladeConnector, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *StoragePureFlashBladeConnectorList) SetResults(v []StoragePureFlashBladeConnector)`

SetResults sets Results field to given value.

### HasResults

`func (o *StoragePureFlashBladeConnectorList) HasResults() bool`

HasResults returns a boolean if a field has been set.

### SetResultsNil

`func (o *StoragePureFlashBladeConnectorList) SetResultsNil(b bool)`

 SetResultsNil sets the value for Results to be an explicit nil

### UnsetResults
`func (o *StoragePureFlashBladeConnectorList) UnsetResults()`

UnsetResults ensures that no value is present for Results, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


