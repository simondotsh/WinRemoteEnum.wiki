`logged_on` returns users logged onto a target by enumerating registry keys through the Remote Registry service.

Similarly to the `sessions` module, this can help to hunt privileged users.

## What Do the Results Mean?
The reported users are logged on the target, and may have authenticated using a protocol that caches their NT hash.

## RPC Methods Used
### MS-LSAD
* [LsarOpenPolicy2](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/9456a963-7c21-4710-af77-d0a2f5a72d6b).
* [LsarClose](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsad/99dd2d7a-b0fc-4c6d-837a-2b4d342383ae).

### MS-LSAT
* [LsarLookupSids](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lsat/eb7ac899-e697-4883-93de-1e60c7720c02).

### MS-RRP
* [OpenUsers](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-rrp/694e57f4-da3e-4285-8b71-3181d71d6cd1).
* [BaseRegEnumKey](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-rrp/668627e9-e0eb-4ab1-911f-0af589beeac3).