# NtpAuthNtpServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClassId** | **string** | The fully-qualified name of the instantiated, concrete type. This property is used as a discriminator to identify the type of the payload when marshaling and unmarshaling data. | [default to "ntp.AuthNtpServer"]
**ObjectType** | **string** | The fully-qualified name of the instantiated, concrete type. The value should be the same as the &#39;ClassId&#39; property. | [default to "ntp.AuthNtpServer"]
**AuthScheme** | Pointer to **string** | Authentication scheme for this server. Legacy authenticated entries without this property are interpreted as SymKey. * &#x60;SymKey&#x60; - Use the Symmetric Key Authentication Scheme. * &#x60;None&#x60; - Do not use NTP Authentication. * &#x60;NTS&#x60; - Use Network Time Security with TLS certificate validation. | [optional] [default to "SymKey"]
**CertificateType** | Pointer to **string** | Certificate source used to authenticate this server. This field is applicable only when the authentication scheme is NTS. * &#x60;TrustStore&#x60; - Use an explicitly selected CA certificate chain from the Intersight Trust Store to authenticate the Network Time Security server. | [optional] [default to "TrustStore"]
**IsSymKeyValueSet** | Pointer to **bool** | Indicates whether the value of the &#39;symKeyValue&#39; property has been set. | [optional] [readonly] [default to false]
**KeyType** | Pointer to **string** | Type of symmetric key to use for this server. This field is applicable only when the authentication scheme is SymKey. * &#x60;AES128&#x60; - AES-128-CMAC key type. Requires a 128-bit key represented by 32 hexadecimal characters. * &#x60;AES256&#x60; - AES-256-CMAC key type. Requires a 256-bit key represented by 64 hexadecimal characters. * &#x60;SHA1&#x60; - SHA1 key type. This option will be deprecated in a future release. Use AES-128-CMAC or AES-256-CMAC instead. | [optional] [default to "AES128"]
**ServerName** | Pointer to **string** | Server hostname or IP address. | [optional] 
**SymKeyId** | Pointer to **int64** | A positive integer that identifies the cryptographic key used to authenticate NTP messages. This field is applicable only when the authentication scheme is SymKey. | [optional] 
**SymKeyValue** | Pointer to **string** | The value of the symmetric key. This field is applicable only when the authentication scheme is SymKey. | [optional] 
**TrustPoint** | Pointer to [**MoMoRef**](MoMoRef.md) |  | [optional] 

## Methods

### NewNtpAuthNtpServer

`func NewNtpAuthNtpServer(classId string, objectType string, ) *NtpAuthNtpServer`

NewNtpAuthNtpServer instantiates a new NtpAuthNtpServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNtpAuthNtpServerWithDefaults

`func NewNtpAuthNtpServerWithDefaults() *NtpAuthNtpServer`

NewNtpAuthNtpServerWithDefaults instantiates a new NtpAuthNtpServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClassId

`func (o *NtpAuthNtpServer) GetClassId() string`

GetClassId returns the ClassId field if non-nil, zero value otherwise.

### GetClassIdOk

`func (o *NtpAuthNtpServer) GetClassIdOk() (*string, bool)`

GetClassIdOk returns a tuple with the ClassId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassId

`func (o *NtpAuthNtpServer) SetClassId(v string)`

SetClassId sets ClassId field to given value.


### GetObjectType

`func (o *NtpAuthNtpServer) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *NtpAuthNtpServer) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *NtpAuthNtpServer) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetAuthScheme

`func (o *NtpAuthNtpServer) GetAuthScheme() string`

GetAuthScheme returns the AuthScheme field if non-nil, zero value otherwise.

### GetAuthSchemeOk

`func (o *NtpAuthNtpServer) GetAuthSchemeOk() (*string, bool)`

GetAuthSchemeOk returns a tuple with the AuthScheme field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthScheme

`func (o *NtpAuthNtpServer) SetAuthScheme(v string)`

SetAuthScheme sets AuthScheme field to given value.

### HasAuthScheme

`func (o *NtpAuthNtpServer) HasAuthScheme() bool`

HasAuthScheme returns a boolean if a field has been set.

### GetCertificateType

`func (o *NtpAuthNtpServer) GetCertificateType() string`

GetCertificateType returns the CertificateType field if non-nil, zero value otherwise.

### GetCertificateTypeOk

`func (o *NtpAuthNtpServer) GetCertificateTypeOk() (*string, bool)`

GetCertificateTypeOk returns a tuple with the CertificateType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificateType

`func (o *NtpAuthNtpServer) SetCertificateType(v string)`

SetCertificateType sets CertificateType field to given value.

### HasCertificateType

`func (o *NtpAuthNtpServer) HasCertificateType() bool`

HasCertificateType returns a boolean if a field has been set.

### GetIsSymKeyValueSet

`func (o *NtpAuthNtpServer) GetIsSymKeyValueSet() bool`

GetIsSymKeyValueSet returns the IsSymKeyValueSet field if non-nil, zero value otherwise.

### GetIsSymKeyValueSetOk

`func (o *NtpAuthNtpServer) GetIsSymKeyValueSetOk() (*bool, bool)`

GetIsSymKeyValueSetOk returns a tuple with the IsSymKeyValueSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSymKeyValueSet

`func (o *NtpAuthNtpServer) SetIsSymKeyValueSet(v bool)`

SetIsSymKeyValueSet sets IsSymKeyValueSet field to given value.

### HasIsSymKeyValueSet

`func (o *NtpAuthNtpServer) HasIsSymKeyValueSet() bool`

HasIsSymKeyValueSet returns a boolean if a field has been set.

### GetKeyType

`func (o *NtpAuthNtpServer) GetKeyType() string`

GetKeyType returns the KeyType field if non-nil, zero value otherwise.

### GetKeyTypeOk

`func (o *NtpAuthNtpServer) GetKeyTypeOk() (*string, bool)`

GetKeyTypeOk returns a tuple with the KeyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyType

`func (o *NtpAuthNtpServer) SetKeyType(v string)`

SetKeyType sets KeyType field to given value.

### HasKeyType

`func (o *NtpAuthNtpServer) HasKeyType() bool`

HasKeyType returns a boolean if a field has been set.

### GetServerName

`func (o *NtpAuthNtpServer) GetServerName() string`

GetServerName returns the ServerName field if non-nil, zero value otherwise.

### GetServerNameOk

`func (o *NtpAuthNtpServer) GetServerNameOk() (*string, bool)`

GetServerNameOk returns a tuple with the ServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerName

`func (o *NtpAuthNtpServer) SetServerName(v string)`

SetServerName sets ServerName field to given value.

### HasServerName

`func (o *NtpAuthNtpServer) HasServerName() bool`

HasServerName returns a boolean if a field has been set.

### GetSymKeyId

`func (o *NtpAuthNtpServer) GetSymKeyId() int64`

GetSymKeyId returns the SymKeyId field if non-nil, zero value otherwise.

### GetSymKeyIdOk

`func (o *NtpAuthNtpServer) GetSymKeyIdOk() (*int64, bool)`

GetSymKeyIdOk returns a tuple with the SymKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSymKeyId

`func (o *NtpAuthNtpServer) SetSymKeyId(v int64)`

SetSymKeyId sets SymKeyId field to given value.

### HasSymKeyId

`func (o *NtpAuthNtpServer) HasSymKeyId() bool`

HasSymKeyId returns a boolean if a field has been set.

### GetSymKeyValue

`func (o *NtpAuthNtpServer) GetSymKeyValue() string`

GetSymKeyValue returns the SymKeyValue field if non-nil, zero value otherwise.

### GetSymKeyValueOk

`func (o *NtpAuthNtpServer) GetSymKeyValueOk() (*string, bool)`

GetSymKeyValueOk returns a tuple with the SymKeyValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSymKeyValue

`func (o *NtpAuthNtpServer) SetSymKeyValue(v string)`

SetSymKeyValue sets SymKeyValue field to given value.

### HasSymKeyValue

`func (o *NtpAuthNtpServer) HasSymKeyValue() bool`

HasSymKeyValue returns a boolean if a field has been set.

### GetTrustPoint

`func (o *NtpAuthNtpServer) GetTrustPoint() MoMoRef`

GetTrustPoint returns the TrustPoint field if non-nil, zero value otherwise.

### GetTrustPointOk

`func (o *NtpAuthNtpServer) GetTrustPointOk() (*MoMoRef, bool)`

GetTrustPointOk returns a tuple with the TrustPoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustPoint

`func (o *NtpAuthNtpServer) SetTrustPoint(v MoMoRef)`

SetTrustPoint sets TrustPoint field to given value.

### HasTrustPoint

`func (o *NtpAuthNtpServer) HasTrustPoint() bool`

HasTrustPoint returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


