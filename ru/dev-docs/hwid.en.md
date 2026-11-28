# HWID (Hardware ID)

A device hardware identifier used to bind subscriptions to specific devices and to track active connections.

## Format

The HWID is an uppercase string in UUID format (`8-4-4-4-12`). The client uses the first 32 characters of a SHA-256 hex digest. The input identifier depends on the platform. All platforms use the same 36-character format, for example `270DD26E-160D-4257-B8AC-654800E12F24`.

## Generation per platform

### Android

**Components** (joined with `|`):

| Component | Source |
|---|---|
| Android ID | `Settings.Secure.ANDROID_ID` |
| Manufacturer | `Build.MANUFACTURER` |
| Model | `Build.MODEL` |
| Brand | `Build.BRAND` |
| Device | `Build.DEVICE` |
| Product | `Build.PRODUCT` |
| Board | `Build.BOARD` |
| Hardware | `Build.HARDWARE` |

**Algorithm:**
```
deviceId = SHA256("androidId|manufacturer|model|brand|device|product|board|hardware")
hwid = hashToUuid(SHA256("incy_hwid_" + deviceId))   // hex → UUID 8-4-4-4-12
```

If `ANDROID_ID` is missing or unusable, the app generates a random `deviceId` for that installation and derives the HWID from it. Clearing app data or reinstalling can change that HWID.

**Storage:** `deviceId` and HWID in EncryptedSharedPreferences.

### Desktop (Linux)

**Components** (joined with `|`):

| Component | Source |
|---|---|
| Machine ID | `/etc/machine-id` |
| Hostname | `HOSTNAME` or the contents of `/etc/hostname` |
| OS | `System.getProperty("os.name")` |
| Architecture | `System.getProperty("os.arch")` |
| User | `System.getProperty("user.name")` |

### Desktop (Windows)

**Components** (joined with `|`):

| Component | Source |
|---|---|
| Machine GUID | `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid` |
| Hostname | `COMPUTERNAME` |
| OS | `System.getProperty("os.name")` |
| Architecture | `System.getProperty("os.arch")` |
| User | `System.getProperty("user.name")` |

**Algorithm (Linux/Windows):**
```
deviceId = SHA256("machineId|hostname|os|arch|user")
hwid = hashToUuid(SHA256("incy_hwid_" + deviceId))   // hex → UUID 8-4-4-4-12
```

**Result:** UUID (36 characters, uppercase)
**Storage:** the source ID in `{configDir}/device_id` and the resulting HWID in `{configDir}/hwid`.

### iOS

**Components:**

| Component | Source |
|---|---|
| Vendor ID | `UIDevice.current.identifierForVendor` |
| Device name | Device model |

**Algorithm:**
```
raw = "incy_hwid_{vendorID}-{deviceName}"
hwid = hashToUuid(SHA256(raw))   // hex → UUID 8-4-4-4-12
```

**Result:** UUID (36 characters, uppercase)

On iOS and tvOS, a random UUID is used as input when the vendor ID is unavailable. The app saves the resulting HWID in Keychain and uses it while the stored value is available.

> The format is the same on all platforms — a UUID from a SHA-256 hash. `shortHWID` (the first 8 characters) is used only for display.

## Usage

### HTTP request headers

When HWID sending is enabled, the app adds headers to subscription requests:

```http
x-hwid: <hwid>
x-device-os: <platform>
x-ver-os: <os_version>
x-device-model: <model>
```

### Premium API — device limit check

When requesting the provider configuration, the client passes the HWID hash:

```http
GET /api/subscription/config?h=<domainHash>&hwid=<sha256(hwid)>
```

The server checks the `hwidHash` and domain hash pair and considers the provider's total device count when applying the [device limit](premium-api.md#device-limits).

### The `hwidHash` field in registration

During device registration, in addition to the raw `hwid`, the server stores `hwidHash = SHA256(hwid)`. This makes it possible to find a device by its hash without knowing the original identifier.

### Forced sending

The provider can enable forced HWID sending via the Premium API:

```json
{
    "settings": {
        "alwaysHwidEnable": true
    }
}
```

In this case the user cannot disable HWID sending for this subscription.

## Short HWID

The first 8 characters of the HWID are used for display in the UI.
