# VAuLT iOS App (vault_ios)

The mobile companion app for the VAuLT platform. Written in Swift, built with
CocoaPods, targeting iOS 13+. It talks to the `frontend` JSON API of the
[VAuLT backend](../vault_web/README.md) at `/api/*`.

## Requirements

- macOS with Xcode and CocoaPods installed.
- A physical iPhone or iPad for testing camera-based QR scanning.

## Setup

```bash
cd vault_ios/Vault
pod install
open Vault.xcworkspace
```

In Xcode, open the Vault target's Signing & Capabilities tab and select the
Apple Developer Team and provisioning for your build. The checked-in app
bundle identifier is `com.cocorefactors.vii`.

## Configure the backend

Set `Router.serverURLString` in
[`Vault/Vault/ApiController.swift`](Vault/Vault/ApiController.swift) to the
Vii PHP frontend origin, for example `https://vii.example.com`. The app
appends `/api` to this address. Use an HTTPS hostname that the device can
reach. On a physical device, `localhost` points to the device itself.

Rebuild after changing the address. Confirm the configured address for the
specific TestFlight build you plan to test. The gateway's `VAULT_API_URL`
must point to the same Vii environment.

## Test a Canvas QR launch

1. In a Canvas test course, link an active Vii quest to an assignment
   using the VAuLT Experience picker.
2. Open the assignment as a test student.
3. Scan the QR code with the VAuLT app and confirm the selected quest opens.
4. Complete the quest and verify the score in the student's Canvas gradebook
   column.

The app redeems the short-lived launch code with the gateway, then uses its
configured Vii backend for quest downloads and progress. Keep the `vault`
URL scheme in [`Info.plist`](Vault/Vault/Info.plist) for `vault://` links.

## Optional sign-in

Google Sign-In is disabled in the current [Podfile](Vault/Podfile).
Apple Sign-In requires its own Apple configuration. Canvas QR launches
use gateway launch-code redemption.
