# Time-sensitive attacks

### Example

High-resolution timestamps used instead of crypto secure random strings to generate tokens.

Consider a pass reset token, randomized using timestamps. Could trigger 2 pass resets for 2 users with same token, just time the requests with same timestamps.

### Example

Reset pass

`POST /forgot-password` repeating generates links with different tokens


Group 2 requests of `/forgot-password`

Then send `GET` to get a new session (phpsession + csrf) and paste them to one of the requests.

Sending them in parallel will get same response times (bypassing per session locking).


Finally can change one of the requests usernames to the other user (admin for example), send in parallel, and when opening the email link change the username on URL to admin and will get to change his pass. 
