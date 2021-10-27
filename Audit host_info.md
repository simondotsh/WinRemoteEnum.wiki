Executing an audit of `host_info` will report if the host supports SMBv1, and if SMB signing is required.

## Why Should I Harden This?
* SMBv1 has been deprecated by Microsoft, and does not implement the security features that further versions do. See the article [Stop using SMB1](https://techcommunity.microsoft.com/t5/storage-at-microsoft/stop-using-smb1/ba-p/425858).

* SMB signing ensures that the message has not been tampered with, and therefore is successful against the infamous NTLM relay attack through SMB.

## How To Harden
### SMBv1
* [Stop using SMB1](https://techcommunity.microsoft.com/t5/storage-at-microsoft/stop-using-smb1/ba-p/425858).
* [How to detect, enable and disable SMBv1, SMBv2, and SMBv3 in Windows](https://docs.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3).

### SMB signing:
* [Configure SMB Signing with Confidence](https://techcommunity.microsoft.com/t5/storage-at-microsoft/configure-smb-signing-with-confidence/ba-p/2418102).
* [Overview of Server Message Block signing](https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/overview-server-message-block-signing).
* [Microsoft network server: Digitally sign communications (always)](https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/microsoft-network-server-digitally-sign-communications-always).