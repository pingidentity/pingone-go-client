# DaVinciApplicationResponseApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** |  | [default to true]
**Value** | Pointer to **string** |  | [optional] 
**ValueHash** | Pointer to **string** | A SHA-256 hash of the API key value in &#x60;sha256:&lt;hash&gt;&#x60; format. This can be used to determine whether the API key value has changed. | [optional] [readonly] 

## Methods

### NewDaVinciApplicationResponseApiKey

`func NewDaVinciApplicationResponseApiKey(enabled bool, ) *DaVinciApplicationResponseApiKey`

NewDaVinciApplicationResponseApiKey instantiates a new DaVinciApplicationResponseApiKey object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDaVinciApplicationResponseApiKeyWithDefaults

`func NewDaVinciApplicationResponseApiKeyWithDefaults() *DaVinciApplicationResponseApiKey`

NewDaVinciApplicationResponseApiKeyWithDefaults instantiates a new DaVinciApplicationResponseApiKey object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *DaVinciApplicationResponseApiKey) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *DaVinciApplicationResponseApiKey) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *DaVinciApplicationResponseApiKey) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetValue

`func (o *DaVinciApplicationResponseApiKey) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *DaVinciApplicationResponseApiKey) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *DaVinciApplicationResponseApiKey) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *DaVinciApplicationResponseApiKey) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetValueHash

`func (o *DaVinciApplicationResponseApiKey) GetValueHash() string`

GetValueHash returns the ValueHash field if non-nil, zero value otherwise.

### GetValueHashOk

`func (o *DaVinciApplicationResponseApiKey) GetValueHashOk() (*string, bool)`

GetValueHashOk returns a tuple with the ValueHash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueHash

`func (o *DaVinciApplicationResponseApiKey) SetValueHash(v string)`

SetValueHash sets ValueHash field to given value.

### HasValueHash

`func (o *DaVinciApplicationResponseApiKey) HasValueHash() bool`

HasValueHash returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


