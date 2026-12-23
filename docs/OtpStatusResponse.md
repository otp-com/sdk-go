# OtpStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OtpId** | **string** |  | 
**Status** | [**Status**](Status.md) | An OTP that was not verified before expires_at reads expired. | 
**MaskedRecipient** | **string** | Recipient with the middle digits masked. | 
**ExpiresAt** | **time.Time** | When this OTP expires, so a resume can rebuild its countdown. | 
**Completion** | [**Completion**](Completion.md) | How this OTP completes. \&quot;code\&quot;: the user enters the code and you call POST /otp/verify. \&quot;inbound\&quot;: the user opens action_url and sends the prefilled WhatsApp message; that message approves the OTP, no code is sent. Poll GET /otp/:id or take the otp.approved webhook. | 

## Methods

### NewOtpStatusResponse

`func NewOtpStatusResponse(otpId string, status Status, maskedRecipient string, expiresAt time.Time, completion Completion, ) *OtpStatusResponse`

NewOtpStatusResponse instantiates a new OtpStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOtpStatusResponseWithDefaults

`func NewOtpStatusResponseWithDefaults() *OtpStatusResponse`

NewOtpStatusResponseWithDefaults instantiates a new OtpStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOtpId

`func (o *OtpStatusResponse) GetOtpId() string`

GetOtpId returns the OtpId field if non-nil, zero value otherwise.

### GetOtpIdOk

`func (o *OtpStatusResponse) GetOtpIdOk() (*string, bool)`

GetOtpIdOk returns a tuple with the OtpId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtpId

`func (o *OtpStatusResponse) SetOtpId(v string)`

SetOtpId sets OtpId field to given value.


### GetStatus

`func (o *OtpStatusResponse) GetStatus() Status`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *OtpStatusResponse) GetStatusOk() (*Status, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *OtpStatusResponse) SetStatus(v Status)`

SetStatus sets Status field to given value.


### GetMaskedRecipient

`func (o *OtpStatusResponse) GetMaskedRecipient() string`

GetMaskedRecipient returns the MaskedRecipient field if non-nil, zero value otherwise.

### GetMaskedRecipientOk

`func (o *OtpStatusResponse) GetMaskedRecipientOk() (*string, bool)`

GetMaskedRecipientOk returns a tuple with the MaskedRecipient field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskedRecipient

`func (o *OtpStatusResponse) SetMaskedRecipient(v string)`

SetMaskedRecipient sets MaskedRecipient field to given value.


### GetExpiresAt

`func (o *OtpStatusResponse) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *OtpStatusResponse) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *OtpStatusResponse) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.


### GetCompletion

`func (o *OtpStatusResponse) GetCompletion() Completion`

GetCompletion returns the Completion field if non-nil, zero value otherwise.

### GetCompletionOk

`func (o *OtpStatusResponse) GetCompletionOk() (*Completion, bool)`

GetCompletionOk returns a tuple with the Completion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletion

`func (o *OtpStatusResponse) SetCompletion(v Completion)`

SetCompletion sets Completion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


