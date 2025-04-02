## Why Go?

The command-line tool is written in Go because it allows us to create a single, lightweight executable for Windows, macOS, and Linux that requires no dependencies and can be easily distributed. Go is a popular and powerful language for writing command-line tools due to its simplicity and performance.

We are not fans of Rust 😉, but we are not against it. We simply wanted to use a language that is easy to learn and use.

## Why open source?

This command-line tool not only allows customization of Chromium binaries, but also supports signing and notarization. When you provide a tool  with your signing certificate or Apple ID, you need to trust the tool and be sure that it won't send your data to external servers.

We believe in transparency, which is why the tool is open source—you can review the code yourself. You can also build yourself and use it without any limitations.

## Where can I get a signing certificate?

For Windows, you can obtain an Extended Validation (EV) Code Signing certificate from one of the [supported certificate authorities](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-cert-manage#get-or-renew-a-code-signing-certificate) like DigiCert, Sectigo (formerly Comodo), or Godaddy. You can also use a self-signed certificate for testing purposes, but it's not recommended for production.

For macOS, you can obtain a Developer ID Application certificate from Apple. You need to enroll in the Apple Developer Program to get a certificate. You can find more information about how to get a certificate in the [Apple Developer documentation](https://developer.apple.com/support/certificates/).