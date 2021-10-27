For lack of a better short name, the `users` module will enumerate users, groups and theirs members from the local account and built-in domains of the target. In order to make sense out of this, one must understand the different type of domains that can be retrieved and queried on a computer.

## Types of Domain
These definitions can be found in [MS-LSAD's glossary](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/31ca2a31-0be4-4773-bcef-05ad6cd3ccfb).

### Primary Domain
This is the domain that a computer is joined to and managed by domain controllers.

### Local Account Domain
This domain matches the computer's NetBIOS name and stores the local users and groups that are created. 

On a domain controller, this domain can also be retrieved using `LsarQueryInformationPolicy2` when specifying `PolicyLocalAccountDomainInformation`; however when attempting to open it with `SamrOpenDomain`, we are greeted with `STATUS_NO_SUCH_DOMAIN`. Therefore, it is safe to simply say that it is nonexistent on a domain controller.

### Account Domain
On a domain-joined computer, this is the same as the local account domain. 

On a domain controller, it is the same as the primary domain.

### BUILTIN Domain
Built-in groups, such as `Administrators` and `Remote Desktop Users`, are stored in this domain known under the SID `S-1-5-32`. 

On a domain controller, the built-in domain becomes part of the primary domain in its dedicated CN named `Builtin`. Performing `SamrOpenDomain` using the aforementioned SID will nonetheless return groups in the CN and their members, following the same behavior as a non-domain controller machine.

## SID Mapping
Once groups and their members have been gathered from the target, the results will be under the form of SIDs. These are matched against a list of known SIDs in order to avoid requesting what is known.

Since this will almost without a doubt leave some SIDs unmapped, the tool leverages `LsarLookupSids` to request the mapping off the target. The method is used with the lookup level of `LsapLookupWksta`, which will attempt mapping in the following order:

1. Locally (known SIDs, the BUILTIN domain and then the local account one)
2. Primary Domain (therefore, the DC will be queried)
3. Trusted Domains (DC(s) of the trusted domain(s))

If some SIDs cannot be resolved, they will simply be reported as is.

## Regarding Domain Controllers
Since the module queries the local account domain and it does not exist on domain controllers, they are avoided in this module.

While the built-in domain may be enumerated, this operation is left to the user since it can simply be accomplished with a LDAP query. 

The account domain could also be queried but would return all users of the primary domain. This is not desirable in a large domain. Consider a LDAP query if you require this operation.

## RPC Methods Used
### MS-DSSP
* [DsRolerGetPrimaryDomainInformation](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-dssp/7f422081-32e8-446e-b41c-ed5e72417ae5).

### MS-LSAD
* [LsarOpenPolicy2](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/9456a963-7c21-4710-af77-d0a2f5a72d6b).
* [LsarQueryInformationPolicy2](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/516f503c-0230-489d-b012-e650b46b66a2).
* [LsarClose](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/99dd2d7a-b0fc-4c6d-837a-2b4d342383ae).

### MS-LSAT
* [LsarLookupSids](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsat/eb7ac899-e697-4883-93de-1e60c7720c02).

### MS-SAMR
* [SamrConnect](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/defe2091-0a61-4dfa-be9a-2c1206d53a1f).
* [SamrOpenDomain](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/ba710c90-5b12-42f8-9e5a-d4aacc1329fa).
* [SamrOpenAlias](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/c3696b76-2005-4eba-820d-91fdded3422d).
* [SamrEnumerateUsersInDomain](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/6bdc92c0-c692-4ffb-9de7-65858b68da75).
* [SamrEnumerateAliasesInDomain](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/ce340cff-edef-4356-ace0-33d2874d306b).
* [SamrGetMembersInAlias](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/5909af7f-858b-4cc7-a2e4-f852070d479d).
* [SamrCloseHandle](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-samr/55d134df-e257-48ad-8afa-cb2ca45cd3cc).