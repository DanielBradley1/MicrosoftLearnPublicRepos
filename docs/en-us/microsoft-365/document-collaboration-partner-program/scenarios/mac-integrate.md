<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/document-collaboration-partner-program/scenarios/mac-integrate -->
<!-- Sitemap-Last-Modified: 2026-12-18 -->

# Embed Microsoft documents in your Mac app through the Microsoft 365 Document Collaboration Partner Program

Use MDCPP to let users open, edit, and save Microsoft documents inside your app. This guide covers Mac apps that use `WKWebView` and the commercial Microsoft cloud.

**Before you begin**: Work with your Microsoft integration contact to enable OfficeHome for your app and confirm the supported SDK versions.

## What you build

OfficeHome manages the rendering of Microsoft documents. MDCPP lets you use that existing experience inside your app.

You connect three parts:

- **Your Mac app**: Signs users in with Microsoft Authentication Library \(MSAL\) ObjC and hosts the `WKWebView`.
- **Your HTTPS page**: Runs inside that webview and uses the MDCPP SDK to open documents.
- **The MSAL bridge**: Enables single sign-on for OfficeHome embedded in your HTTPS page, using the account already signed in to your Mac app.

Your app supplies a launch token to your page and separate tokens to OfficeHome. The document editor doesn't request tokens directly from your native app.

![Authentication flow between your Mac app, hosting page, MSAL bridge, OfficeHome, and document editor.](https://learn.microsoft.com/en-us/microsoft-365/document-collaboration-partner-program/images/mac-integration-flow.svg)

## 1. Complete partner onboarding

Supply the following inputs to your Microsoft integration contact and retain the approved values as configuration.

| Input | Owner and required action |
| --- | --- |
| Partner native application ID | You register a public/native client. Don't embed a client secret. Microsoft approves this identity for the integration. |
| Bundle identity and native redirect URI | You configure the signed Mac app and its matching registered MSAL redirect. Keep signing, entitlements, Keychain access, and redirect handling consistent. |
| Partner hosting origin | You host an HTTPS page at the exact origin approved by Microsoft, for example `https://collaboration.example.com`. An origin has no path, query, credentials, or fragment. |
| Tenant, authority, and supported environment | Agree on these with Microsoft. Don't assume the commercial integration is available in every cloud or tenant. |
| MDCPP resource and delegated permission | The OfficeHome resource is `4765445b-32c6-49b0-83e6-1d93765276ca`. Request its MDCPP.ALL scope using either accepted resource alias in the [MDCPP SDK setup](#6-mdcpp-sdk-open-documents-from-your-https-page). This Admin-only delegated permission requires administrator consent in each customer tenant; user-consent settings cannot make it user-consentable. |
| Integration enablement | Microsoft confirms that OfficeHome is enabled for your app. |
| Document access | Supply an accessible SharePoint site and document identifier for the selected user, with the permissions required by your collaboration scenario. |

Use your own app registration and production settings. Microsoft manages the OfficeHome-side setup.

For deployments using the Microsoft Enterprise SSO plug-in, have the device administrator configure the supported plug-in and app eligibility through the normal device-management process. Ad-hoc signing and test-only authentication exceptions aren't production onboarding steps.

## 2. Required components

Use this table as your dependency checklist. Sections 3-6 explain how to integrate each component.

| Component | Purpose | Version or source |
| --- | --- | --- |
| [MSAL ObjC](#3-msal-objc-sign-in-and-acquire-launch-tokens) | Signs users in and acquires tokens in your native app. | **2.19.0** or a newer approved version, through Swift Package Manager. |
| [MSAL bridge](#4-msal-bridge-connect-your-webview) | Enables SSO for OfficeHome embedded in your webview. | Approved `msal-bridge.js` bundle from your Microsoft integration contact. |
| [Native authentication handler](#5-native-handler-connect-the-reference-source) | Connects the JavaScript bridge to your app's MSAL client. | Matching Swift reference source from Microsoft; not a separate SDK. |
| [MDCPP SDK](#6-mdcpp-sdk-open-documents-from-your-https-page) | Opens Microsoft documents from your HTTPS page. | [`@microsoft/document-collaboration-sdk` **2.2.1**](https://www.npmjs.com/package/@microsoft/document-collaboration-sdk/v/2.2.1), through npm. |

Confirm the supported component versions and app enablement with your Microsoft integration contact.

## 3. MSAL ObjC: Sign in and acquire launch tokens

Your Mac app signs the user in and supplies the MDCPP launch token. Reuse your existing MSAL client if your app already has one.

Use [MSAL ObjC 2.19.0](https://github.com/AzureAD/microsoft-authentication-library-for-objc/releases/tag/2.19.0) or a newer approved version. Version 2.19.0 requires macOS 14 or later.

1. In Xcode, choose **File** > **Add Package Dependencies** and enter `https://github.com/AzureAD/microsoft-authentication-library-for-objc`.
2. Select your approved version and add the **MSAL** library to your app target.
3. Configure your app's redirect, Keychain access, and signing using the [MSAL setup guide](https://learn.microsoft.com/en-us/entra/msal/objc/install-and-configure-msal#configuring-your-project-to-use-msal).
4. Use the calls that follows for your app's sign-in and launch-token acquisition.

The examples use Swift with the MSAL ObjC library. The helper functions are example app code, not additional MSAL APIs.

### Create your MSAL client

Pass **your app's** client ID, native redirect, and authority URL from onboarding. Create the client once and reuse it.

```swift
import AppKit
import MSAL

let mdcppScopes = ["https://m365.cloud.microsoft/v2/MDCPP.ALL"]

func makeMSALClient(
    clientId: String,
    nativeRedirectUri: String,
    authorityURL: URL
) throws -> MSALPublicClientApplication {
    let configuration = MSALPublicClientApplicationConfig(
        clientId: clientId,
        redirectUri: nativeRedirectUri,
        authority: try MSALAADAuthority(url: authorityURL)
    )
    return try MSALPublicClientApplication(configuration: configuration)
}
```

### Sign the user in when interaction is needed

Call this from your sign-in UI when no account is selected, or when MSAL reports that interaction is required. If an account is already selected, pass it through rather than switching users.

```swift
@MainActor
func signInForMdcpp(
    application: MSALPublicClientApplication,
    presentingViewController: NSViewController,
    selectedAccount: MSALAccount? = nil,
    claims: MSALClaimsRequest? = nil,
    completion: @escaping @Sendable (MSALResult?, Error?) -> Void
) {
    let webParameters = MSALWebviewParameters(
        authPresentationViewController: presentingViewController
    )
    let parameters = MSALInteractiveTokenParameters(
        scopes: mdcppScopes,
        webviewParameters: webParameters
    )
    parameters.account = selectedAccount
    parameters.claimsRequest = claims
    application.acquireToken(with: parameters, completionBlock: completion)
}
```

In your completion callback, handle errors before using the result. On success, retain `result.account` as the selected account. If an account was already selected, reject a result for a different account. Update the UI on the main thread.

**MDCPP.ALL requires administrator consent.** Arrange approval for the intended users in each customer tenant. Approval limited to an administrator's own account doesn't cover other users. Existing approval may mean no new consent prompt appears.

### Acquire the launch token silently

Use the selected account when the hosting page requests a launch token. Pass any validated claims challenge through to MSAL.

```swift
func acquireMdcppToken(
    application: MSALPublicClientApplication,
    account: MSALAccount,
    claims: MSALClaimsRequest? = nil,
    completion: @escaping @Sendable (MSALResult?, Error?) -> Void
) {
    let parameters = MSALSilentTokenParameters(
        scopes: mdcppScopes,
        account: account
    )
    parameters.claimsRequest = claims
    parameters.forceRefresh = claims != nil
    application.acquireTokenSilent(with: parameters, completionBlock: completion)
}
```

Return `result.accessToken` only after a successful, same-account result. Keep document launch disabled until acquisition succeeds. Surface cancellation, policy, and network errors; only an interaction-required result should lead to another sign-in prompt.

These are requests for **your app**. OfficeHome's own token requests are handled by the [native reference handler](#5-native-handler-connect-the-reference-source), using the same MSAL client and selected account.

## 4. MSAL bridge: Connect your webview

Install the bridge in your app's `WKWebView` so embedded OfficeHome can use the native sign-in.

1. Obtain the approved `msal-bridge.js` bundle from your Microsoft integration contact.
2. Add it to your app's resources and keep the supplied license notices.
3. Use the matching [native reference handler](#5-native-handler-connect-the-reference-source).
4. Register the handlers and inject the bridge before loading your HTTPS page.

The following helper shows the WebKit wiring. Pass the packaged JavaScript as `bridgeJavaScript` and use the handler name specified by the reference source.

```swift
import WebKit

@MainActor
func makePartnerWebView(
    bridgeJavaScript: String,
    authenticationHandler: any WKScriptMessageHandler,
    authenticationHandlerName: String,
    launchTokenHandler: any WKScriptMessageHandlerWithReply
) -> WKWebView {
    let controller = WKUserContentController()
    controller.add(authenticationHandler, name: authenticationHandlerName)
    controller.addScriptMessageHandler(
        launchTokenHandler,
        contentWorld: .page,
        name: "mdcppLaunchToken"
    )
    controller.addUserScript(WKUserScript(
        source: bridgeJavaScript,
        injectionTime: .atDocumentStart,
        forMainFrameOnly: false
    ))

    let configuration = WKWebViewConfiguration()
    configuration.userContentController = controller
    configuration.websiteDataStore = .default()
    return WKWebView(frame: .zero, configuration: configuration)
}
```

The handler arguments are objects from your integrated reference source, not constructors supplied by MSAL. `mdcppLaunchToken` is the app-defined callback used in Section 6.

Load only your approved HTTPS hosting page. Making the bridge visible to a frame does not authorize that frame; keep the native handler's caller checks.

## 5. Native handler: Connect the reference source

The JavaScript bridge needs a Swift handler in your app. The MDCPP SDK doesn't install this native code.

1. Obtain the reference source that matches your bridge bundle from your Microsoft integration contact.
2. Add the Swift files to your app target and keep the supplied license notices.
3. Connect the handler to your MSAL client, selected account, and sign-in presentation controller.
4. Connect account changes, webview navigation, and teardown to the handler's cleanup. Keep its security checks and request handling intact.

The reference source supplies the message handling, OfficeHome-specific MSAL request settings, and frame-local replies. You connect it to your app; you don't implement a new authentication protocol.

Keep its two responsibilities separate:

| Request | What the handler does |
| --- | --- |
| Your page asks for an MDCPP launch token | Validate the page and requested scope, then use your app's selected account and the launch-token call from Section 3. |
| Embedded OfficeHome asks for its own token | Apply the supplied OfficeHome configuration and call MSAL for that request. Your app's own MSAL client configuration stays unchanged. |

Preserve the supplied checks for trusted callers, selected account, requested scopes, and claims. The handler must return errors to the requesting frame, keep silent requests silent, and reject results that arrive after sign-out, account changes, or navigation. Do not expose refresh tokens or allow the editor to call native authentication directly.

## 6. MDCPP SDK: Open documents from your HTTPS page

Install [MDCPP SDK 2.2.1](https://www.npmjs.com/package/@microsoft/document-collaboration-sdk/v/2.2.1) in your HTTPS page project.

```bash
npm install --save-exact @microsoft/document-collaboration-sdk@2.2.1
```

Import it in the JavaScript module your web build bundles for the page.

```javascript
import * as mdcpp from "@microsoft/document-collaboration-sdk";
```

SDK 2.2.1 includes the web-side native-sign-in option. Your page supplies `fetchAccessToken` and sets `useNativeLauncherAuth: true`; it does not implement OfficeHome's authentication protocol.

### Connect the launch-token callback

Use the `mdcppLaunchToken` handler registered in [section 4](#4-msal-bridge-connect-your-webview). This is your app's callback, not an API supplied by the MSAL bridge.

Implement `fetchAccessToken(resourceUrl, claims)` on your hosting page. Its native callback must:

- Accept calls only from the approved **main-frame partner origin**.
- Supply the host application's MDCPP.ALL access token for the selected account using normal MSAL acquisition and renewal.
- Accept the exact scopes `https://www.office.com/v2/MDCPP.ALL` and `https://m365.cloud.microsoft/v2/MDCPP.ALL`. Both identify the same approved MDCPP resource and permission; reject other resources/scopes rather than treating arbitrary URLs as acquisition authority.
- Parse and pass supported claims challenges to MSAL separately from scopes. Reject malformed or unsupported multiple challenges rather than ignoring them.
- Propagate cancellation, policy, and interaction-required failures without returning an old token or inventing a successful result.

Both accepted scopes identify the same permission. The native handler can normalize either to the `m365.cloud.microsoft` scope used in Section 3 after validation. Don't append `/.default` or accept other scopes.

For the callback name introduced previously:

```javascript
async function fetchAccessToken(resourceUrl, claims = []) {
    const handler = window.webkit?.messageHandlers?.mdcppLaunchToken;
    if (!handler) {
        throw new Error("Native launch-token integration is unavailable.");
    }
    const response = await handler.postMessage({ resourceUrl, claims });
    if (typeof response?.accessToken !== "string" || !response.accessToken) {
        throw new Error("Native MDCPP token acquisition failed.");
    }
    return response.accessToken;
}
```

The origin, resource, account, and claims checks belong in the native callback even when the hosting page also validates its inputs. Keep the token in the callback flow; don't place it in a navigation URL, persistent browser storage, or diagnostic log.

### Open a document

Set `sessionInfo.useNativeLauncherAuth: true` for each applicable Mac launch. Using the `mdcpp` import previously:

```javascript
mdcpp.initializeMeeting({
    hostName: "Partner application",
    hostClientType: "desktop",
});

const result = await mdcpp.startCollaboration({
    meetingInfo: { id: meetingId },
    userInfo: { userId },
    documentInfo: {
        documentType: mdcpp.DocumentType.Word,
        documentIdentifier: { siteUrl, sourceDoc },
    },
    sessionInfo: {
        hostCorrelationId: crypto.randomUUID(),
        useNativeLauncherAuth: true,
    },
    container,
    fetchAccessToken,
});

if (!result.isBootSuccess) {
    throw new Error(
        result.errorInfo?.errorMessage || "Document launch failed."
    );
}
```

`meetingId`, `userId`, `siteUrl`, `sourceDoc`, and `container` come from your application's collaboration experience. `userInfo.userId` is required: supply your application's stable user identifier, consistent across the user's interactions, using alphanumeric characters and hyphens. `documentInfo.documentType` is also required; this example opens a Word document. Use the matching `mdcpp.DocumentType` value for the actual document. Use the normal SDK lifecycle to end an existing collaboration before replacing it.

The same per-launch option is defined for `launch`, `launchStartPage`, and `joinCollaboration`. Leave it unset for Windows and web. Preserve the editor's existing authentication configuration; this option is for OfficeHome, not the editor.

**Use the partner's launch-token callback, not a browser sign-in shortcut.** Use `fetchAccessToken` for your page's MDCPP launch token and keep it separate from OfficeHome's authentication interface. Don't change the reference source's caller policy to let your page use that interface. A successful browser sign-in doesn't prove use of the native app's account.

## 7. Confirm Microsoft enablement

Work with your Microsoft integration contact to confirm that OfficeHome is enabled for your app and HTTPS hosting page, and that your SDK versions are supported.

Microsoft manages OfficeHome's service configuration, sign-in integration, and document rendering. You don't need to configure those internal services or change the Microsoft editor.

Complete your app integration and the [final checks](#8-final-checks) using the configuration provided during onboarding. Installing the libraries alone doesn't complete onboarding.

## 8. Final checks

Use dedicated test accounts to confirm the following in your signed macOS app with OfficeHome.

- OfficeHome uses the account signed in to your app.
- Users can open, edit, save, and reopen documents with their changes intact.
- Missing administrator approval or document access produces a clear message.
- Users can complete required multi-factor authentication \(MFA\) or organizational sign-in prompts. Cancellation doesn't continue the operation.
- Restarting, switching accounts, and signing out do not expose another account's content.
- Sign-in, network, and document-launch failures show clear errors and a retry option.
- Unapproved pages cannot access tokens or account information through your app.

For help, share the error code and correlation ID, if available, with your Microsoft integration contact. Never share tokens or private account data.

## See also

- [MSAL for iOS and macOS](https://github.com/AzureAD/microsoft-authentication-library-for-objc)
- [MSAL token-parameter API contract](https://github.com/AzureAD/microsoft-authentication-library-for-objc/blob/20b9960760ee0c6ef7193e8cb13ad3db6549c322/MSAL/src/public/MSALTokenParameters.h)\*
- [MSAL bridge packaging, transport, and lifecycle contract](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/f78bee4fdac6a01437e563a50af0e6a48e7aea7c/lib/msal-bridge/README.md)\*
- [MDCPP SDK 2.2.1](https://www.npmjs.com/package/@microsoft/document-collaboration-sdk/v/2.2.1)

\* The pinned source references explain the inspected contracts. MSAL ObjC 2.19.0 identifies when its request-scoped APIs first shipped, not approval of the complete integration or automatic capability enablement. Retain the approved onboarding package and version matrix.
