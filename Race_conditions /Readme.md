# Limit overrun race conditions

Limit overruns are a subtype of so-called "time-of-check to time-of-use" (TOCTOU) flaws

### Example 

Applying discount

Checks:

1. code not used
2. apply discount to order total
3. update on database code used

If send request to apply discount at same (almost) time, then could apply the discount more than once.

Detecting and exploiting limit overrun race conditions with Burp Repeater

![](/assets/img/Race_Conditions_1.png)

Burp automatically adjusts the technique based on HTTP version:

For `HTTP/1`, it uses the classic last-byte synchronization technique.

For `HTTP/2`, it uses the single-packet attack technique, first demonstrated by PortSwigger Research at Black Hat USA 2023.

The single-packet attack enables you to completely neutralize interference from network jitter by using a single TCP packet to complete 20-30 requests simultaneously.

### Example

#### Solving with burp community edition, send group:

On apply coupon. 

Group tabs of the same request, for example 20 times. Send request with option `Send group (parallel)`

Will see that the request applied the coupon more than 1 time (even it had this restriction)


#### Solving with burp pro, custom actions on repeater:

In Repeater, open the Custom actions side panel.

Click New > From template, then select Trigger race condition.

Save the template to the Custom actions side panel without making any modifications.

Click  beside the Trigger race condition custom action. The request is sent 20 times in parallel.

## Hidden multi-step sequences

One request can initiate multi-step sequence, called sub-states

### Example

Flawed MFA, lets perform first part of login using known creds, then go directly to app via forced browsing bypassing MFA

	session['userid'] = user.userid
    if user.mfa_enabled:
    session['enforce_mfa'] = True
    # generate and send MFA code to user
    # redirect browser to MFA code entry form

Sub-state where user temporarily has a valid logged-in session, but MFA not enforced. Attacker could exploit sending login with request to autenticated endpoint.

## Methodology

predict -> probe -> prove

### Predict

Testing all endpoints is not practical, 2 questions:

* Is critical endpoint?
* Is there potential collision?

### Example 

Password reset. If use a session of another userId whose user pass is reset?

### Probe for clues

Check endpoints sending group in sequence on repeater.

Next send same group of request using single-packet attack (or last-byte sync if HTTP/2 not supported) to minimize jitter. Send group in parallel or turbo intruder.

* Option trigger race conditions custom action on burp

### Prove the concept:

Understand and replicate

## Race conditions with Turbo Intruder

To detect and exploit

Requires python knowledge but good for complex task such as multiples entries, staggered request timing or large number of requests.

### Usage

1. Check `HTTP/2` compatibility.
2. Set the `engine=Engine.BURP2` and `concurrentConnections=1` configuration options for the request engine.
3. When queueing your requests, group them by assigning them to a named gate using the gate argument for the `engine.queue()` method.
4. To send all of the requests in a given group, open the respective gate with the `engine.openGate()` method.

```
def queueRequests(target, wordlists):
engine = RequestEngine(endpoint=target.endpoint,
                        concurrentConnections=1,
                        engine=Engine.BURP2
                        )
```
							
queue 20 requests in gate '1'
  ```
for i in range(20):
	engine.queue(target.req, gate='1')
```
    
send all requests in gate '1' in parallel
`engine.openGate('1')`
    
    
race-single-packet-attack.py template provided in Turbo Intruder's default examples directory.

## Session-based locking mechanisms

PHP's native session handler module only processes one request per session at a time.

If you notice that all of your requests are being processed sequentially, try sending each of them using a different session token.

