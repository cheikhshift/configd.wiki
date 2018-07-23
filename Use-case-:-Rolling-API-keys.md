
## About
This page covers a use case involving a fictional company. This company will be called Mighty Commerce Inc. The company is facing a crisis with rolling their production Stripe keys.

### Overview
Mighty Commerce Inc developed a retail platform, the platform displayed and sold products. The company chose Stripe to process its credit transactions. One day, the company decided to open a market place. To open this market place, their software needed a new set of Stripe keys, from the account with market place support.

### Crisis
The engineer who worked on the platform no longer worked with the company. The engineer left poorly documented code, leaving the current engineers in confusion. Luckily, the engineer used `configd` to store and retrieve stripe information.

### Solution
The firm's current engineers simply updated the configuration data. As a result, Mighty Commerce's platform now supports market places.