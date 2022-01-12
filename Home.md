## Optimization & Credentials Validation
- [Credentials Validation](Credentials-Validation)

## Results Location & Reporting
- [Reporting](Reporting)

## Modules
- [users](Module-users)
- [sessions](Module-sessions)
- [logged_on](Module-logged_on)
- [shares](Module-shares)
- [host_info](Module-host_info)

## Audit
When hardened, some modules are left as only possible by a privileged user. Therefore, ensure that your executing user is low-privileged, otherwise the results are most-likely going to be erroneous.

- [users](Audit-users)
- [sessions](Audit-sessions)
- [logged_on](Audit-logged_on)
- [shares](Audit-shares)
- [host_info](Audit-host_info)

## Analysis
While it currently only supports the module `users`, this feature aims to provide scripts executable by the user after collecting results, in order to answer specific questions.

- [users](Analysis-users)