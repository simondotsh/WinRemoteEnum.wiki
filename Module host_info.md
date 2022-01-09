`host_info` is dedicated to reporting information about the host, such as its OS version, role, domain and if the user is a local administrator on it.

## Fields

* **dns_hostname**: The host's FQDN.
* **os**: The Windows version.
* **build**: The build number of the OS.
* **machine_role**: The host's role ([DSROLE_MACHINE_ROLE](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-dssp/09f0677f-52e5-454d-9a65-0e8d8ba6fdeb)).
* **netbios_domain_name**: The short name of the domain that the host is joined to, containing a maximum of 15 characters (e.g. `CONTOSO`).
* **domain_name**: Same as above, except this is the long name (e.g. `CONTOSO.COM`).
* **smbv1_enabled**: Can a client negotiate with this host using SMBv1?
* **smb_signing_required**: Is SMB signing required when negotiating with this host?
* **local_admin**: Does the user have local administration privileges on this host? 
  * This is concluded by attempting to open the Service Control Manager (SCM) database with all privileges.

## RPC Methods Used
### MS-DSSP
* [DsRolerGetPrimaryDomainInformation](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-dssp/7f422081-32e8-446e-b41c-ed5e72417ae5).

### MS-SCMR
* [ROpenSCManagerW](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-scmr/dc84adb3-d51d-48eb-820d-ba1c6ca5faf2).
* [RCloseServiceHandle](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-scmr/a2a4e174-09fb-4e55-bad3-f77c4b13245c).