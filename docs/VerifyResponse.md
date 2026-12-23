# VerifyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OtpId** | **string** |  | 
**Status** | [**Status**](Status.md) | An OTP that was not verified before expires_at reads expired. | 
**Matched** | **bool** | Whether the submitted code matched. | 
**AttemptsRemaining** | **NullableInt32** | Verify attempts left on this OTP, so you can warn before the last one. Null once the OTP is resolved. | 

## Methods

### NewVerifyResponse

`func NewVerifyResponse(otpId string, status Status, matched bool, attemptsRemaining NullableInt32, ) *VerifyResponse`

NewVerifyResponse instantiates a new VerifyResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVerifyResponseWithDefaults

`func NewVerifyResponseWithDefaults() *VerifyResponse`

NewVerifyResponseWithDefaults instantiates a new VerifyResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOtpId

`func (o *VerifyResponse) GetOtpId() string`

GetOtpId returns the OtpId field if non-nil, zero value otherwise.

### GetOtpIdOk

`func (o *VerifyResponse) GetOtpIdOk() (*string, bool)`

GetOtpIdOk returns a tuple with the OtpId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtpId

`func (o *VerifyResponse) SetOtpId(v string)`

SetOtpId sets OtpId field to given value.


### GetStatus

`func (o *VerifyResponse) GetStatus() Status`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *VerifyResponse) GetStatusOk() (*Status, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *VerifyResponse) SetStatus(v Status)`

SetStatus sets Status field to given value.


### GetMatched

`func (o *VerifyResponse) GetMatched() bool`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *VerifyResponse) GetMatchedOk() (*bool, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *VerifyResponse) SetMatched(v bool)`

SetMatched sets Matched field to given value.


### GetAttemptsRemaining

`func (o *VerifyResponse) GetAttemptsRemaining() int32`

GetAttemptsRemaining returns the AttemptsRemaining field if non-nil, zero value otherwise.

### GetAttemptsRemainingOk

`func (o *VerifyResponse) GetAttemptsRemainingOk() (*int32, bool)`

GetAttemptsRemainingOk returns a tuple with the AttemptsRemaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttemptsRemaining

`func (o *VerifyResponse) SetAttemptsRemaining(v int32)`

SetAttemptsRemaining sets AttemptsRemaining field to given value.


### SetAttemptsRemainingNil

`func (o *VerifyResponse) SetAttemptsRemainingNil(b bool)`

 SetAttemptsRemainingNil sets the value for AttemptsRemaining to be an explicit nil

### UnsetAttemptsRemaining
`func (o *VerifyResponse) UnsetAttemptsRemaining()`

UnsetAttemptsRemaining ensures that no value is present for AttemptsRemaining, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


