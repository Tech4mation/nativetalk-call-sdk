# SIP Device API Documentation

Complete API reference for managing SIP devices (VoIP credentials) for users in your Nativetalk CRM. Includes endpoint specifications, request/response examples, and testing instructions.

## Prerequisites

1. **Base URL**: `https://{company-subdomain}.nativetalkcrm.com` (example: `https://tech4mation.nativetalkcrm.com`)
2. **API Key**: Available in your Nativetalk CRM portal under Settings → Developer Settings → API Keys
3. **User ID**: ID of the user you want to assign a SIP device to

## Authentication

All requests require the `X-API-Key` header:

```
X-API-Key: your-api-key-here
```

Obtain your API key from your Nativetalk CRM portal: Settings → Developer Settings → API Keys.

---

## Understanding SIP Devices

When you create a SIP device, the API provisions it on the VoIP infrastructure and returns credentials for making calls. Here's what each key field means:

- **`device_id`** — Unique identifier for the device (e.g., "593"). This is assigned by the VoIP infrastructure when the device is created. Use this to reference the device in API calls (e.g., `/api/sip/devices/593/`).

- **`username`** — Numeric SIP username for authentication (e.g., "2611655010"). This is the username you'd enter in a VoIP softphone or device to authenticate. Automatically generated from the user ID or external user ID.

- **`password`** — SIP authentication password. Either auto-generated (secure random string) or provided during device creation.

- **`sip_uri`** — Complete SIP URI for making/receiving calls: `sip:{username}@{sip_domain}`. Use this to dial or be dialed.

- **`sip_domain`** — Company-specific SIP domain (e.g., "nativetalkdemo33.nativetalk.io"). This is where the SIP server is located.

- **`caller_number`** — The DID (Direct Inward Dial) number associated with the company. Used as the caller ID for outbound calls.

**Example workflow:**
```
VoIP Client Connection:
  Server: sip_domain (e.g., nativetalkdemo33.nativetalk.io)
  Username: username (e.g., 2611655010)
  Password: password (e.g., SecureP@ss123)
  
Make a call:
  Dial to: sip_uri (e.g., sip:2611655010@nativetalkdemo33.nativetalk.io)
```

---

## Understanding Teams

By default, any of your SIP devices can call any other. If your app needs
limits, group your devices into **teams** and choose who may call whom.

Take an estate app. Each estate is a team. The gatehouse is the team's
**supervisor**, and the residents are its **members**. Residents should reach
their own gatehouse, the gatehouse should reach its residents, and residents
should not call each other or anyone in another estate.

The setting that decides this is the **team calling mode**
([section 18](#18-choose-who-may-call-whom)). There is one for your whole
company:

| Mode | Who may call whom |
|------|-------------------|
| `off` *(default)* | Any device may call any other. Teams change nothing. |
| `team` | Two devices may call each other only if they share a team. |
| `supervisor` | Only within a team, and one side must be a supervisor of that team. Members cannot call each other. |

Things to know before you switch it on:

- **A device in no team can call no other device, and none can call it.** Put
  every device in a team first, then change the mode. Listing your devices
  ([section 1](#1-list-sip-devices)) shows `"teams": []` for any you have
  missed.
- A team can have several supervisors (an estate with two gates) and any
  number of members. A device can be in more than one team. That is up to you.
- Supervisors of two different teams are not in a team together, so they
  cannot call each other unless you also put them in a shared team.
- Only calls from one SIP device to another are checked. Calls to and from
  phone numbers are not affected.
- The phone system checks every call, so no app can get round the rule.
  Changes apply from the next call.
- When you delete a SIP device, it leaves every team it was in.

A call that is not allowed fails at once. The SDK reports it like any failed
call: the call state goes to `Error`, and then the call ends. Your app should
not offer a call it knows is not allowed, for example by showing a resident
only their own gatehouse.

**Example: setting up one estate**
```
1. POST /api/sip/teams/                {"name": "Lekki Gardens",
                                        "supervisor_device_ids": ["593"],
                                        "member_device_ids": ["601", "602"]}
2. POST /api/sip/teams/{id}/members/   {"device_id": "603"}   (a new resident)
3. PUT  /api/sip/team-calling/         {"mode": "supervisor"} (once, when every
                                                               estate is set up)
```

---

## Endpoints

### 1. List SIP Devices

**Endpoint**: `GET /api/sip/devices/`

**Description**: Retrieve all SIP devices for your company.

**Headers**:
```
X-API-Key: your-api-key-here
```

**Query Parameters** (optional):
- `status` — Filter by status: `active` or `inactive`
- `search` — Search by user ID or display name
- `limit` — Results per page (default: 50, max: 500)
- `offset` — Pagination offset (default: 0)

**Example Requests**:

```
GET /api/sip/devices/
GET /api/sip/devices/?status=active
GET /api/sip/devices/?search=facilitybills
GET /api/sip/devices/?limit=10&offset=0
```

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "count": 2,
    "limit": 50,
    "offset": 0,
    "devices": [
      {
        "device_id": "593",
        "user_id": null,
        "external_user_id": "fb_emp_12346",
        "username": "2611655010",
        "display_name": "John Doe",
        "status": "active",
        "sip_uri": "sip:2611655010@nativetalkdemo33.nativetalk.io",
        "sip_domain": "nativetalkdemo33.nativetalk.io",
        "created_at": "2026-06-25T10:30:00Z",
        "teams": [
          { "id": "cm4x9k2p70001qz8l5r3v6t2a", "name": "Lekki Gardens", "role": "member" }
        ]
      },
      {
        "device_id": "594",
        "user_id": 124,
        "external_user_id": null,
        "username": "124",
        "display_name": "Jane Smith",
        "status": "inactive",
        "sip_uri": "sip:124@nativetalkdemo33.nativetalk.io",
        "sip_domain": "nativetalkdemo33.nativetalk.io",
        "created_at": "2026-06-25T11:00:00Z",
        "teams": []
      }
    ]
  }
}
```

**`teams`** — The teams this device is in (see
[Understanding Teams](#understanding-teams)). Each entry has the team's `id`,
its `name`, and the device's `role` in it: `member` or `supervisor`. A device
can be in more than one team.

- `[]` means the device is in no team. Once team calling is on, a device in no
  team cannot call, or be called by, any other device, so this is how to find
  the ones you have not added yet.
- `null` means we could not check this time. The devices are still listed;
  ask again shortly for their teams.

---

### 2. Create SIP Device

**Endpoint**: `POST /api/sip/devices/`

**Description**: Create a new SIP device for a user. Device includes auto-generated credentials.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** (two options):

*Option A — CRM User*:
```json
{
  "user_id": 123,
  "display_name": "John Doe Office Phone",
  "password": "optional-password-or-auto-generate",
  "status": "active"
}
```

*Option B — External System User*:
```json
{
  "external_user_id": "fb_emp_12345",
  "display_name": "John Doe Office Phone",
  "password": "optional-password-or-auto-generate",
  "status": "active"
}
```

**Field Details**:
- `user_id` *(optional, integer)* — ID of a CRM user to assign the device to. Either `user_id` or `external_user_id` must be provided.
- `external_user_id` *(optional, string)* — External system user identifier from your own application. Use this if the user doesn't exist in the CRM. Can be any string value (e.g., employee ID, email, UUID, username, or custom reference). Either `user_id` or `external_user_id` must be provided.
- `display_name` *(optional, string)* — Friendly name for the device; defaults to user's full name (if using `user_id`) or external user ID (if using `external_user_id`)
- `password` *(optional, string)* — Custom SIP password (min 8 chars); if omitted, a secure password is auto-generated
- `status` *(optional, string)* — Device status: `active` (default) or `inactive`

**Note on `external_user_id`:**
The `external_user_id` field accepts any string identifier from your system. The API will automatically generate a numeric SIP username from this identifier. Examples:
- Database user ID: `"emp_12345"` or `"12345"`
- Email address: `"john.smith@company.com"`
- Username: `"jsmith"`
- UUID: `"550e8400-e29b-41d4-a716-446655440000"`
- Custom reference: `"DEPT-2026-001"`

Choose whichever identifier uniquely identifies the user in your system. The API stores the external_user_id as-is for device ownership tracking and provisions the device with an auto-generated numeric SIP username.

**Example Request (CRM User)**:
```json
{
  "user_id": 123,
  "display_name": "John Doe Office Phone"
}
```

**Example Request (External User)**:
```json
{
  "external_user_id": "fb_emp_12345",
  "display_name": "John Doe Office Phone"
}
```

**Example Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "device_id": "593",
    "user_id": null,
    "external_user_id": "fb_emp_12346",
    "username": "2611655010",
    "password": "SecureP@ss123",
    "display_name": "John Doe Office Phone",
    "status": "active",
    "sip_uri": "sip:2611655010@nativetalkdemo33.nativetalk.io",
    "sip_domain": "nativetalkdemo33.nativetalk.io",
    "caller_number": "+1234567890",
    "created_at": "2026-06-25T10:30:00Z",
    "updated_at": "2026-06-25T10:30:00Z"
  }
}
```

**Understanding the response fields:**
- **`device_id`** — Unique SIP device ID (used to identify the device). Automatically assigned when the device is created.
- **`username`** — Numeric SIP username for authentication (e.g., "2611655010"). Automatically generated from the user ID or external user ID.
- **`password`** — SIP password for authentication. Either auto-generated (secure random) or provided during creation.
- **`sip_uri`** — Complete SIP URI for making/receiving calls: `sip:{username}@{sip_domain}`
- **`sip_domain`** — Company's unique SIP domain (e.g., "nativetalkdemo33.nativetalk.io"). Retrieved from company configuration.
- **`caller_number`** — The company's assigned DID (Direct Inward Dial) number. Used as caller ID for outbound calls.

**Device provisioning:**
- The SIP device is automatically provisioned on the VoIP infrastructure during this API call
- If provisioning fails, the device creation returns a 500 error
- Both CRM users and external system users are supported

**Error Responses**:

*409 Conflict* — Device already exists for this user:
```json
{
  "success": false,
  "error": "A device for this user already exists",
  "code": "USER_ID_EXISTS",
  "details": {
    "existing_device_id": "sip_123"
  }
}
```

*404 Not Found* — CRM user not found (only when using `user_id`):
```json
{
  "success": false,
  "error": "User not found",
  "code": "NOT_FOUND"
}
```

*400 Bad Request* — Neither `user_id` nor `external_user_id` provided:
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "non_field_errors": ["Either user_id or external_user_id must be provided"]
  }
}
```

*400 Bad Request* — Password too short:
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "password": ["Password must be at least 8 characters"]
  }
}
```

*400 Bad Request* — Company PBX not configured:
```json
{
  "success": false,
  "error": "Company PBX not configured",
  "code": "PBX_NOT_CONFIGURED"
}
```

*400 Bad Request* — No DID assigned to company:
```json
{
  "success": false,
  "error": "No DID number assigned to company",
  "code": "NO_DID_ASSIGNED"
}
```

*500 Internal Server Error* — PBX provisioning failed:
```json
{
  "success": false,
  "error": "Failed to create device on PBX",
  "code": "PBX_ERROR"
}
```

---

### 3. Get SIP Device

**Endpoint**: `GET /api/sip/devices/{device_id}/`

**Description**: Retrieve details for a specific SIP device.

**Headers**:
```
X-API-Key: your-api-key-here
```

**Path Parameters**:
- `device_id` — The device ID to retrieve

**Example Request**:
```
GET /api/sip/devices/593/
```

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "device_id": "593",
    "user_id": null,
    "external_user_id": "fb_emp_12346",
    "username": "2611655010",
    "password": "SecureP@ss123",
    "display_name": "John Doe Office Phone",
    "status": "active",
    "sip_uri": "sip:2611655010@nativetalkdemo33.nativetalk.io",
    "sip_domain": "nativetalkdemo33.nativetalk.io",
    "caller_number": "+1234567890",
    "created_at": "2026-06-25T10:30:00Z",
    "updated_at": "2026-06-25T10:30:00Z",
    "teams": [
      { "id": "cm4x9k2p70001qz8l5r3v6t2a", "name": "Lekki Gardens", "role": "member" }
    ]
  }
}
```

`teams` works the same as in [section 1](#1-list-sip-devices): `[]` for no
team, `null` if we could not check this time. The replies to creating and
updating a device do not include it.

**Error Response** (404 Not Found):
```json
{
  "success": false,
  "error": "Not found."
}
```

---

### 4. Update SIP Device

**Endpoint**: `PATCH /api/sip/devices/{device_id}/`

**Description**: Update device metadata (display name or status). To change the password, use the [Reset Password endpoint](#6-reset-sip-device-password) instead.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** (partial update):
```json
{
  "display_name": "John's Mobile Phone",
  "status": "inactive"
}
```

**Updatable Fields**:
- `display_name` — Friendly name for the device
- `status` — Device status: `active` or `inactive` (activate/deactivate the device)

**Note:** Password changes must be handled via the [Reset Password endpoint](#6-reset-sip-device-password) for security reasons. This keeps authentication changes separate and auditable.

**Example Request**:
```json
{
  "display_name": "John's Mobile Phone"
}
```

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "device_id": "593",
    "user_id": 123,
    "external_user_id": null,
    "username": "123",
    "password": "Th!sIsGenerated",
    "display_name": "John's Mobile Phone",
    "status": "active",
    "sip_uri": "sip:123@nativetalkdemo33.nativetalk.io",
    "sip_domain": "nativetalkdemo33.nativetalk.io",
    "caller_number": "+1234567890",
    "created_at": "2026-06-25T10:30:00Z",
    "updated_at": "2026-06-25T10:31:00Z"
  }
}
```

---

### 5. Delete SIP Device

**Endpoint**: `DELETE /api/sip/devices/{device_id}/`

**Description**: Permanently delete a SIP device.

**Headers**:
```
X-API-Key: your-api-key-here
```

**Example Request**:
```
DELETE /api/sip/devices/593/
```

**Example Response** (204 No Content):
```
[Empty body, just status code 204]
```

**Error Response** (404 Not Found):
```json
{
  "success": false,
  "error": "Not found."
}
```

---

### 6. Reset SIP Device Password

**Endpoint**: `POST /api/sip/devices/{device_id}/reset-password/`

**Description**: Reset the SIP device password (auto-generate or provide custom).

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** (one of):

*Option A — Auto-generate*:
```json
{
  "generate": true
}
```

*Option B — Provide custom password*:
```json
{
  "password": "MyNewPassword123!"
}
```

**Field Details**:
- `generate` *(optional, boolean)* — If true, auto-generate a secure password
- `password` *(optional, string)* — Custom password (min 8 chars). Either this or `generate` must be provided.

**Example Request** (auto-generate):
```json
{
  "generate": true
}
```

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "device_id": "sip_123",
    "password": "NewGeneratedPassword123",
    "updated_at": "2026-06-25T10:35:00Z",
    "message": "Password updated successfully"
  }
}
```

**Error Responses**:

*400 Bad Request* — No password or generate flag:
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "non_field_errors": ["Provide either 'password' or set 'generate' to true"]
  }
}
```

*400 Bad Request* — Password too short:
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "password": ["Password must be at least 8 characters"]
  }
}
```

---

### 7. Register a Phone for Call Wake-ups

**Endpoint**: `POST /api/sip/devices/{device_id}/push-token/`

**Description**: Tell us which phone to wake when a call comes in for this SIP
device.

A phone that is asleep, or an app that has been swiped away, has no open SIP
connection, so a call cannot reach it directly. We wake the app with a push
first, and then offer the call. To do that we need the phone's push token. Your
app gets the token from iOS or Android, sends it to your backend, and your
backend sends it here, for the SIP device that person signs in with.

Call it every time the app starts, and whenever the operating system issues a
new token. It is safe to repeat. We keep one phone per SIP device per platform,
so a new token replaces the old one.

Before an iPhone can be woken, your app's push key has to be uploaded too. See
[section 9](#9-upload-your-apple-push-key) and
[VoIP Push Setup](voip-push-setup.md).

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body**:
```json
{
  "token": "4f1c2e8a9b...",
  "platform": "ios",
  "environment": "sandbox"
}
```

**Field Details**:
- `token` *(required, string)* — The push token. On iOS this is the PushKit
  VoIP token as a hex string. On Android it is the Firebase token.
- `platform` *(optional, string)* — `ios` or `android`. Defaults to `ios`.
- `provider` *(optional, string)* — `apns` or `fcm`. Worked out from
  `platform`, so you only need to send one of the two.
- `bundle_id` *(optional, string)* — Leave it out. We push to the app named on
  the push key you uploaded. Send it only if that key covers more than one of
  your apps, and then it must be the real bundle ID of the app on this phone.
  `bundleId` is also accepted.
- `environment` *(optional, string)* — `sandbox` for a build signed with a
  development profile, which includes anything run from Xcode. `production` for
  TestFlight and the App Store. Defaults to `production`, so send it for every
  development build. Ignored on Android.

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "registered": true,
    "device_id": "593",
    "platform": "ios",
    "provider": "apns",
    "environment": "sandbox"
  }
}
```

If your company's calls do not use push wake-ups, the request still succeeds,
with `"registered": false` and a message saying so. Nothing needs fixing on
your side.

**Error Responses**:

*400 Bad Request* — No token, or a platform and provider that do not match,
such as `ios` with `fcm`. An iPhone token sent through Firebase never arrives.
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "token": ["This field is required."]
  }
}
```

*404 Not Found* — `NO_DEVICE`: the SIP device exists in your account but is not
on the phone system, so no call will ever be offered to it. Contact us.

---

### 8. Stop Waking a Phone

**Endpoint**: `DELETE /api/sip/devices/{device_id}/push-token/`

**Description**: Stop waking a phone for calls. Call it when the person signs
out of your app, so their phone does not keep ringing for someone else's calls.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body**:
```json
{
  "token": "4f1c2e8a9b..."
}
```

If your HTTP client cannot send a body with `DELETE`, send the token in the
query instead: `DELETE /api/sip/devices/{device_id}/push-token/?token=4f1c2e8a9b...`

**Response**: `204 No Content`. A token we never had also returns `204`, since
it is already in the state you asked for.

*400 Bad Request* — No token was sent.

---

### 9. Upload Your Apple Push Key

**Endpoint**: `PUT /api/sip/push-credentials/apns/`

**Description**: Give us the Apple push key for your app, so we can wake your
iPhones for calls. Only needed if your app is published from your own Apple
account. How to make the key is in [VoIP Push Setup](voip-push-setup.md).

We check the key with Apple before we reply. Upload once per environment: a
Sandbox key while you integrate, and a Production key before you ship. Uploading
again for the same environment replaces the key that was there. `POST` works the
same as `PUT`. `ios` and `apple` work in place of `apns` in the path.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: multipart/form-data
```

**Request** (form fields):
```bash
curl -X PUT https://core.nativetalkcrm.com/api/sip/push-credentials/apns/ \
  -H "X-API-Key: your-api-key-here" \
  -F key_file=@AuthKey_ABC123DEFG.p8 \
  -F key_id=ABC123DEFG \
  -F team_id=TEAM123456 \
  -F bundle_id=com.yourcompany.yourapp \
  -F environment=sandbox
```

**Field Details**:
- `key_file` *(required, file)* — The `.p8` file from Apple, unchanged. You can
  send its text as `private_key` in a JSON body instead.
- `key_id` *(required, string)* — The 10-character Key ID shown next to the key
  on Apple's Keys page.
- `team_id` *(required, string)* — Your 10-character Team ID, from the
  Membership page of your Apple Developer account.
- `bundle_id` *(required, string)* — Your app's bundle ID, as Xcode shows it.
  If you send the VoIP topic (ending `.voip`), we take that ending off.
- `environment` *(required, string)* — `sandbox` or `production`: the Apple
  environment you picked when you made the key.

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "verified": true,
    "saved": true,
    "message": "Apple accepted this key. Your app's phones can now be woken for calls.",
    "credential": {
      "provider": "apns",
      "key_id": "ABC123DEFG",
      "team_id": "TEAM123456",
      "bundle_id": "com.yourcompany.yourapp",
      "topic": "com.yourcompany.yourapp.voip",
      "environment": "sandbox",
      "verified": true,
      "last_verified_at": "2026-10-16T09:12:00.000Z",
      "last_check": "accepted by Apple for topic com.yourcompany.yourapp.voip on sandbox",
      "updated_at": "2026-10-16T09:12:00.000Z"
    }
  }
}
```

The key itself is never in a reply, here or anywhere else.

**Error Responses**:

*422 Unprocessable Entity* — `NOT_ACCEPTED`: Apple refused the key. `error`
says what to fix. The key is saved, so you can see it on file, but it will not
wake phones until you upload a corrected one.
```json
{
  "success": false,
  "error": "Apple says this key does not go with this Key ID and Team ID. Check that key_id is the Key ID shown next to this key on Apple's Keys page, that team_id is your Team ID from the Membership page, and that the file is the one you downloaded for that key.",
  "code": "NOT_ACCEPTED",
  "data": {
    "verified": false,
    "saved": true,
    "credential": { "provider": "apns", "key_id": "ABC123DEFG", "verified": false }
  }
}
```

*502 Bad Gateway* — `NOT_CHECKED`: we could not get a clear answer from Apple.
The key is saved. Check it again in a few minutes
([section 12](#12-check-a-key-again)).

*400 Bad Request* — Nothing was saved. One of:
- `INVALID_INPUT`: a field is missing or not in the right form. `details`
  names it, for example a Team ID sent as the Key ID, or a `.p12` file sent
  instead of the `.p8`.
- `KEY_UNREADABLE`: the file is not a key we can read.
- `NOT_AVAILABLE`: your company's phone system does not support this. Contact
  us.

*404 Not Found* — `UNKNOWN_PROVIDER`: the path does not end in `apns` or
`fcm`.

*502 Bad Gateway* — `PHONE_SYSTEM_UNREACHABLE`: we could not reach the phone
system. Nothing was saved. Try again in a minute.

*503 Service Unavailable* — `NOT_READY`: key uploads are not switched on yet
on our side. Contact us.

---

### 10. Upload Your Firebase Service Account

**Endpoint**: `PUT /api/sip/push-credentials/fcm/`

**Description**: Give us the Firebase service account for your app, so we can
wake your Android phones after Android has put the app to sleep. `android` and
`firebase` work in place of `fcm` in the path.

**Request** (form fields):
```bash
curl -X PUT https://core.nativetalkcrm.com/api/sip/push-credentials/fcm/ \
  -H "X-API-Key: your-api-key-here" \
  -F service_account_file=@your-project-firebase-adminsdk.json
```

**Field Details**:
- `service_account_file` *(required, file)* — The JSON file from Firebase:
  Project settings, then Service accounts, then Generate new private key. You
  can send its contents as `service_account_json` in a JSON body instead.

There is no `environment`. One file covers every build.

**Responses**: the same as [section 9](#9-upload-your-apple-push-key), with
Google in place of Apple and `project_id` and `client_email` in place of the
Apple fields. Uploading `google-services.json` by mistake gets a `400` that
says it is the wrong file.

---

### 11. See Which Keys Are on File

**Endpoint**: `GET /api/sip/push-credentials/`

**Description**: What push keys your company has uploaded, and whether each one
last worked. It shows which key, never the key itself.

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "uses_own_keys": true,
    "credentials": [
      {
        "provider": "apns",
        "key_id": "ABC123DEFG",
        "team_id": "TEAM123456",
        "bundle_id": "com.yourcompany.yourapp",
        "topic": "com.yourcompany.yourapp.voip",
        "environment": "sandbox",
        "verified": true,
        "last_verified_at": "2026-10-16T09:12:00.000Z",
        "last_check": "accepted by Apple for topic com.yourcompany.yourapp.voip on sandbox",
        "updated_at": "2026-10-16T09:12:00.000Z"
      }
    ]
  }
}
```

`verified` is `true` only if the last check passed. An empty list means nothing
is uploaded, and your iPhones cannot be woken.

---

### 12. Check a Key Again

**Endpoint**: `POST /api/sip/push-credentials/{provider}/verify/`

**Description**: Ask Apple or Google again whether the key on file still works.
A key can stop working with nobody touching your app: revoked at Apple, or your
app taken off a key that is limited to certain apps. `{provider}` is `apns` or
`fcm`.

Every environment you have uploaded is checked.

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "verified": true,
    "checked": [
      {
        "environment": "sandbox",
        "verified": true,
        "message": "Apple accepted this key. Your app's phones can now be woken for calls.",
        "result": "accepted by Apple for topic com.yourcompany.yourapp.voip on sandbox"
      }
    ]
  }
}
```

If any environment fails, the reply is `422` with `NOT_ACCEPTED` (or `502`
with `NOT_CHECKED`), `error` says what to fix, and `checked` shows each one.
`404` with `NOTHING_ON_FILE` means there is no key to check yet.

---

### 13. Remove a Key

**Endpoint**: `DELETE /api/sip/push-credentials/{provider}/`

**Description**: Remove an uploaded key, for example when your app is
withdrawn. Until you upload a new one, calls cannot wake your phones.

Both Apple environments are removed unless you name one:
`DELETE /api/sip/push-credentials/apns/?environment=sandbox`

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "removed": 1,
    "environments": ["sandbox"],
    "message": "Removed. Until you upload a new key, calls cannot wake your app's phones."
  }
}
```

Removing a key that is not there also returns `200`, with `"removed": 0`.

---

### 14. List Teams

**Endpoint**: `GET /api/sip/teams/`

**Description**: List your company's teams, with each team's supervisors and
members. Read [Understanding Teams](#understanding-teams) first.

**Headers**:
```
X-API-Key: your-api-key-here
```

**Example Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "count": 1,
    "teams": [
      {
        "id": "cm4x9k2p70001qz8l5r3v6t2a",
        "name": "Lekki Gardens",
        "supervisor_device_ids": ["593"],
        "member_device_ids": ["601", "602"],
        "created_at": "2026-12-10T09:15:00.000Z",
        "updated_at": "2026-12-10T09:15:00.000Z"
      }
    ]
  }
}
```

Devices are named by their `device_id`, the same as in the rest of this API.

---

### 15. Create a Team

**Endpoint**: `POST /api/sip/teams/`

**Description**: Make a team, with its supervisors and members if you have them
already. You can also add devices later, one at a time
([section 17](#17-add-or-remove-one-device)).

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body**:
```json
{
  "name": "Lekki Gardens",
  "supervisor_device_ids": ["593"],
  "member_device_ids": ["601", "602"]
}
```

**Field Details**:
- `name` *(required, string)* — Up to 120 characters. Two of your teams cannot
  have the same name. Capital letters do not count, so `Lekki Gardens` and
  `lekki gardens` are the same name.
- `supervisor_device_ids` *(optional, list)* — Device IDs of the team's
  supervisors.
- `member_device_ids` *(optional, list)* — Device IDs of the team's members. A
  device in both lists becomes a supervisor only.

Each list can hold up to 10,000 devices, and every device must be one of your
SIP devices.

**Example Response** (201 Created): the team, as in
[section 14](#14-list-teams).
```json
{
  "success": true,
  "data": {
    "id": "cm4x9k2p70001qz8l5r3v6t2a",
    "name": "Lekki Gardens",
    "supervisor_device_ids": ["593"],
    "member_device_ids": ["601", "602"],
    "created_at": "2026-12-10T09:15:00.000Z",
    "updated_at": "2026-12-10T09:15:00.000Z"
  }
}
```

**Error Responses**:

*400 Bad Request* — `INVALID_INPUT`: no name, a name that is too long, or a
device that is not one of yours.
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "member_device_ids": ["Not one of your SIP devices: 999"]
  }
}
```

*404 Not Found* — `NO_DEVICE`: one of the devices is in your account but not on
the phone system, so it cannot be put in a team. Contact us.

*409 Conflict* — `NAME_TAKEN`: you already have a team with that name.

---

### 16. Get, Change or Delete a Team

**Endpoints**:
- `GET /api/sip/teams/{team_id}/` — One team, as in [section 14](#14-list-teams).
- `PATCH /api/sip/teams/{team_id}/` — Rename it, or replace its supervisors or
  members.
- `DELETE /api/sip/teams/{team_id}/` — Delete it. Returns `204 No Content`.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** for `PATCH` (send only what you are changing):
```json
{
  "name": "Lekki Gardens Phase 1",
  "supervisor_device_ids": ["593", "594"]
}
```

A list you send **replaces** the old one entirely, and a list you leave out
stays as it was. In the example above the members are kept. A device you make a
supervisor is taken off the members list.

To add or remove a single device, use [section 17](#17-add-or-remove-one-device)
instead. If you send a whole list while another request is adding someone, one
of the two changes can be lost.

**Response** (200 OK): the team after the change.

Once team calling is on, the devices of a team you delete can no longer call
each other, unless they share another team.

**Error Responses**: the same as [section 15](#15-create-a-team), plus
*404 Not Found* — `NOT_FOUND`: no team with that ID.

---

### 17. Add or Remove One Device

**Endpoints**:
- `POST /api/sip/teams/{team_id}/members/` — Put one device in the team.
- `DELETE /api/sip/teams/{team_id}/members/{device_id}/` — Take one device out
  of the team.

**Description**: For adding people as they join, and removing them as they
leave, without sending the whole list. Two requests at the same time cannot
undo each other.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** for `POST`:
```json
{
  "device_id": "603",
  "role": "member"
}
```

**Field Details**:
- `device_id` *(required, string)* — One of your SIP devices.
- `role` *(optional, string)* — `member` (default) or `supervisor`. Sending a
  device that is already in the team with the other role moves it, for example
  from member to supervisor.

**Response** (200 OK): the team after the change, as in
[section 14](#14-list-teams). Adding a device that is already there, or
removing one that is not, also returns `200`, since the team is already as you
asked.

**Error Responses**: *400* `INVALID_INPUT` (not one of your devices, or a role
other than `member` or `supervisor`), *404* `NOT_FOUND` (no team with that ID),
*404* `NO_DEVICE` (as in [section 15](#15-create-a-team)).

---

### 18. Choose Who May Call Whom

**Endpoints**:
- `GET /api/sip/team-calling/` — See the current mode.
- `PUT /api/sip/team-calling/` — Change it.

**Description**: The team calling mode for your whole company: `off`, `team` or
`supervisor`. What each one means is in
[Understanding Teams](#understanding-teams). It starts `off`.

**Put every device in a team before you switch it on.** Once it is on, a
device in no team cannot call any other device.

**Headers**:
```
X-API-Key: your-api-key-here
Content-Type: application/json
```

**Request Body** for `PUT`:
```json
{
  "mode": "supervisor"
}
```

**Example Response** (200 OK, for both `GET` and `PUT`):
```json
{
  "success": true,
  "data": {
    "mode": "supervisor",
    "message": "Your SIP devices can only call within their team, and only to or from a supervisor of that team: members cannot call each other. A device in no team cannot call, or be called by, any other device."
  }
}
```

To go back to everyone calling everyone, send `{"mode": "off"}`. Your teams are
kept.

**Error Responses**:

*400 Bad Request* — `INVALID_INPUT`: a mode other than `off`, `team` or
`supervisor`.
```json
{
  "success": false,
  "error": "Invalid input",
  "code": "INVALID_INPUT",
  "details": {
    "mode": ["mode must be off, team or supervisor."]
  }
}
```

**Errors for sections 14 to 18**: these routes take your company API key only,
so an app user's own sign-in is refused. If our phone system cannot be reached
you get *502* `PHONE_SYSTEM_UNREACHABLE` or `PHONE_SYSTEM_ERROR`; try again in
a minute. *400* `NOT_AVAILABLE` means teams are not set up for your company's
phone system. Contact us.

---

## Rate Limiting

Requests made with your API key are limited per company. There are two limits:

| Limit | Counts | Allowance |
|-------|--------|-----------|
| All requests | Every request your API key makes: the endpoints on this page, and any other NativeTalk API you call with the same key | **120 a minute** |
| Device changes | Create, update and delete a device, and reset its password | **30 a minute** |

A device change counts against both limits. Reading devices, teams and push
keys counts only against the first, so listing your devices never uses up your
allowance for changing them.

Each device change updates the phone system your devices sign in to, which is
why changes have the tighter limit. Creating 1,000 devices at the limit takes
about 33 minutes. If you are about to load many more than that at once, tell
us first and we can raise your allowance for the import.

Over either limit, the API answers `429 Too Many Requests` with a
`Retry-After` header giving the number of seconds to wait:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
```

```json
{
  "success": false,
  "error": "Request was throttled. Expected available in 2 seconds.",
  "code": "RATE_LIMITED"
}
```

Nothing was changed by a request that was refused this way. Wait the number of
seconds in `Retry-After`, then send the same request again. For a bulk load,
send requests one after another rather than many at the same time; a loop that
waits on `Retry-After` whenever it gets a 429 will run at the fastest rate
allowed.

Requests from people signed in to the NativeTalk CRM are not counted.

---

## Troubleshooting

### 401 Unauthorized

**Cause**: Missing or invalid API key  
**Fix**: 
- Verify the `X-API-Key` header is present and correct
- Check that the key is active in Settings → Developer Settings

### 403 Forbidden

**Cause**: Insufficient permissions  
**Fix**:
- Ensure your user account has admin rights
- Contact your company admin if needed

### 404 Not Found

**Cause**: Device or user does not exist, or belongs to different company  
**Fix**:
- Verify the `device_id` and `user_id` are correct
- Check that both resources belong to your company

### 409 Conflict

**Cause**: User already has an active SIP device, or (on `/api/sip/teams/`)
you already have a team with that name  
**Fix**:
- Each user can only have one device at a time
- Delete or reset the existing device first
- For a team, choose another name, or change the existing team

### A call between two of your devices fails at once

**Cause**: Team calling is on, and the two devices are not allowed to call each
other  
**Fix**:
- Check the mode: `GET /api/sip/team-calling/`
  ([section 18](#18-choose-who-may-call-whom)).
- Check both devices are in the same team: `GET /api/sip/teams/`
  ([section 14](#14-list-teams)). A device in no team cannot call anyone.
- In `supervisor` mode, one of the two must be a supervisor of the team they
  share. Two members of the same team cannot call each other.

### 429 Too Many Requests

**Cause**: Your API key went over one of its limits (`"code": "RATE_LIMITED"`).
See [Rate Limiting](#rate-limiting)  
**Fix**:
- Wait the number of seconds in the `Retry-After` header, then send the same
  request again
- For bulk changes, send requests one after another rather than in parallel

### The app rings while open, but not when asleep or swiped away

**Cause**: The phone was never registered for wake-ups, or Apple refuses our
push to your app  
**Fix**:
- Check the app sends its push token to your backend, and your backend calls
  `POST /api/sip/devices/{device_id}/push-token/` with it. The response must say
  `"registered": true`.
- For iPhones, check the `environment` you send matches the build on the phone.
- Check your push key is on file and verified:
  `GET /api/sip/push-credentials/` ([section 11](#11-see-which-keys-are-on-file)).
- Work through [VoIP Push Setup](voip-push-setup.md), which covers the key you
  upload before any iPhone can be woken.

---
