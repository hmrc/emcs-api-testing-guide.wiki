# 19 March 2024

## Updates for FS4.1, Push Notifications and Create Test User API

### Additions
* New Push Notifications testing guide
* New testing scenario for endpoint to get a specific message XML body for a movement

### Updates
* Updated Schemas, and example XML messages for FS4.1
* Fixed the Create Test User API to now take an `exciseNumber` instead of using the `eoriNumber` field
  > Existing test users created with the legacy `eoriNumber` temporary solution will still work for EMCS API

### What impact does this have?
You can now get notifications via the PPNS API for messages received

Examples and XSD schemas now align with DDNEA version 3.14 (FS4.1)

Test users can now be created using the Create Test User API by using the `exciseNumber` field in the request

# 7 March 2024

## Test Scenarios Updated

### Additions
* Testing scenarios for the 'Get excise movement' endpoint have been added.
* More test scenarios have been added for the 'Get all messages' endpoint.
* Testing scenarios for the 'Get information relating to an excise trader' endpoint have been added.

### Updates
* Examples of the 'Submit a draft excise movement' and 'Get all movements' endpoints have been updated to include the movement ID.
* Examples of XML validation errors have been added for the 'Submit a draft excise movement' and 'Submit a message for an excise movement' endpoint.
* 'Get all messages' has been updated to reflect that it is now driven by the movement ID instead of the local reference number.
* The scenarios listed in the 'Get all messages' section has been updated to include information on what messages will be returned by the scenario.

### What impact does this have?
You can use the testing guide to test the 'Get excise movement' and 'Get information relating to an excise trader' endpoints.
You can use the testing guide to test using movement IDs.
You can use the testing guide to test more 'Get all messages' scenarios

# 17 November 2023

## Test scenarios updated

### Additions
The test scenarios have been updated with the following changes:

* Test LRNs were added to the 'Submit a draft excise movement' endpoint.
* Example XMLs were added to 'Submit a draft excise movement' and 'Submit a message' endpoints.

### Removals

* The error code test scenarios were removed for the 'Get excise movements' endpoint. They were considered early in development, and included in the Testing Guide in error. 

### What impact does this have?
The test scenarios contain more accurate information to enable more effective testing.

# 09 November 2023

## Test scenarios updated

### Updates
The test scenarios have been updated with the following changes:

* 'Get all messages' and 'Get all movements' example success responses have been updated to reflect that they are arrays.
* IE815 and IE818 test scenarios have been updated to reflect that there are now 2 ways of testing these messages.
* Test scenarios for submitting IE810, IE813, IE819, IE837 and IE871 have been updated to reflect the use of the MessageIdentifier value in testing these messages. Only IE810 and IE837 have been released today, the rest should be released tomorrow.

### What impact does this have?
You can now use the testing guide to test scenarios for IE815, IE818, IE810 and IE837 messages.


# 30 October 2023

## Testing guide created

### Additions
A new testing guide has been created to allow you to test your software with our stubbed test API. This includes:

* Guidance on what steps to take before you start testing
* Guidance on the process to Create a Test User, including advice on using the EORI Number field to enter an Excise Number
* Guidance on the testing process
* Test scenarios for you to complete.

The endpoints included in the test scenarios include:

* Submit a new draft excise movement
* Get excise movements
* Submit a message for an excise movement (IE818 messages only)
* Get all messages for an excise movement using the localReferenceNumber





