Auditing `shares` simply reports if network shares are readable by the user. It can be seen as the light version of the module.

## Why Should I Harden This?
Credentials found in network shares is an easy vector for malicious actors to elevate their privileges, often allowing to pivot further in the domain.

Please do not ever store credentials in a share.

## How To Harden
By eliminating the most amount of shares readable by low-privileged domain users, it is less likely for an actor to stumble upon privileged credentials unknowingly left accessible by all.