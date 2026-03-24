# SendAzureMail
Send emails trough the Azure mail services
📘 User Documentation — Email Sender Utility
1. Overview
The Email Sender Utility is a command‑line tool that allows users to send emails through Azure Communication Services (ACS).
It supports:

Multiple recipients
HTML or plain‑text content
File attachments
Configurable sender address
Runtime‑provided ACS connection string
Simple and automation‑friendly parameter handling

This tool is designed for automation scripts, system integrations, testing scenarios, and lightweight email dispatching without requiring a user interface or authentication.

2. Requirements
Operating System

Windows 10 or later
Windows Server 2016 or later

Runtime

.NET 6+ Runtime (or a self‑contained EXE if produced that way)

Azure

Valid Azure Communication Services resource
A working connection string
A configured sender email address provisioned in ACS


3. How to Use
The application is executed from the command line:
SendEmail.exe -parameter value

Each parameter begins with a hyphen (-) and is followed by a corresponding value.

4. Supported Parameters

| Parameter            | Description                                                    | Required |
|----------------------|----------------------------------------------------------------|----------|
| `-connectionString`  | Azure Communication Services connection string                 | ✔️       |
| `-senderAddress`     | Sender email address provisioned in ACS                        | ✔️       |
| `-recipient`         | One or multiple recipients separated by `;`                    | ✔️       |
| `-subject`           | Email subject line                                             | ✔️       |
| `-htmlContent`       | Email HTML body (cannot be used with `-plainTextContent`)      | ➖       |
| `-plainTextContent`  | Email plain‑text body (cannot be used with `-htmlContent`)     | ➖       |
| `-attachment`        | One or multiple file paths, separated by `;`                   | ➖       |

5. Usage Examples
5.1 Send a Plain‑Text Email
SendEmail.exe ^
 -connectionString "endpoint=...;accesskey=..." ^
 -senderAddress "noreply@yourservice.azurecomm.net" ^
 -recipient "john@example.com" ^
 -subject "Test Email" ^
 -plainTextContent "Hello, this is a test."


5.2 Send an HTML Email
SendEmail.exe ^
 -connectionString "endpoint=...;accesskey=..." ^
 -senderAddress "noreply@yourservice.azurecomm.net" ^
 -recipient "john@example.com" ^
 -subject "Welcome" ^
 -htmlContent "<b>Welcome!</b> This is your first message."


5.3 Send to Multiple Recipients
-recipient "john@example.com;jane@example.com"


5.4 Send an Email with Attachments
-attachment "C:\files\example.pdf;C:\files\image.png"

Attachments must be valid file paths accessible from the system running the app.

6. Input Validation
The program performs automatic checks:
✔️ Validates email format
✔️ Ensures required parameters are provided
✔️ Ensures that only one of the following is used:

-htmlContent
-plainTextContent

✔️ Warns when attachments are not found
✔️ Uses MIME detection based on file extension

7. Error Messages and Troubleshooting
❌ “Please enter an email-address for the recipient!”
No -recipient provided.
❌ “You cannot use plain text and html at the same time!”
Both body types supplied.
❌ “Attachment not found: ”
The file does not exist.
❌ Azure Error (RequestFailedException)
Typically caused by:

Invalid ACS connection string
Unauthorized sender address
ACS resource misconfiguration


8. Security Considerations

Never hardcode your ACS connection string in the application.
Pass it using the -connectionString parameter or environment variables.
Unsigned EXE files may trigger Windows SmartScreen warnings.
Avoid distributing EXE files via unsafe channels.


9. Limitations

No CC/BCC support (could be added)
No inline attachments yet
Sender address must exist in ACS and cannot be arbitrary
Windows SmartScreen may block unsigned EXEs


10. Notes for Automation
The tool is ideal for:

Scheduled tasks
PowerShell scripts
CI/CD pipelines
System notification services

Example PowerShell automation snippet:
C#& "C:\Tools\SendEmail.exe" ` -connectionString $env:ACS_CONN ` -senderAddress "noreply@xyz.azurecomm.net" ` -recipient "alerts@example.com" ` -subject "System Notification" ` -plainTextContent "Job completed successfully."Weitere Zeilen anzeigen
