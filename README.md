# Delta Developer API Documentation

> Complete reference for building Mini Apps and Standalone integrations on the Delta passwordless digital money network.

## Table of Contents

- [1. Overview & Introduction](#1-overview--introduction)
- [2. Developer Console](#2-developer-console)
  - [2.1 Become a Developer](#21-become-a-developer)
  - [2.2 DApp Management](#22-dapp-management)
- [3. Mini App SDK](#3-mini-app-sdk)
- [4. Standalone App Integration](#4-standalone-app-integration)
  - [4.1 Authentication Flow](#41-authentication-flow)
  - [4.2 DApp Top-up](#42-dapp-top-up)
  - [4.3 User Withdrawal](#43-user-withdrawal)
- [5. Inter-canister Calls (Motoko)](#5-inter-canister-calls-motoko)
  - [5.1 Building the Account Client (buildAcctClient)](#51-building-the-account-client-buildacctclient)
  - [5.2 Verifying Auth On-chain (initAcct)](#52-verifying-auth-on-chain-initacct)
- [6. Technical Reference](#6-technical-reference)
  - [6.1 Common Types](#61-common-types)
  - [6.2 Account Canister](#62-account-canister)
  - [6.3 DApp Center Canister](#63-dapp-center-canister)
  - [6.4 Ledger Canisters](#64-ledger-canisters)

## 1. Overview & Introduction

[Delta](https://delta.kim) is a passwordless digital money network built on ICP (Internet Computer Protocol). Rather than relying on traditional credential systems, Delta uses ECDSA threshold signatures to authenticate users and sign transactions — eliminating the need for passwords, private keys, and seed phrases entirely.

This approach is summarized in Delta's **3-No Verification** philosophy:

- No private key
- No Mnemonic words
- No password

By removing these attack surfaces, Delta significantly reduces the risk of phishing, credential theft, and asset loss for end users.

### Integration Paths

There are two ways to build on Delta, depending on how your application is deployed:

**Mini App** — A Mini App runs natively inside the Delta mobile app as an embedded WebView. The Delta app injects the `window.delta` Bridge SDK directly into the WebView context, giving your app immediate access to authentication, wallet operations, UI primitives, and other platform features without requiring any separate authentication infrastructure.

**Standalone App** — A Standalone App is an independent web or mobile application that lives outside the Delta mobile app. It integrates Delta's identity and wallet system through two mechanisms: Deep Links (`delta://`) that hand off flows (such as login or top-up) to the Delta app, and direct canister calls on ICP that let your backend interact with Delta's on-chain infrastructure for verification, balance management, and transfers.

Choose the **Mini App** path if you want your app distributed through the Delta DApp Center and tightly embedded in the Delta UX. Choose the **Standalone App** path if you have an existing app or need more deployment flexibility.

## 2. Developer Console

### 2.1 Become a Developer

Identity registration and verification process for gaining access to the Delta Developer Console.

**Step 1: Access Developer Center**

Open the Delta mobile app, navigate to the Menu/Profile section, and tap the **Developer Center** card.

**Step 2: Submit Team Information**

Click **Become Developer** and fill in the team registration form with the following fields:

- **Team Name**
- **Email Address**
- **GitHub Page URL**
- **Website URL**
- Other Information _(optional)_

**Step 3: GitHub Verification**

Create a file named `delta.did` in the root of a public GitHub repository. The file content should be the token string provided by the Delta Developer Center. For example:

```text
JB38MV5U2GC87
```

Your file should be accessible at a URL like:

[http://github.com/delta-kim/document/blob/main/delta.did](http://github.com/delta-kim/document/blob/main/delta.did)

Once uploaded, paste the **Raw content URL** of the file into the verification input and click **Submit**.

> **Note:** Registrations are reviewed by the Delta team. Once approved, you can start creating DApps.

### 2.2 DApp Management

#### Creating a DApp

Once approved as a developer, you can create a new DApp from the Developer Console. Fill in the following fields:

- **App Name** — max 16 characters
- **Introduction** — max 256 characters
- **App Type** — choose one of:
  - **Mini** — runs natively inside the Delta app as an embedded WebView
  - **Standalone** — an independent web or mobile application

  > ⚠️ **App Type cannot be changed after creation.**

- **Categories** — select up to 3 categories (e.g., DEX, DeFi, NFT)

After creation, your DApp will be listed in the **DApp Center / DApp Square**.

#### Status Lifecycle

A DApp progresses through the following statuses:

| Status | Description |
| --- | --- |
| `InDevelopment` | The DApp is under active development. It is not publicly visible. |
| `InPublicBeta` | The DApp has been submitted for public testing. Users can access it in beta. |
| `Released` | The DApp is fully released and visible to all users in the DApp Center. |

The progression flows in one direction: `InDevelopment` → `InPublicBeta` → `Released`.

#### Release Updates

How you publish updates depends on your App Type:

**Mini App**

Specify a version number and upload a program package in `.zip` or `.tar.gz` format. The package must contain a `.version` file at its root with the version number, for example:

```text
0.01
```

**Standalone App**

Provide the following store and download URLs:

- Android Play Store URL
- Android APK Download URL
- iOS App Store URL

#### Developer Tools

The Developer Console provides **Run** and **Debug** modes to help you test your DApp before release.

> 💡 **Pro tip:** Always use **Debug** mode to identify potential bridge API integration issues before transitioning your app to `InPublicBeta`.

## 3. Mini App SDK

The Bridge SDK is available as `window.delta` — a JavaScript object injected by the Delta app into the Mini App's WebView. Always check for its existence before calling any method:

```javascript
if (window.delta) {
  // Safe to call SDK methods
}
```

### authByIdentToken

Authenticate the user and obtain an identity token. Returns `{ accCanisterId, dAppIdentToken }` or `null`.

```javascript
let res = await window.delta.authByIdentToken();
if (res == null) return null;
localStorage.setItem("identToken", JSON.stringify(res));
return {
    accCanisterId: res.accCanisterId,
    dAppIdentToken: res.dAppIdentToken
};
```

### getDAppAcctInfo

Get the user's in-app account info (balance and UID).

```javascript
let res = await window.delta.getDAppAcctInfo();
// Returns: { balance: number, uid: number }
```

### languageCode

Get the user's preferred language code.

```javascript
let code = await window.delta.languageCode();
// Returns: string, e.g. "en", "zh", "ja"
```

### toast

Display a native toast notification.

```javascript
window.delta.toast("Hello!");
```

### showAlert

Display a native alert dialog.

```javascript
await window.delta.showAlert("Operation Successful", "Result");
```

### showConfirm

Display a native confirmation dialog. Returns `true` if confirmed.

```javascript
let confirmed = await window.delta.showConfirm("Authorize?", "Confirm");
```

### showQRcode

Display a QR code overlay. `style` is optional (e.g., `"dots"`).

```javascript
window.delta.showQRcode("https://example.com", "dots");
```

### scanQR

Open the device camera to scan a QR code. Returns the scanned string.

```javascript
let qrResult = await window.delta.scanQR();
```

### openUrl

Open an external URL.

```javascript
window.delta.openUrl("https://delta.kim");
```

### walletPayment

Execute a multi-chain payment through the Delta wallet. Returns `{ status, txIndex }`.

```javascript
// walletPayment(coinCode, toAddress, amount, memo)
let result = await window.delta.walletPayment("USDT", "4iX5R3WzHrhZKk52M", 0.1, "Test");
// Returns: { status: "success", txIndex: 999 }
```

### listAvatarNickname

Get avatar and nickname info for a list of DIDs. Returns an array of `{ did, nickname, avatar }`.

```javascript
let users = await window.delta.listAvatarNickname(["did:123", "did:456"]);
// Returns: [{ did: string, nickname: string, avatar: string }]
```

### listTransaction

Retrieve transaction history.

```javascript
let txs = await window.delta.listTransaction("USDT", null, 0, 10);
```

### pickImage

Open the device image picker. Returns a base64-encoded image string.

```javascript
let b64Image = await window.delta.pickImage();
// Returns: base64-encoded image string, e.g. "data:image/png;base64,..."
```

### showAdPlusReward

Show a rewarded Delta ad to monetize your dApp. When a user completes an ad, your dApp earns USCT points. USCT points are convertible to USDT every month, and the converted USDT can be claimed and withdrawn through the USCT settlement page.

Set `window.delta.adPlusListener` before calling `showAdPlusReward`. In addition to the usual lifecycle callbacks, the listener receives `onReward(amount)` when the user completes the ad.

```javascript
// Listener includes an additional onReward callback
window.delta.adPlusListener = {
  onShow() {
    console.log("Reward ad shown");
  },
  onError(errorCode, errorMessage) {
    console.log("Reward ad error:", errorCode, errorMessage);
  },
  onClick() {
    console.log("Reward ad clicked");
  },
  onClose() {
    console.log("Reward ad closed");
  },
  onReward(amount) {
    console.log("Reward received:", amount);
  }
};

// Show a rewarded ad
window.delta.showAdPlusReward(dappId);
```

### translateText

Translate text. Returns the translated string.

```javascript
let translation = await window.delta.translateText("Hello", "zh");
```

### Ready Check

Always verify `window.delta` exists before calling any method:

```javascript
if (window.delta) {
    let bool = await window.delta.showConfirm("Authorize?", "Confirm");
}
```

## 4. Standalone App Integration

### 4.1 Authentication Flow

The authentication flow is the login mechanism for Standalone Apps. It lets users authenticate with your app via the Delta mobile app — no password required. The flow creates a temporary session, hands off to the Delta app via a deep link, and then polls for the resulting Identity Token.

**Step 1: Obtain Session ID**

Create an auth session by calling `createSubAppAuthSession2` on the DApp Center canister. You'll need your app's canister ID, app ID, and access token from the Developer Center.

```javascript
const cappCenterCanisterId = "o4idh-taaaa-aaaam-adthq-cai";
const appId = 1;
const DappCenter = createActor(cappCenterCanisterId, DappCenterFactory, ic_options);
let accessToken = "XXXXX"; // From Developer Center
let loginSessionId = await DappCenter.createSubAppAuthSession2("Web Browser", appId, accessToken);
```

**Step 2: Launch Delta App**

Render a deep link that opens the Delta app and prompts the user to authorize the session.

```html
<a href="delta://authorize/${loginSessionId}">Sign in with Delta App</a>
```

**Step 3: Poll for Authorization**

Once the user approves in the Delta app, the Identity Token becomes available. Poll `querySubAppAuthByApp` every 5 seconds until it arrives, then store it locally.

```javascript
const pollhandle = setInterval(async () => {
  let identityTokenOpt = await DappCenter.querySubAppAuthByApp(loginSessionId);
  if(identityTokenOpt.length > 0){
    clearInterval(pollhandle);
    localStorage.setItem("identityTokenObj", JSON.stringify(identityTokenOpt[0]));
  }
}, 5000);
```

### 4.2 DApp Top-up

Allow users to fund their in-app balance directly from their Delta wallet via deep links.

**Backend: Generate a Listen Token (Motoko)**

```motoko
public shared func createTopupListenToken(coinCode : T.CoinCode, amount : Nat, appIdentityToken : T.AppIdentityTokenArgs) : async Text {
    let (account, identityToken) = buildAcctClient(appIdentityToken);
    let (uid, canisterId) = await account._getLedgersCanisterId(coinCode, identityToken, appId);
    let now = Time.now();
    let topupToken = generateToken(uid, 12);
    TopuplistenMap.put(topupToken, (canisterId, coinCode, identityToken.did, now));
    return topupToken;
};

document.getElementById('topup-btn').onclick = async () => {
  let listenToken = await LuckyBit.createTopupListenToken("USDT", 10000, identityToken);
  window.location.href = `delta://dapptopup/?dappId=18&coinCode=USDT&amount=100&listenToken=${listenToken}`;
};
```

**Frontend: Trigger the Deep Link**

```html
<a href="delta://dapptopup/?dappId={dappId}&coinCode={coinCode}&amount={amount}&listenToken={listenToken}">
  Top-up with Delta App
</a>
```

**Backend: Confirm Top-up Receipt (Motoko)**

Once the user returns to your app, call your backend to verify the transaction via the Delta Ledger:

```motoko
public shared func confirmWalletTopup(topupToken : Text, appIdentityToken : T.AppIdentityTokenArgs) : async L.Acct {
    switch (TopuplistenMap.get(topupToken)) {
        case (?(canisterId, coinCode, did, _)) {
            if (topupTokenLock == topupToken) throw Error.reject("In progress, please wait!");
            topupTokenLock := topupToken;
            let Actor : LedgersActor = actor (canisterId);
            let ?(index, amount) = (await Actor.findTopupDapp(appId, topupToken)) else throw Error.reject("No topup found");
            topupTokenLock := "";
            TopuplistenMap.delete(topupToken);
            // ... apply balance ...
            return acct;
        };
        case (null) throw Error.reject("Invalid token");
    };
};
```

### 4.3 User Withdrawal

Transfer funds from your canister back to the user's Delta wallet.

```motoko
public shared func withdrawToDeltaWallet(coinCode : T.CoinCode, amount : Nat, appIdentityToken : T.AppIdentityTokenArgs) : async Bool {
    let (account, identityToken) = buildAcctClient(appIdentityToken);
    let (txIndex, _acct_balance) = await account.dappWithdraw(coinCode, amount, "", identityToken, appId, dappAccessToken);
    return true;
};
```

## 5. Inter-canister Calls (Motoko)

This section covers calling Delta canisters directly from within your own Motoko canister, enabling on-chain identity verification and balance management.

### 5.1 Building the Account Client (buildAcctClient)

The `buildAcctClient` helper constructs an actor reference to the Delta Account Canister from the `accCanisterId` provided in the identity token. Use it as the foundation for all inter-canister calls.

```motoko
func buildAcctClient(appIdentityToken : T.AppIdentityTokenArgs) : (acct : T.AccountActor, identityToken : T.IdentityToken) {
    let acct : T.AccountActor = actor (appIdentityToken.accCanisterId);
    return (acct, appIdentityToken.dAppIdentToken);
};
```

### 5.2 Verifying Auth On-chain (initAcct)

The `initAcct` pattern shows how to call `account.getDAppAcctInfo` to retrieve a user's on-chain identity from Delta, then use the result to safely create a local account record — guarding against duplicates with a switch expression.

```motoko
public shared func initAcct(appIdentityToken : T.AppIdentityTokenArgs) : async Bool {
    let (account, identityToken) = buildAcctClient(appIdentityToken);
    let authInfo : T.DAppAcctInfo = await account.getDAppAcctInfo(identityToken, appId);
    switch (Accts.getOpt(authInfo.uid)) {
        case (?_value) throw Error.reject("already exists");
        // ... success logic
    };
};
```

## 6. Technical Reference

This section provides the complete Candid type definitions and canister interfaces for Delta's on-chain infrastructure.

### 6.1 Common Types

Shared data structures used across all Delta canisters.

```candid
type DID = text;
type Uid = nat;
type AppId = nat;
type CoinCode = text; // Examples: "DTC", "USDT", "ICP"
type CanisterId = text;
type Timestamp = nat;
```

### 6.2 Account Canister

**Canister ID**: `mpxah-3yaaa-aaaam-adtja-cai`  
[View on ICP Dashboard](https://dashboard.internetcomputer.org/canister/mpxah-3yaaa-aaaam-adtja-cai)

The core identity provider and wallet router.

```candid
type IdentityToken = record { did: DID; token: Token; };
type AppIdentityToken = record {
  accCanisterId: CanisterId;
  dAppIdentToken: IdentityToken;
  expiration: nat;
};

service : {
  getDAppAcctInfo: (identityToken: IdentityToken, appId: AppId) -> (DAppAcctInfo) query;
  createDappToken: (appId: AppId, identityToken: IdentityToken) -> (AppIdentityToken);
  dappWithdraw: (coinCode: CoinCode, amount: nat, memo: text, identityToken: IdentityToken, appId: AppId, accessToken: text) -> (txIndex: nat, balance: nat);
  _getLedgersCanisterId: (coinCode: CoinCode, identityToken: IdentityToken, appId: AppId) -> (Uid, CanisterId) query;
}
```

### 6.3 DApp Center Canister

**Canister ID**: `o4idh-taaaa-aaaam-adthq-cai`  
[View on ICP Dashboard](https://dashboard.internetcomputer.org/canister/o4idh-taaaa-aaaam-adthq-cai)

Discovery hub and authentication session manager.

```candid
type SessionId = text;
type DAppType = variant {
  mini: text;
  standaloneApp: record { android_apk: text; ios_store: text; };
  web: text;
};

service : {
  createSubAppAuthSession2: (deviceDesc: text, appId: AppId, accessToken: text) -> (SessionId);
  querySubAppAuthByApp: (sessionId: SessionId) -> (opt AppIdentityToken) query;
}
```

### 6.4 Ledger Canisters

Ledger canisters handle the actual token transactions. The specific canister ID for a given coin is resolved dynamically by calling `_getLedgersCanisterId` on the Account Canister.

```candid
service : {
  findTopupDapp: (appId: AppId, topupToken: text) -> (opt record { txIndex: nat; amount: nat }) query;
}
```
