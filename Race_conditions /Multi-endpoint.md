# Multi-endpoint race conditions

### Example

Add an item to your basket or cart, pay for it, then add more items to the cart before force-browsing to the order confirmation page.

Variation when payment validation and order confirmation are performed during the processing of a single request.

Can potentially add more items to your basket during the race window between when the payment is validated and when the order is finally confirmed.

## Aligning multi-endpoint race windows

![](/assets/img/Race_Conditions_2.png)

Delays by network architecture

Delays by endpoint-specific processing

## Connection warming

Back-end connection delays don't usually interfere with race condition attacks because they typically delay parallel requests equally, so the requests stay in sync.

Warming with one or more inconsequential requests like adding a `GET` to homepage to the start of the tab group (`Send group in sequence` - `single connection option`). Then can ignore if 1st behaves diferently.

If there is inconsistent response times on an endpoint, the back-end delay may be interfering with the attack. work around is Turbo Intruder to send warming requests before main attack.

Some servers may delay on pourpose processing requests if too many are received

### Example

Add jacket to cart (too expensive, don't have money).

Remove Jacket and add gift card

Then send in parallel (on repeater) a request to checkout and a request to add jacket. Race condition gives the jacket.
