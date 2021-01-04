ℹ **Version 0.2.0 of MSGraphPSEssentials** introduced a new function - **New-RefreshTokenCredential** - and the existing function **New-MSGraphAccessToken** received a new parameter - **-RefreshTokenCredential**.  These additions cater exactly to the task that is covered below.  So while the sample below is still perfectly relevant, please be advised that it is now even simpler and soon I will update this page with the new improvements.

---

You may be aware of the commonly accepted secure solution of storing account credentials in Windows using `Get-Credential | Export-Clixml`. Get-Credential builds a `[System.Management.Automation.PSCredential]` object which is made up of a plain text (`[string]`) `UserName` property, and a secure string (`[securestring]`) `Password` property.  Since PowerShell 3.0, the `Export-Clixml` cmdlet has been made to be aware of PSCredential objects and will use the Windows Data Protection API to encrypt the secure string password property within the XML file which is written to disk.

I'd like to share a method I've come up with for securely storing Azure AD access tokens (and refresh tokens) the exact same way.  More specifically, I'm talking about the token objects that are spit out from the **MSGraphPSEssentials** function `New-MSGraphAccessToken`.  If you haven't seen what these look like, they look like this:

```powershell
$TokenObject = New-MSGraphAccessToken -ApplicationId 18cb2c2f-d2a0-496e-a7a5-e7206b9d3798 -Scopes Mail.ReadWrite.Shared, Mail.Send.Shared, offline_access -Endpoint Organizations

# Take a peak inside:
$TokenObject [enter]

token_type     : Bearer
scope          : Sites.Manage.All profile openid email Mail.ReadWrite.Shared Mail.Send.Shared
expires_in     : 3599
ext_expires_in : 3599
access_token   : eyJ0eXAiOiJKV1Qi...< lots of characters >...5DJ6Pw
refresh_token  : 0.ASwAHZjO8NQxGk...< lots of characters >...ipaEQA
```

**The goal:** Store the application ID and this $TokenObject's contents securely using Export-Clixml.

The solution is actually pretty simple.  Since the ApplicationId is not sensitive, we can store this in the UserName property of a PSCredential.  We just need to somehow get the tokens object into text form, make that secure, and then store that in the Password property of the PSCredential.  Here's how to do that:

```powershell
[PSCredential]::new(
    '18cb2c2f-d2a0-496e-a7a5-e7206b9d3798',
    (ConvertTo-Json $TokenObject | ConvertTo-SecureString -AsPlainText -Force)
) |
Export-Clixml AppCred_18cb2c2f-d2a0-496e-a7a5-e7206b9d3798.xml
```

And that's that, the application ID as well as the entire token object are safely stored to disk, with the sensitive tokens encrypted, decryptable only by the current user, on the current system.  Mission accomplished.

Now, on the other side of this, to re-import this for use later on in our scripts (e.g. after we've closed PowerShell, logged off, maybe even rebooted) we need to import the XML file, then convert the secure `Password` property back to plain text, and finally rehydrate it back into an object that we can use with the MSGraphPSEssentials functions.

For this, I'm going to share a tiny function that I already have posted as a Gist on GitHub ([ConvertFrom-SecureStringToPlainText.ps1](https://gist.github.com/JeremyTBradshaw/10c67244cf380a66b6ca0e59139cd11d)).

```powershell
# Setting up the aforementioned function (and a nice and short alias for it):
function ConvertFrom-SecureStringToPlainText ([System.Security.SecureString]$SecureString) {

    [System.Runtime.InteropServices.Marshal]::PtrToStringAuto(
        [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($SecureString)
    )            
}
New-Alias -Name s2p -Value ConvertFrom-SecureStringToPlainText

# Now onto importing the XML:
$AppCred = Import-Clixml .\AppCred_18cb2c2f-d2a0-496e-a7a5-e7206b9d3798.xml

# We can perform the re-conversion on the fly while we get a new access token:
$NewTokenObject = New-MSGraphAccessToken -ApplicationId $AppCred.UserName -RefreshToken (s2p $AppCred.Password | ConvertFrom-Json)
```

I will be adding the `ConvertFrom-SecureStringToPlainText` function (and maybe the `s2p` alias too) to **MSGraphPSEssentials** in a coming release.  Once I do, this sample will be that much easier to repeat, until then, I hope the code samples above are helpful.

ℹ **Note:** For what it's worth, the `ConvertFrom-SecureStringToPlainText` function is matched in PowerShell 6+ by the built in (and improved) `ConvertFrom-SecureString -AsPlainText`.  Windows PowerShell never got the love, and there is no `-AsPlainText` parameter for the same cmdlet.  This is why I'll include the function in the module (to bring the love to 5.1).