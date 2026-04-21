# Email SMTP Test

## URL
cmhshealth-org.mail.protection.outlook.com

## Testing Code
I tested it with this PowerShell script:

```powershell
$EmailMessage = @{
    To         = "mferguson@cmhshealth.org"
    From       = "mferguson@cmhshealth.org"
    Subject    = "Test email"
    Body       = "Test email for Direct Send"
    SmtpServer = "cmhshealth-org.mail.protection.outlook.com"
    Port       = "25"
    UseSSL     = $true
}
Send-MailMessage @EmailMessage
```

I also tested it with this `openssl s_client` command:

```bash
openssl s_client -starttls smtp \
  -connect csuci-edu.mail.protection.outlook.com.:25 \
  -crlf -quiet <<'EOF'
EHLO linux-test.local
MAIL FROM:<alex.relis937@csuci.edu>
RCPT TO:<alex.relis937@csuci.edu>
DATA
Subject: Test email

You been hacked!!!!!
.
QUIT
EOF
```
