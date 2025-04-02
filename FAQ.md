## Why Go?

The command line tool is written in Go because it allows us to create a single and small executable file for Windows, macOS, and Linux that doesn't require any dependencies and can be easily distributed. Go is a popular and great language for writing command line tools, because of its simplicity and performance. We are not fans of Rust ;) but we are not against it. We just wanted to use a language that is easy to learn and use.

## Why open source?

This command line tool allows not only customize the Chromium binaries, but also sign and notarize them. When you give a tool your signing certificate or Apple ID, you should trust the tool and be sure that it doesn't send your data to external servers. We want to be transparent and show you that we don't send your data anywhere. The tool is open source and you can check the code yourself. You can also build the tool yourself and use it without any limitations.

## Where can I get a signing certificate?

For Windows, you can acquire an Extended Validation (EV) Code Signing certificate from one of the [supported certificate authorities](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-cert-manage#get-or-renew-a-code-signing-certificate) like DigiCert, Sectigo (formerly Comodo), or Godaddy. You can also use a self-signed certificate for testing purposes, but it's not recommended for production.

For macOS, you can acquire a Developer ID Application certificate from Apple. You need to enroll in the Apple Developer Program to get a certificate. You can find more information about how to get a certificate in the [Apple Developer documentation](https://developer.apple.com/support/certificates/).