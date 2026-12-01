# Single-endpoint race conditions

### Example

Password reset: stores ID and reset token un user's session.

Sending 2 password reset requests from same session, but different usernames could cause coalission.

![](/assets/img/Race_Conditions_3.png)

*Note: could require multiple attempts, steps need to be in right order.

### Example

Update email functionality, send email to confirm.

Can send in parallel two requests one with changing normally and another with the user with admin privs who has a pending invite.

There is a collision that allows to take ownership of the user with admin privs.
