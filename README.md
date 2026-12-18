# Agora PSTN & SIP Gateway


1. [Overview](#overview)
2. [Inbound PSTN](#inbound)
3. [Outbound PSTN](#outbound)
4. [Inbound SIP](#inboundsip)
5. [Inbound Call Lookup](#calllookup)
6. [End Call](#endcall)
7. [Cancel Call](#cancelcall)
8. [Bridge](#bridge)
9. [Unbridge](#unbridge)
10. [Re-bridge](#rebridge)
11. [Send DTMF](#senddtmf)
12. [Transfer (SIP REFER)](#transfer)
13. [Hold Media](#holdmedia)
14. [Webhook Events](#webhooks)
15. [SIP Entrypoints](#sipentry)
16. [Agora Gateway IPs](#gatewayips)
17. [Twilio Configuration](#configtwilio)

**Example code:** [Inbound Call Lookup Lambda](CALL-LOOKUP-LAMBDA.md) · [PSTN to ConvoAI](convoAI.md) · [Telephony Go SDK](TELEPHONY-GO.md) · [Video SIP calls: match the SIP side's codecs in the browser](WEB-CODEC-MATCHING.md)

## Overview <a name="overview"></a>
These REST APIs allow developers to trigger inbound and outbound PSTN and SIP calls which then connect into an Agora channel enabling end-users to participate with their phone for the audio leg of the conference call.

Please contact us to provision your appid with this service. We will provide you with an authorization header to include in all API requests.

### Example API Request
```bash
curl --location 'https://sipcm.agora.io/v1/api/pstn' \
--header 'Authorization: Basic your_auth_token_here' \
--header 'Content-Type: application/json' \
--data '{
    "action": "outbound",
    "appid": "your_appid_here",
    "region": "AREA_CODE_EU",
    "uid": "43455",
    "channel": "agora_channel",
    "from": "441473943851",
    "to": "+447751997737",
    "prompt": "false"
}'
```

### Requests and errors (all actions) <a name="requests"></a>
Every action is a `POST` of a JSON body to `https://sipcm.agora.io/v1/api/pstn` with your `Authorization` header and your `appid`. Besides the errors listed under each action, any request can get:

- `401` `{"error":"Unauthorized - ..."}`: the `Authorization` header is missing or not the one for this `appid`
- `500` `{"error":"AppId not provisioned"}`: the `appid` is not provisioned for this service
- `405` `{"error":"Method not allowed"}`: the request is not a `POST`
- `500` `{"msg":"no valid action found"}`: `action` is missing or unknown
- `503` `{"error":"call manager draining"}` with a `Retry-After: 5` header: the service is restarting and takes no new calls (`outbound`, `inbound`, `inboundsip`); calls in progress can still be controlled. Retry after the given seconds
- `503` `{"error":"standby"}` with a `Retry-After: 1` header: the service has moved to its other site while your client kept an HTTPS connection open. That connection is closed within a few seconds; until then each request on it gets this answer. Retry on a new connection (most HTTP clients open one by themselves once the server has closed it)

`region` is required for `outbound`, `inbound` and `inboundsip`: without one the answer is `400` `{"error":"region required: ..."}`, and a region this service does not have gets `400` `{"error":"unknown region: ..."}`. The regions you can use depend on your provisioning; a region with no gateway available answers `503`.

### `token` and `uid` <a name="tokenuid"></a>
- `token`: an Agora RTC token for the `channel` and `uid`. Left out or empty in `outbound`, `inbound` or `inboundsip`, the `appid` is used, which works only for projects without tokens enabled.
- `uid`: use a non-zero number in a string, for example `"123"`. Left out or empty, it is `"UNAVAILABLE"`. On the video entrypoints (5090, 5091: calls with `video` true, and voice-only calls there too) the gateway uses the number at the start of the `uid`: `"123abc"` joins as `123`, and a `uid` that is `0` or does not start with a number joins as a random number. A token made for the `uid` you sent then does not match, and the webhook events still show the `uid` you sent. On the voice entrypoints (5080, 5081) a `uid` that is not a number joins as an Agora string user ID.

### SDK settings
`sdk_options` and `audio_scenario` apply to calls on the voice entrypoints (5080, 5081). On the video entrypoints, voice-only calls included, they are accepted but not applied, also after [Unbridge](#unbridge) and [Bridge](#bridge).

### Value formats <a name="formats"></a>
The gateway checks these values:

| Parameter | Format |
|-----------|--------|
| `channel` | 1 to 64 characters: letters, digits and ``_ . : ; @ # % & ( ) + < = > ? [ ] ^ \| ~ ! -`` (so no spaces, commas, braces or `$`, which Agora otherwise allows) |
| `uid` | 1 to 64 characters: letters, digits and `_ . @ -` (best a non-zero number, see above) |
| `token` | up to 2048 characters: letters, digits and `+ / = _ . -` |
| `from` | an optional leading `+`, then 1 to 64 letters, digits and `_ . * # @ : -` |
| `to` | an optional leading `+`, then 1 to 256 letters, digits and `_ . * # @ : ; = + -` |
| `sip` | up to 512 characters: letters, digits and `_ . : ; = @ + % ! ~ * [ ] / # ? & ^ ( ) \| < > -` (this applies to the SIP username and password too, which also cannot contain `;`) |
| `sip_domain` | a host name of up to 253 characters: letters, digits, `.` and `-` |
| `timeout` | 1 to 5 digits |
| `digits` | 1 to 64 of `0`-`9`, `A`-`D`, `a`-`d`, `*`, `#`, `w`, `W` |
| `destination` | up to 256 characters: letters, digits and `_ . : ; = @ + % ! ~ * -` |
| `webhook_url` | `http://` or `https://`, then 1 to 2048 ASCII letters, digits and `_ . : / % ? & = + ~ @ ! * ( ) -` (an internationalised host name in its `xn--` form) |
| `sdk_options` | a string (not a JSON object) of up to 4096 characters, without CR, LF or NUL characters |

A request to [Outbound PSTN](#outbound), [Bridge](#bridge), [Re-bridge](#rebridge), [Send DTMF](#senddtmf) or [Transfer](#transfer) with a value outside these rules fails with `500` `{"msg":"action failed"}`. On an inbound call the `token`, `uid`, `channel` and `appid` (from your request or your lookup answer) are checked for these characters (not their lengths) when the call arrives, and the `webhook_url` must have no spaces, quotes, backticks or backslashes: a call with other characters is refused like a failed lookup (SIP `403`). [Re-bridge](#rebridge) allows fewer characters (see there).

## Inbound PSTN <a name="inbound"></a>
In this scenario, the end-user dials a phone number displayed to them and enters the PIN when prompted. With the correct PIN, they are connected into the Agora channel.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"inbound",
  "appid":"your_appid_here",
  "token":"006d2776fef40dc864dc7a438e3b871IACGnkorQsr0iCpBmzNwKEdzKuAv1b1zRcMy0cOradw6mHN/il8AAAAAIgCQqbAFeaVzZgQAAQDw0oBmAgDw0oBmAwDw0oBmBADw0oBm",
  "uid":"123",
  "channel":"agora_channel",
  "region":"AREA_CODE_NA"
}
```
- `appid` (string): the Agora project appid
- `token` (string) [optional]: a generated Agora RTC access token (default: the appid; see [`token` and `uid`](#tokenuid))
- `uid` (string) [optional]: a user uid (see [`token` and `uid`](#tokenuid))
- `channel` (string): an Agora channel name (see [Value formats](#formats))
- `webhook_url` (string) [optional]: your webhook endpoint to receive call lifecycle events (see [Webhook Events](#webhooks))
- `sdk_options` (string) [optional]: JSON string of Agora SDK options (e.g., `{"rtc.client_type":"71"}`); voice entrypoints only (see [SDK settings](#sdk-settings))
- `audio_scenario` (string) [optional]: Audio optimization mode, voice entrypoints only. Values:
  - "0": Automatic Human Conferencing Scenarios (default)
  - "10": Optimized To Talk to AI Agents
- `video` (boolean) [optional]: Video is set by the SIP port the call arrives on, not by this flag: have your provider send the call to a video entrypoint (see [SIP Entrypoints](#sipentry)). Default: `false`
- `hold_media_id` (string) [optional]: your own audio and picture for the SIP caller while nobody else is in the channel, instead of the default music and picture (see [Hold Media](#holdmedia)). It must be one of this `appid`'s, with status `ready`: else this request is refused with `400`
- `region` (string): the user's region where they will likely be located and calling from. Values:

      AREA_CODE_NA: North America
      AREA_CODE_EU: Europe
      AREA_CODE_AS: Asia

### Success Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
    "did": "17377583411",
    "display": "+1 (737) 758 3411",
    "pin": "780592"
}
```

- `did`: the phone number to dial
- `display`: the phone number to dial in a more friendly display format
- `pin`: the pin to enter when prompted

### Error Code Responses
401  Unauthorized
400  `webhook_url` is not `https://` on an account with [signed webhooks](#signed-webhooks), or `region` missing or unknown ([Requests and errors](#requests))
500  Missing Parameters
503  No resource currently available

### Notes
Direct Inward Dialing (DID) providers such as Twilio allow you to buy a phone number and have the calls forwarded to a SIP address. We will provide you with the SIP address to forward your calls to when we provision you on this service. You will also be able to customise the voice prompts played to your end-users.

The DID and PIN stay valid for three hours, or until you [cancel](#cancelcall) them (a restart of the service can end them sooner). A call does not use them up: the same PIN connects again while it is valid.

## Outbound PSTN <a name="outbound"></a>
In this scenario, the end-user receives a phone call which connects them directly to the channel when they answer.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"outbound",
  "appid":"your_appid_here",
  "token":"006d2776fef40dc864dc7a438e3b871IACGnkorQsr0iCpBmzNwKEdzKuAv1b1zRcMy0cOradw6mHN/il8AAAAAIgCQqbAFeaVzZgQAAQDw0oBmAgDw0oBmAwDw0oBmBADw0oBm",
  "uid":"123",
  "channel":"agora_channel",
  "region":"AREA_CODE_NA",
  "prompt":"true",
  "to":"+447712886400;dtmf=1234#",
  "from":"+1800222333",
  "timeout":"3600",
  "sip":"trunk.provider.com:5061;transport=tls;username=+15551234567;password=your_password_here;srtp=true",
  "sip_domain":"sip.gateway.agora.io",
  "webhook_url":"https://example.com/webhooks/call-events",
  "sdk_options":"{\"rtc.client_type\":\"71\"}",
  "audio_scenario":"0"
}
```
- `appid` (string): the Agora project appid
- `token` (string) [optional]: a generated access token (default: the appid; see [`token` and `uid`](#tokenuid))
- `uid` (string) [optional]: a user uid (see [`token` and `uid`](#tokenuid))
- `channel` (string): an Agora channel name (see [Value formats](#formats))
- `prompt` (string) [optional]: controls the connection behavior when the callee answers. Default "true". Values:
  - "false": Silent direct connect - No prompt, no beep, connects immediately to Agora
  - "beep": Beep then connect - Plays beep sound, then connects to Agora (no prompt)
  - "lazy": Lenient prompt - Plays voice prompt, accepts any one DTMF digit except `#` to proceed (with beep). `#`, or no digit within 10 seconds, plays the goodbye message and hangs up
  - "true": Strict PIN mode - Plays voice prompt, requires pressing "1" to proceed (with beep). Any other digit, or no digit within 10 seconds, plays goodbye message and hangs up
  - A callee who is hung up this way ("lazy" or "true") never joins the channel: you get `call_answered`, then
    `call_hangup` (no `agora_bridge_start`)
- `to` (string): the end-user's phone number to dial. Supports two methods for sending DTMF tones after the call connects:
  - **Method 1** (`;dtmf=`): Append `;dtmf=DIGITS` to the number. The digits are sent as DTMF after the call is answered. Example: `"+15551234567;dtmf=696969#"` dials the number, then sends `696969#` as DTMF. Use this to automate PIN entry or navigate IVR menus.
  - **Method 2** (`#`): Append `#` followed by digits. Example: `"+447712886400#333"` dials the number, then sends `333` as DTMF.
- `from` (string): the calling number displayed on the end-user's phone during ringing
- `sip` (string) [optional]: the SIP trunk to send the call to, or leave blank to use Agora's routing. Format: `host[:port]`, without `sip:` or `sips:` and without a user part (`to` is the user), followed by optional parameters appended with `;`:
  - `transport=tls` — use TLS signaling (recommended), or `transport=tcp`. Without a transport the call uses UDP
  - `username=+15551234567` — SIP authentication username
  - `password=your_password_here` — SIP authentication password (used only together with `username`)
  - `srtp=true` — require SRTP media encryption (SDES, `AES_CM_128_HMAC_SHA1_80`): the far end must accept it, or the call fails

  Example: `"trunk.provider.com:5061;transport=tls;username=+15551234567;password=your_password_here;srtp=true"`
- `sip_domain` (string) [optional]: the domain the gateway uses in the SIP `From` header, which is required by some providers (e.g., WhatsApp/Meta). This does **not** affect gateway selection: the call goes through an available gateway in the requested `region` (or in another region, where cross-region fallback is enabled for the service).
- `timeout` (string) [optional]: the longest time, in seconds, the call stays connected to the Agora channel; then it is hung up. Default "3600" (1 hour); "0" also means 3600. Applies to voice and video calls; the service's own call limit (3 hours unless your provisioning says otherwise) ends a call first when shorter
- `webhook_url` (string) [optional]: your webhook endpoint to receive call lifecycle events (see [Webhook Events](#webhooks))
- `sdk_options` (string) [optional]: JSON string of Agora SDK options (e.g., `{"rtc.client_type":"71"}`); voice calls only (see [SDK settings](#sdk-settings))
- `audio_scenario` (string) [optional]: Audio optimization mode, voice calls only. Values:
  - "0": Automatic Human Conferencing Scenarios (default)
  - "10": Optimized To Talk to AI Agents
- `video` (boolean) [optional]: Enable video for this call. When `true`, the gateway uses video-capable SIP ports (H264, VP8 and AV1). Default: `false`
- `hold_media_id` (string) [optional]: your own audio and picture for the SIP caller while nobody else is in the channel, instead of the default music and picture (see [Hold Media](#holdmedia)). It must be one of this `appid`'s, with status `ready`: else this request is refused with `400`
- `region` (string): the user's region where they will likely be located and calling from. Values:

      AREA_CODE_NA: North America
      AREA_CODE_EU: Europe
      AREA_CODE_AS: Asia

### Success Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
    "success": true,
    "callid": "88877-55Asdd7-55Asdd"
}
```

### Failure Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
    "success": false,
    "reason": "busy",
    "sip_code": "486"
}
```

- `success`: If 'true' the called party answered and 'callid' will be included in the response; the prompt (if any) and the join to the Agora channel follow (see [Webhook Events](#webhooks)). If 'false' the call has failed and 'reason' will be included in the response
- `callid` [success only]: This can be used to end the call
- `reason` [failure only]: Why the call failed, usually one of `busy`, `no_answer`, `unavailable`, `declined`, `forbidden`, `not_found`, `cancelled`, `incompatible` (no media both sides take: codecs, or plain RTP versus SRTP; the called side's SIP 488, or its answer offered none we take, then `sip_code` is empty), `rejected` or `failed`. When the gateway cannot run the dial command it answers `{"success":false,"response":"..."}` instead, without `reason` or `sip_code`
- `sip_code` [failure only]: The SIP response code, when one is known (may be empty)
- `sip_failure` [failure only, optional]: What really happened, for a call that was never answered, e.g.
  `{"code": 603, "cause": "CALL_REJECTED", "q850": 21, "source": "far_end"}`. `code` is the SIP status (300-699) or
  `null`; `cause` the hangup cause; `q850` the Q.850 cause (0-127) or `null`; `source` is `far_end` (the called side
  answered with that code), `local` (the call was ended on our side: no answer in time, or a login challenge with no
  credentials) or `unknown` (408 and 503 are also reported for no reply, a closed port or a TLS failure). No text from
  the called side is included. Absent when it is not known; `reason` and `sip_code` keep their meaning either way.
  Ignore fields you do not know: more may be added

### Error Code Responses
401  Unauthorized
400  `webhook_url` is not `https://` on an account with [signed webhooks](#signed-webhooks), or `region` missing or unknown ([Requests and errors](#requests))
500  Missing Parameters, or no result from the gateway (`"msg":"action failed"`)
429  Call rate limit reached: too many new calls in this second or minute. The `Retry-After` header (and `retry_after` in the body) gives the seconds to wait
503  No resource currently available (with signed webhooks also `{"error":"no gateway that can sign this call is available"}`: retry)

### Notes
If this API returns success 'true' the called party has answered. The gateway then plays the prompt (if any) and asks the service to confirm the call's start before it joins the Agora channel: if that confirmation fails, the call ends before joining (`call_hangup` follows, with no `agora_bridge_start`). If it returns success 'false' there will be a reason explaining the failure.

The request stays open while the number rings, so set your client timeout accordingly: ringing stops after about 60 seconds, and the API answers `500` if the gateway gives no result within 90 seconds.

## Inbound SIP <a name="inboundsip"></a>
In this scenario, an inbound SIP address is requested. When the SIP address is dialled, the call will be routed to the requested user/channel session.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"inboundsip",
  "appid":"your_appid_here",
  "token":"006d2776fef40dc864dc7a438e3b871IACGnkorQsr0iCpBmzNwKEdzKuAv1b1zRcMy0cOradw6mHN/il8AAAAAIgCQqbAFeaVzZgQAAQDw0oBmAgDw0oBmAwDw0oBmBADw0oBm",
  "uid":"123",
  "channel":"agora_channel",
  "region":"AREA_CODE_NA"
}
```
- `appid` (string): the Agora project appid
- `token` (string) [optional]: a generated access token (default: the appid; see [`token` and `uid`](#tokenuid))
- `uid` (string) [optional]: a user uid (see [`token` and `uid`](#tokenuid))
- `channel` (string): an Agora channel name (see [Value formats](#formats))
- `webhook_url` (string) [optional]: your webhook endpoint to receive call lifecycle events (see [Webhook Events](#webhooks))
- `sdk_options` (string) [optional]: JSON string of Agora SDK options (e.g., `{"rtc.client_type":"71"}`); voice entrypoints only (see [SDK settings](#sdk-settings))
- `audio_scenario` (string) [optional]: Audio optimization mode, voice entrypoints only. Values:
  - "0": Automatic Human Conferencing Scenarios (default)
  - "10": Optimized To Talk to AI Agents
- `video` (boolean) [optional]: Enable video for this call. When `true`, the returned `sip` address uses the video-capable SIP port 5090 (H264, VP8 and AV1). Default: `false`
- `hold_media_id` (string) [optional]: your own audio and picture for the SIP caller while nobody else is in the channel, instead of the default music and picture (see [Hold Media](#holdmedia)). It must be one of this `appid`'s, with status `ready`: else this request is refused with `400`
- `region` (string): the user's region where they will likely be located and calling from. Values:

      AREA_CODE_NA: North America
      AREA_CODE_EU: Europe
      AREA_CODE_AS: Asia

### Success Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
    "sip": "sip:pstn_783410988998123@2.4.6.7:5080"
}
```

- `sip`: the sip address to dial to join the call: `pstn_` followed by 15 digits, at the host to dial (normally the region's SIP entrypoint), port 5080 (5090 with `video` true)

### Error Code Responses
401  Unauthorized
400  `webhook_url` is not `https://` on an account with [signed webhooks](#signed-webhooks), or `region` missing or unknown ([Requests and errors](#requests))
500  Missing Parameters
503  No resource currently available

### Notes
Using this API you can bridge an outbound call from your provider with an inbound sip address into Agora.

The SIP address stays valid for three hours, or until you [cancel](#cancelcall) it (a restart of the service can end it sooner). A call does not use it up: it can be dialled again while it is valid.

The call must still be admitted at the SIP entrypoint: it must come from an IP address on your allowlist, or be addressed to a SIP domain provisioned for you (see [SIP Entrypoints](#sipentry)). A valid address alone does not admit it.

A call to an unknown, expired or cancelled SIP address is rejected with SIP `403 Forbidden` without being answered.

## Inbound Call Lookup <a name="calllookup"></a>

When provisioned, the gateway calls your REST endpoint when an inbound call arrives, providing the DID dialed, PIN entered (if configured), and caller ID. Your endpoint returns the Agora channel details to connect the caller to.

**This is a webhook that YOU implement, not an Agora API endpoint.**

- **URL**: `https://example.customer.com/api/pinlookup` *(your endpoint)*
- **Method**: `POST`
- **Authorization**: optional — see [Securing your endpoint](#securing-your-endpoint)

### Securing your endpoint

Your lookup endpoint is publicly reachable, so you should authenticate the requests it receives.

Provide an authorization value when your number is provisioned, and Agora will send it as the `Authorization` header on every lookup request:

```
Authorization: Bearer <your-secret>
```

The value is sent exactly as supplied, so include the scheme (`Bearer `, `Basic `, …) if your endpoint expects one. Validate it on every request and reject anything unauthenticated — returning `404` rejects the inbound call.

Lookup requests can also be signed (see [Signed webhooks](#signed-webhooks)): the body then also carries `"event":"call_lookup"`, `event_id` and `notify_ms`, with the same signature headers as lifecycle events. The `Authorization` header above is still sent.

**Example implementations** — ready-to-deploy AWS Lambdas that implement this webhook. They do not check the `Authorization` header or a signature: add that before you expose them publicly.

| Example | Use when |
|---------|----------|
| [Inbound Call Lookup Lambda](CALL-LOOKUP-LAMBDA.md) — [`lambda/token_gen.py`](lambda/token_gen.py) | You want the caller connected to a regular Agora RTC channel |
| [PSTN to ConvoAI](convoAI.md) — [`lambda/convoai_pstn.py`](lambda/convoai_pstn.py) | You want the caller connected to a Conversational AI agent, configured per PIN |

### Request Body Parameters as JSON (sent by Agora to your endpoint)
```json
{
  "did":"17177440111",
  "pin":"334455",
  "callerid":"1765740333",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569",
  "sip_headers":{ "X-Session-Id":"abc", "X-Trace-Id":"xyz" },
  "video":true,
  "audio_codecs":["PCMU","OPUS"],
  "video_codecs":["H264","VP8"],
  "audio_codec":"PCMU",
  "video_codec":"H264",
  "domain":"sip.example.com"
}
```
A lookup is set up for a number (DID) or for a SIP domain; a number's own lookup comes first.

- `did`: the phone number dialed, without a leading `+`
- `pin`: the pin entered by caller (`"0000"` if DID not configured for PIN prompts)
- `callerid`: the phone number of caller, without `+`
- `domain` (string): the host the caller dialled (the Request-URI host, in lower case). Present on calls through the SIP entrypoints; absent otherwise
- `callid` (string): the gateway's unique identifier for this call — it's the
  same `callid` you will see on lifecycle webhook events. Available at this
  lookup exchange, before any lifecycle event fires. Use it with
  [End Call](#endcall) or [Re-bridge](#rebridge) once your endpoint has
  responded with `200` and an `appid`; until then the API answers `404`.
- `sip_headers` (object): custom `X-*` SIP headers captured on the inbound
  SIP `INVITE`. Always present (empty object `{}` when no custom headers were
  on the wire). String-valued — one value per header name (the gateway never
  sees true on-wire repeats; if the same header name appeared twice, the
  value is the comma-joined string). This applies to calls to a DID too, so
  the object is empty there only if your provider sends no custom headers.
  Inbound SIP `direct_` numbers bypass this webhook.

  Header values come from arbitrary SIP peers and should be treated as
  **untrusted user input** (SQL/HTML/log-injection considerations on your
  side). Size-bounded: a value longer than 1024 bytes is cut to 1024, names
  after the first 20 are dropped, and if the whole object would exceed 4 KB
  serialized it is sent as `{}` (so `{}` can also mean the headers were too
  large). Header names starting with `X-Agora` (any case) are reserved for
  Agora internal use and are never surfaced.
- `video` (boolean): `true` when the call arrived on a video entrypoint (5090, 5091), so it may
  carry video; `false` on the voice entrypoints (5080, 5081), which take audio only.
- `audio_codecs`, `video_codecs` (arrays of strings): the codecs the caller offered, in its order
  of preference (for example `OPUS`, `PCMU`, `PCMA`, `G722`; `H264`, `VP8`, `AV1`). `video_codecs`
  is empty on the voice entrypoints and when the caller offered no video.
- `audio_codec`, `video_codec` (strings): the codecs the call will use, empty when none. On the
  video entrypoints video passes through, so a web client in the channel should publish
  `video_codec`: create it with that codec and it joins matching at once. For audio the web
  client stays on Opus whatever `audio_codec` says: Opus with 20 ms packets passes through and
  the gateway transcodes anything else (see [WEB-CODEC-MATCHING.md](WEB-CODEC-MATCHING.md)).
- `event`, `event_id`, `notify_ms`: only on [signed](#signed-webhooks) lookups (`event` is
  `"call_lookup"`).

### Success Response Example (from your endpoint)
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
  "token":"006d2776fef40dc864dc7a438e3b871IACGnkorQsr0iCpBmzNwKEdzKuAv1b1zRcMy0cOradw6mHN/il8AAAAAIgCQqbAFeaVzZgQAAQDw0oBmAgDw0oBmAwDw0oBmBADw0oBm",
  "uid":"123",
  "channel":"agora_channel",
  "appid":"your_appid_here",
  "webhook_url":"https://example.com/webhooks/call-events",
  "sdk_options":"{\"rtc.client_type\":\"71\"}",
  "audio_scenario":"0"
}
```

- `token` (string): a generated access token OR the appid if tokens are not enabled
- `uid` (string): a user uid (see [`token` and `uid`](#tokenuid))
- `channel` (string): an Agora channel name (see [Value formats](#formats))
- `appid` (string) [optional]: the Agora appid for your project. Include it to control this call through the API ([End Call](#endcall), [Cancel Call](#cancelcall), [Bridge](#bridge) and the others): the call is found by `appid` + `callid`, so without it they answer `404`
- `webhook_url` (string) [optional]: your webhook endpoint to receive call lifecycle events (see [Webhook Events](#webhooks)). On a [signed](#signed-webhooks) lookup an `http://` URL is dropped: the call goes ahead without lifecycle events
- `sdk_options` (string) [optional]: JSON string of Agora SDK options (e.g., `{"rtc.client_type":"71"}`); voice entrypoints only (see [SDK settings](#sdk-settings))
- `audio_scenario` (string) [optional]: Audio optimization mode, voice entrypoints only. Values:
  - "0": Automatic Human Conferencing Scenarios (default)
  - "10": Optimized To Talk to AI Agents
- `video` (boolean) [optional]: `false` makes the destination voice only: a call with video is
  refused with SIP `488 Video Not Accepted`, so the caller can call again without video. Leave it
  out to accept video when the call arrived on a video entrypoint (see [SIP Entrypoints](#sipentry)).
  This applies to calls looked up before they are answered; on a number configured for PIN
  prompts (answered first) it is not applied, and the call goes ahead.
- `hold_media_id` (string) [optional]: your own audio and picture for the caller while nobody else is in the channel (see [Hold Media](#holdmedia)). One of this `appid`'s with status `ready`, and used only with a `token` made for this `appid` (a project with tokens enabled); otherwise it is ignored and the default plays

### Error Code Responses
404  Not Found

### Call answer timing
The gateway does not answer an inbound call while your endpoint decides. The caller hears ringing (SIP `180 Ringing`) until your endpoint responds, and the call is answered only after a successful response, so a rejected call is never answered.

| Your endpoint | Caller receives |
|---------------|-----------------|
| `200 OK` with `token`, `uid` and `channel` | call answered and bridged into the channel |
| `404`, any other error, a body without `token`/`uid`/`channel` or with characters outside [Value formats](#formats), or a connection failure | SIP `403 Forbidden`, call not answered |
| no response within **8 seconds** | SIP `480 Temporarily Unavailable`, call not answered |
| `200 OK` with `"video": false`, on a call with video | SIP `488 Video Not Accepted`, call not answered (unlike `403`, the destination exists: call again without video) |

Respond well within the 8-second limit. Exceptions: numbers configured for PIN prompts are answered first so the caller can hear the prompt and enter the PIN (the lookup runs after the PIN is entered; a failed lookup replays the prompt, up to three attempts, then plays a goodbye message instead of a SIP error), and inbound SIP `direct_` numbers do not use this webhook.

After the answer the gateway asks the service to confirm the call's start, and joins the Agora channel only once it is confirmed (within 5 seconds). If the confirmation fails, the call ends before it joins: you get `call_initiated` and then `call_hangup`, with no `agora_bridge_start`.

The caller also receives SIP `480 Temporarily Unavailable` if the gateway cannot reach Agora's call service, and SIP `503 Service Unavailable` while that service is not accepting new calls. A call over the service's call-rate limit (new calls a second or a minute) is refused with SIP `503 Rate Limited` and a `Retry-After` header before any lookup.

### Notes
This webhook allows dynamic call routing to Agora channels. Your DID can be configured to prompt for PIN entry or route directly based on DID/caller ID. Return 404 to reject the call.

## End Call <a name="endcall"></a>
Terminate a connected call (inbound or outbound) by `callid` + `appid`.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"endcall",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the ongoing call

### Success Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
  "success":true
}
```

### Error Code Responses
404  Not Found (callid not active, or the hangup could not be confirmed)
500  Missing Parameters

### Notes

Works for both **outbound and inbound** calls.

`success:true` means the gateway confirmed the call is gone. A `404` with `"msg":"action failed"` means it did not confirm in time (at most 30 seconds): the call may still be up, and you can retry with the same `callid`.

**How to obtain `callid`:**
- **Outbound:** returned in the [Outbound PSTN](#outbound) success response,
  and on webhook lifecycle events from `call_answered` on.
- **Inbound:** delivered in the [Inbound Call Lookup](#calllookup) webhook
  body, *and* on lifecycle events. You can call `endcall` as soon as your
  pinlookup endpoint has responded with `200` and an `appid`, using the
  `callid` you just received — no need to wait for `call_initiated`.

## Cancel Call <a name="cancelcall"></a>
Cancel a call setup request created by Inbound PSTN, Inbound SIP API or Static PIN webhook request. If the call is already in progress, it will be stopped. You can use one of three methods to cancel a call:

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Method 1: Cancel by Bundle
Use the same `token`, `uid` and `channel` you used when creating the inbound or inboundsip request. Every pending request with these values is cancelled, and a call in progress with them is ended:

```json
{
  "action":"cancelcall",
  "appid":"your_appid_here",
  "token":"006d2776fef40dc864dc7a438e3b871IACGnkorQsr0iCpBmzNwKEdzKuAv1b1zRcMy0cOradw6mHN/il8AAAAAIgCQqbAFeaVzZgQAAQDw0oBmAgDw0oBmAwDw0oBmBADw0oBm",
  "uid":"123",
  "channel":"agora_channel"
}
```
- `appid` (string): the Agora project appid
- `token` (string): the token used to join the channel. If the request was created without a token, pass the appid
- `uid` (string) [optional]: the uid used to join the channel. Omit it only if the request was created without a uid
- `channel` (string): the channel used for the call

### Method 2: Cancel by SIP Address
Use the sip address returned by the inboundsip API:

```json
{
  "action":"cancelcall",
  "appid":"your_appid_here",
  "sip":"sip:pstn_783410988998123@2.4.6.7:5080"
}
```
- `appid` (string): the Agora project appid
- `sip` (string): the sip address returned by inboundsip api

### Method 3: Cancel by DID/PIN
Use the did and pin returned by the inbound API:

```json
{
  "action":"cancelcall",
  "appid":"your_appid_here",
  "did":"17377583411",
  "pin":"780592"
}
```
- `appid` (string): the Agora project appid
- `did` (string): the did returned by inbound api
- `pin` (string): the pin returned by inbound api

### Success Response Example
*Status Code*: `200 OK`
*Content Type*: `application/json`
Body:
```json
{
  "success":true
}
```

### Error Code Responses
404  Not Found (nothing to cancel, or the call in progress could not be confirmed ended)
500  Missing Parameters

### Notes
This API allows you to cancel a previous call setup request using any of the three methods above. You can cancel calls both before and after they connect - if the call is already in progress, it will be terminated.

A cancelled SIP address is rejected with SIP `403 Forbidden` without being answered. A cancelled PIN no longer connects: a caller who enters it is handled as if the PIN were wrong. A call still setting up when you cancel it, for example during the greeting, ends without joining the channel (see [Webhook Events](#webhooks)). Cancelling the same request twice returns `404`.

## Bridge <a name="bridge"></a>

Attach a connected call's audio to an Agora channel. Used to (re-)establish
the bridge after [Unbridge](#unbridge) or a failed [Re-bridge](#rebridge).
For switching a *currently-bridged* call to a different channel, use
[Re-bridge](#rebridge) instead.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"bridge",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569",
  "channel":"agora_channel",
  "token":"<RTC token>",
  "uid":"123"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the connected call
- `channel` (string): destination Agora channel
- `token` (string): RTC token for the destination channel (use the appid if
  tokens are not enabled for your project)
- `uid` (string): Agora uid the bridge should join as
- `sdk_options` (string) [optional]: JSON string of Agora SDK options.
  Refused on a call that is still bridged; applied on the voice entrypoints
  only (see [SDK settings](#sdk-settings))
- `audio_scenario` (string) [optional]: audio optimization mode (see
  [Inbound Call Lookup](#calllookup)). Refused on a call that is still
  bridged; applied on the voice entrypoints only
- `webhook_url` (string) [optional]: accepted but not applied; events keep
  going to the `webhook_url` the call started with

### Success Response Example
```json
{ "success":true }
```

### Error Code Responses
404  Not Found (callid not active)
500  Missing Parameters, or no result from the gateway

### Notes
Works for both inbound and outbound calls. The SIP/PSTN leg stays up
throughout. After an [Unbridge](#unbridge), emits `agora_bridge_start` on
success; the matching `agora_bridge_end` was sent by the unbridge.

On a call that is still bridged, this switches channel in place like
[Re-bridge](#rebridge): the same `rebridge:true` events, `segment_billsec` in
the response, and on a failed join `agora_bridge_failed` with
`{ "success":false, "reason":"join failed", "detail":"..." }`. Passing
`sdk_options` or `audio_scenario` there returns `success:false`; use
[Unbridge](#unbridge) then Bridge to change them.

## Unbridge <a name="unbridge"></a>

Remove the Agora channel bridge from a connected call. The SIP/PSTN leg
stays up; only the Agora connection is closed. Use [Bridge](#bridge) to
reattach.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"unbridge",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the connected call

### Success Response Example
```json
{ "success":true, "parked":true }
```

### Error Code Responses
404  Not Found (callid not active)
500  Missing Parameters, or no result from the gateway

### Notes
Emits `agora_bridge_end` on success. The SIP leg remains active until you
call [End Call](#endcall), the remote party hangs up, or it times out for
lack of media (see [SIP Entrypoints](#sipentry)). If the call ends
while unbridged, `call_hangup` follows with empty `uid` and `channel` and no
further `agora_bridge_end`.

## Re-bridge <a name="rebridge"></a>

Move a connected call's Agora bridge to a *different* Agora channel
**without dropping the SIP/PSTN leg**. Works identically for audio-only
and audio+video calls. The SIP dialog stays up, but the gateway leaves the
old channel before it joins the new one, so audio and video can stop
briefly during the switch. This is NOT the same as [Transfer](#transfer),
which is a SIP REFER to an external phone number.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"rebridge",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569",
  "channel":"agora_new_channel",
  "token":"<RTC token for the new channel>",
  "uid":"123",
  "current_channel":"agora_old_channel",
  "current_uid":"123"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the connected call (inbound or outbound)
- `channel` (string): destination Agora channel
- `token` (string): RTC token for the destination channel. **Always
  required** — there is no fallback to the appid here.
- `uid` (string): Agora uid in the destination channel (may differ from
  `current_uid`)
- `current_channel` (string): the channel the call is currently bridged to.
  The gateway validates this against live state and rejects mismatches.
- `current_uid` (string): the uid the bridge is using now.
- `sdk_options` (string) [optional]: accepted but not applied; the call keeps
  its SDK settings. To change them, use [Unbridge](#unbridge) then
  [Bridge](#bridge)
- `audio_scenario` (string) [optional]: accepted but not applied, as for
  `sdk_options`
- `webhook_url` (string) [optional]: accepted but not applied; events keep
  going to the `webhook_url` the call started with

`callid`, `channel`, `token`, `uid`, `current_channel` and `current_uid` may
contain only letters, digits and `. _ : + / = -` here, fewer characters than
[Value formats](#formats) allow (a channel with `@` or `#`, for example,
cannot be the target of a Re-bridge: use [Bridge](#bridge), which also
switches a bridged call). A value outside [Value formats](#formats) fails
with `500` `{"msg":"action failed"}`; a value within them but with other
characters than these gets `200` with `{"success":false,"reason":"invalid
characters in parameter <name>"}`, where `<name>` is the gateway's name for
the field (`channelId` for `channel`, `current_channelId` for
`current_channel`).

On the voice entrypoints (5080, 5081) a Re-bridge, or a [Bridge](#bridge)
that switches a call still bridged, takes a `token` of at most 799
characters and a `uid` of at most 63; for longer ones use Unbridge, then
Bridge.

### Success Response Example
```json
{ "success":true, "segment_billsec":42 }
```

### Failure Response Examples
```json
{ "success":false, "reason":"current channel/uid mismatch", "channel":"<live channel>", "uid":"<live uid>" }
{ "success":false, "reason":"call not bridged; use bridge" }
{ "success":false, "reason":"rebridge already in progress" }
{ "success":false, "reason":"join failed", "detail":"invalid_token" }
```
On `join failed`, `detail` gives the cause (for example `invalid_token`,
`token_expired`, `connect_timeout`, `connect_rejected` or
`no_bridge_response`), the gateway emits an
[`agora_bridge_failed`](#agora_bridge_failed) lifecycle event and the SIP
leg stays up. **Recovery**: the failure is break-before-make — the call
now has no active Agora bridge, so retrying `/rebridge` will fail with
`call not bridged; use bridge`. Call [Bridge](#bridge) to establish a
fresh Agora session on the same `callid`, or [End Call](#endcall) to
hang up.

### Error Code Responses
404  Not Found (callid not active)
500  Missing required parameters, or no result from the gateway

### Notes
- Works for **inbound and outbound** calls in all directions.
- The SIP/PSTN leg is never torn down. `call_hangup` is **NOT** emitted on
  rebridge success or destination-join failure.
- Webhook event sequence on success:
  1. `agora_bridge_end { rebridge:true, segment_billsec, ... }` — closes
     the segment-1 CDR for the old channel.
  2. `agora_bridge_start { rebridge:true, previous_channel, previous_uid, ... }`
     — opens the segment-2 CDR for the new channel.
  - Both carry the **same `callid`**. Per-segment billing is derived from
    these labelled events.
- Concurrency: the gateway serializes switches per call and rejects an
  overlapping rebridge with `rebridge already in progress`.

## Send DTMF <a name="senddtmf"></a>

Send DTMF tones on the PSTN/SIP side of a connected call.

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"send_dtmf",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569",
  "digits":"1234#"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the connected call
- `digits` (string): the DTMF digit string to send, 1 to 64 characters: `0`-`9`, `A`-`D`
  (or `a`-`d`), `*`, `#`, and `w` or `W` for a pause between digits

### Success Response Example
```json
{ "success":true }
```

### Error Code Responses
404  Not Found (callid not active)
500  Missing Parameters, or no result from the gateway

### Notes
Once the digits are accepted, one `dtmf_received` webhook event carrying the
whole `digits` string is sent to your `webhook_url`.

## Transfer (SIP REFER) <a name="transfer"></a>

Hand off a connected call's PSTN/SIP leg to a different external phone
number (or SIP URI) via a SIP REFER. The Agora bridge ends; the remote
PSTN/SIP party continues talking to the new destination. **This is NOT
related to moving an Agora channel** — for that, use [Re-bridge](#rebridge).

- **URL**: `https://sipcm.agora.io/v1/api/pstn`
- **Method**: `POST`

### Request Body Parameters as JSON
```json
{
  "action":"transfer",
  "appid":"your_appid_here",
  "callid":"f577605c-eb3a-4efe-af1b-ee66d5297569",
  "destination":"+18005551234"
}
```
- `appid` (string): the Agora project appid
- `callid` (string): the call id of the connected call
- `destination` (string): phone number or SIP URI to refer the call to. A
  `sip:` or `sips:` URI is referred as given. A phone number goes to the host
  the call is already with: the host that was dialled on an outbound call, the
  domain in the caller's `From` header on an inbound call. If that domain does
  not route calls, pass a SIP URI. On a call over TLS (ports 5081, 5091) a
  phone number is referred with `;transport=tls` in the Refer-To URI, so the
  new call stays on TLS; a SIP URI is used as given, so add `transport=tls`
  yourself when you need it. Whether the new call uses SRTP is up to the far end.
- `leg` (string) [optional]: accepted but has no effect

### Success Response Example
```json
{ "success":true }
```

### Failure Response Example
```json
{ "success":false, "reason":"call not found" }
```

### Error Code Responses
404  Not Found (callid not active)
500  Missing Parameters, or no result from the gateway

### Notes
SIP REFER outcome is up to the upstream provider — success here means the
gateway sent the REFER, not that it was accepted or that the new leg was
answered. The gateway ends its leg once the REFER is sent, so **a refused
REFER still ends the call**. Either way the call's webhook events finish with
`agora_bridge_end`, then `call_hangup`.

## Hold Media <a name="holdmedia"></a>
What a SIP caller hears and sees while nobody else is in the Agora channel: by default music and a ringing
phone picture. Upload your own audio and a picture or a video once, then name it on a call with `hold_media_id`
([Inbound PSTN](#inbound), [Outbound PSTN](#outbound), [Inbound SIP](#inboundsip) or your
[lookup reply](#calllookup)). It plays whenever nobody else is in the channel: from the moment the call joins
until another user joins, and again from 3 seconds after the last other user leaves (so a call your app ends just
after its last user leaves hears no burst of music). A video caller sees the picture whenever no camera is forwarded
to it; a video plays only while the caller is alone in the channel, from its start, looped.

Every action is a `POST` of a JSON body to `https://sipcm.agora.io/v1/api/hold_media`, with the same
`Authorization` header and `appid` as `/v1/api/pstn`. A set belongs to its `appid`: no other `appid` can see,
use or delete it.

### Upload
```json
{
  "action":"hold_media_upload",
  "appid":"your_appid_here",
  "audio":"<base64 of a WAV, MP3, Ogg, FLAC or M4A file>",
  "image":"<base64 of a PNG or JPEG file>",
  "video":"<base64 of an MP4, MOV or WebM file>"
}
```
- `audio` (string) [optional]: at most 10 MB. The first 120 seconds are used, played in a loop, at a voice-call
  level (about -23 LUFS) and 16 kHz. Callers on PSTN and many phones hear only up to 3.4 kHz: speech, piano and
  guitar come through, bass does not. Use only audio you have the rights to.
- `image` (string) [optional]: at most 5 MB, fitted into 640x480 (the rest dark). Video callers only.
- `video` (string) [optional]: at most 50 MB. Its first 60 seconds (whole seconds) are used, at 15 frames a second,
  fitted into 640x480, looped. Video callers only. Its soundtrack is the set's hold audio unless you also send `audio`
  (a video without sound: the default audio).
- At least one of the three; a picture or a video, not both (`400`). What you leave out stays the default for calls that
  name this set. Storage is limited: an upload that does not fit is refused (`409`).

*Status Code*: `200 OK`
```json
{ "hold_media_id":"hm_0f1e2d3c4b5a69788796", "status":"processing", "created":"2026-11-27T19:30:00.000Z" }
```
It is prepared within seconds and then copied to every gateway. Name it on calls once its status is `ready`.

### Status, list and delete
```json
{ "action":"hold_media_status", "appid":"your_appid_here", "hold_media_id":"hm_0f1e2d3c4b5a69788796" }
{ "action":"hold_media_list", "appid":"your_appid_here" }
{ "action":"hold_media_delete", "appid":"your_appid_here", "hold_media_id":"hm_0f1e2d3c4b5a69788796" }
```
A status (also each item of `{"items":[...]}` for a list):
```json
{
  "hold_media_id":"hm_0f1e2d3c4b5a69788796",
  "status":"ready",
  "created":"2026-11-27T19:30:00.000Z",
  "audio_seconds":20,
  "image":"640x480",
  "gateways":{ "with_it":4, "reporting":4 }
}
```
- `status`: `processing`, `ready` or `failed` (then `error` says why, for example a file that is not audio, a
  picture or a video). Upload again after a failure.
- A set with a video shows `"video":"640x480"` and `"video_seconds"` (how much of it plays) in place of `image`.
- `gateways`: how many of the gateways reporting now have every ready set. A gateway that has not got this
  one yet plays the default to its calls: no call ever waits for it.
- Delete answers `{"deleted":true}`; calls that name it afterwards are refused (`400`), or, from a lookup reply,
  get the default.

### Errors
- `400` `{"error":"..."}`: a missing or unusable field; `audio`/`image` not base64 or too large
- `401` as `/v1/api/pstn`; `404` no such `hold_media_id` for this `appid`
- `409` already 20 sets for this `appid`, or the storage is full: delete one first
- `413` the request is over 90 MB
- `429` two uploads of this `appid` are still being prepared: try again in a minute

## Webhook Events <a name="webhooks"></a>

When you provide a `webhook_url` parameter (in outbound, inbound and inboundsip requests, or in PIN lookup responses), the SIP gateway will send HTTP POST requests to your endpoint with call lifecycle events.

### Events

These webhook events fire for any call regardless of how it was initiated (HTTP API or SDK over WebSocket). An SDK client that sets no `webhook_url` receives them over its WebSocket connection, including `call_hangup` for a call the client ended itself.

| Event | When fired | Direction |
|-------|-----------|-----------|
| [`call_initiated`](#1-call_initiated) | API received the call request (outbound) or PIN lookup succeeded (inbound) | outbound, inbound |
| [`call_ringing`](#2-call_ringing) | One second after the request, if the call is not yet answered or failed (a timer, not the SIP `180`/`183`: a fast call has none) | outbound |
| [`call_answered`](#3-call_answered) | Remote party answered | outbound |
| [`agora_bridge_start`](#4-agora_bridge_start) | Audio bridge to Agora RTC starting, after the service confirmed the call's start; the join may still be in progress or fail (on re-bridge: includes `rebridge:true`, `previous_channel`, `previous_uid`) | outbound, inbound |
| [`dtmf_received`](#dtmf_received) | DTMF digit detected on the PSTN leg, or echoed after `/send_dtmf` | outbound, inbound |
| [`agora_bridge_end`](#5-agora_bridge_end) | Agora RTC session ended, including on [Unbridge](#unbridge) (on re-bridge: includes `rebridge:true`, `segment_billsec`) | outbound, inbound |
| [`agora_bridge_failed`](#agora_bridge_failed) | Re-bridge destination-join failed (also a channel switch through [Bridge](#bridge)); SIP leg stays up; `call_hangup` is NOT emitted | outbound, inbound |
| [`call_hangup`](#6-call_hangup) | Call ended (sent when the gateway ends a call it set up, once a `webhook_url` is known for the call, but not guaranteed: see below; does NOT fire on re-bridge) | outbound, inbound |

**Outbound flow**: `call_initiated` → `call_ringing` → `call_answered` → `agora_bridge_start` → `agora_bridge_end` → `call_hangup`. `call_initiated` and `call_ringing` are sent independently of the others (see [Delivery Semantics](#delivery-semantics)), so `call_ringing` may be missing or arrive late.

**Inbound flow**: `call_initiated` → `agora_bridge_start` → `agora_bridge_end` → `call_hangup`

**Outbound call never answered**: `call_initiated` → `call_ringing` → `call_hangup` with an empty `callid`.

**Inbound call ended during the greeting** (for example by [Cancel Call](#cancelcall)): sends no `agora_bridge_start` and no `agora_bridge_end`; it still gets `call_hangup`.

**Inbound call rejected at lookup**: no events, because no `webhook_url` is known for it. One exception: a lookup answer with `"video": false` that refuses a video call (SIP `488`) sends `call_hangup` to the answer's `webhook_url`, with no `call_initiated` or bridge events.

**Unbridge and Bridge**: `agora_bridge_end` on [Unbridge](#unbridge) → `agora_bridge_start` on the next [Bridge](#bridge).

**Re-bridge** (mid-call channel switch via [Re-bridge](#rebridge)): inserts
a labelled segment-boundary pair into either flow:
`agora_bridge_end{rebridge:true, segment_billsec}` (old channel) →
`agora_bridge_start{rebridge:true, previous_channel, previous_uid}` (new
channel). Same `callid` throughout. `call_hangup` is **not** emitted on
re-bridge. On destination-join failure, `agora_bridge_failed` fires and
the SIP leg stays up.

`dtmf_received` is asynchronous — it can fire any time between `call_answered` / `agora_bridge_start` and `call_hangup`.

**`call_hangup` is not guaranteed.** The gateway sends it when it ends a call it set up, but some failures send none, even with a `webhook_url`: an outbound request refused before dialling (a value outside [Value formats](#formats)), a dial command that fails to run, or a failure of the gateway itself. Delivery is best effort and not retried. Do not rely on it alone to close your records: also use the API's answer and your own timeouts.

### Common Event Fields

All webhook events include these base fields:

| Field | Type | Description |
|-------|------|-------------|
| `event` | string | Event type identifier (e.g., "call_initiated", "call_hangup") |
| `callid` | string | FreeSWITCH UUID for this call session (empty on outbound events before `call_answered`, and on `call_hangup` for an outbound call never answered) |
| `timestamp` | integer | Unix timestamp when event was generated |
| `uid` | string | Agora user ID (may be empty for early events) |
| `channel` | string | Agora channel ID (may be empty for early events) |
| `to` | string | Destination phone number, as dialled |
| `from` | string | Caller ID / origination number, as supplied |
| `direction` | string | Call direction: "inbound" or "outbound" |
| `appid` | string | Agora App ID (may be empty if not provided) |
| `video` | boolean | `true` for a call on the video entrypoints (5090/5091), voice-only calls there included; `false` for a call on the voice entrypoints (5080/5081) |

Exceptions: `to` and `from` are not sent on `dtmf_received`, on `agora_bridge_failed`, or on the `rebridge:true` events; the last two also omit `direction`, as does the `dtmf_received` that follows `/send_dtmf`.

The `token` value passed in the initiating API call is **deliberately never included** in webhook payloads, so the webhook channel cannot be used to leak channel-join credentials.

### Outbound Call Event Sequence

**Successful call flow**: `call_initiated` → `call_ringing` → `call_answered` → `agora_bridge_start` → `agora_bridge_end` → `call_hangup`

#### 1. call_initiated

Sent when the API receives the call request (Node.js layer). `callid` is empty at this point.

```json
{
  "event": "call_initiated",
  "callid": "",
  "timestamp": 1736953200,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "appid": "abc123def456"
}
```

#### 2. call_ringing

Sent by a timer 1 second after the request if the call has not been answered or failed by then, whatever the far end sends (it is not driven by SIP `180`/`183`). A call that completes within the second has none. `callid` is still empty.

```json
{
  "event": "call_ringing",
  "callid": "",
  "timestamp": 1736953201,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "appid": "abc123def456"
}
```

#### 3. call_answered

Sent when the PSTN call is answered. First event with actual `callid`.

```json
{
  "event": "call_answered",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953205,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "appid": "abc123def456"
}
```

#### 4. agora_bridge_start

Sent when the audio bridge to Agora RTC starts, after the prompt (if any) and once the service has confirmed the call's start. The join may still be in progress, or fail.

```json
{
  "event": "agora_bridge_start",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953210,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "appid": "abc123def456",
  "sdk_options": "%7B%22rtc.client_type%22%3A%2271%22%7D"
}
```

**Additional field**: `sdk_options` - the call's SDK options, URL-encoded on outbound calls (decode before parsing); empty when none. Not sent on the `rebridge:true` events.

#### 5. agora_bridge_end

Sent when Agora RTC session ends normally.

```json
{
  "event": "agora_bridge_end",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953275,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "appid": "abc123def456"
}
```

#### 6. call_hangup

Sent when the call ends, but not guaranteed (see [Events](#events)). An outbound call that was never answered sends it with an empty `callid`.

```json
{
  "event": "call_hangup",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953276,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "to": "+447712886300",
  "from": "+441473943851",
  "direction": "outbound",
  "hangup_cause": "NORMAL_CLEARING",
  "duration": "75",
  "billsec": "70",
  "sip_disposition": "recv_bye",
  "sip_response_code": "",
  "sip_response_phrase": "",
  "call_status": "answered",
  "appid": "abc123def456"
}
```

**Additional fields**:
- `hangup_cause` - FreeSWITCH cause (e.g., `NORMAL_CLEARING`, `USER_BUSY`, `NO_ANSWER`, `CALL_REJECTED`)
- `duration` - Total call duration in seconds, as a string
- `billsec` - Seconds since the SIP leg was answered, as a string. It includes the prompt, greetings and time without an Agora bridge: it is not time in the Agora channel (for that, use the segments: `agora_bridge_start`/`agora_bridge_end` and `segment_billsec`)
- `sip_disposition` - SIP hangup disposition (e.g., `recv_bye`, `send_bye`)
- `sip_response_code` - SIP response code that ended the call (empty if none)
- `sip_response_phrase` - SIP response phrase (empty if none)
- `call_status` - Outcome: `answered`, `busy`, `no_answer`, `unavailable`, `declined`, `forbidden`, `not_found`, `cancelled`, `incompatible`, `rejected` or `failed`
- `sip_failure` (optional, an outbound call that was never answered) - the same object as in the API's failure response

### Inbound Call Event Sequence

**Successful call flow**: `call_initiated` → `agora_bridge_start` → `agora_bridge_end` → `call_hangup`

#### 1. call_initiated

Sent after PIN lookup succeeds. First webhook event for inbound calls.

```json
{
  "event": "call_initiated",
  "callid": "a1b2c3d4-5678-90ef-1234-567890abcdef",
  "timestamp": 1736953115,
  "uid": "54321",
  "channel": "agora_xyz789",
  "to": "7373",
  "from": "benweekes",
  "direction": "inbound",
  "appid": "xyz789abc123",
  "pin": "1234",
  "sip_headers": { "X-Session-Id": "abc" }
}
```

**Additional fields**:
- `pin` - The PIN that was entered by user (`"0000"` on a DID not configured for PIN prompts, the address digits on an inbound SIP address, empty on a `direct_` number)
- `sip_headers` (object) - Custom `X-*` headers
  captured on the inbound `INVITE`. String-valued, one value per name.
  Empty object `{}` when no custom headers were on the wire. Mirrors the field delivered in the
  [Inbound Call Lookup](#calllookup) webhook body — same data, different
  delivery point.

#### 2. agora_bridge_start

Sent when the audio bridge to Agora RTC starts. The join may still be in progress.

```json
{
  "event": "agora_bridge_start",
  "callid": "a1b2c3d4-5678-90ef-1234-567890abcdef",
  "timestamp": 1736953115,
  "uid": "54321",
  "channel": "agora_xyz789",
  "to": "7373",
  "from": "benweekes",
  "direction": "inbound",
  "appid": "xyz789abc123",
  "sdk_options": "{\"audioProfile\":1,\"audioScenario\":1}"
}
```

**Additional field**: `sdk_options` - the SDK options as your request or lookup answer gave them (a JSON string). On a later [Bridge](#bridge) after an Unbridge it is URL-encoded (decode before parsing). Not sent on the `rebridge:true` events.

#### 3. agora_bridge_end

Sent when Agora RTC session ends normally.

```json
{
  "event": "agora_bridge_end",
  "callid": "a1b2c3d4-5678-90ef-1234-567890abcdef",
  "timestamp": 1736953245,
  "uid": "54321",
  "channel": "agora_xyz789",
  "to": "+441473943851",
  "from": "+447712886300",
  "direction": "inbound",
  "appid": "xyz789abc123"
}
```

#### 4. call_hangup

Sent when the call ends, once a `webhook_url` is known for the call, which for inbound calls means after a successful lookup; not guaranteed (see [Events](#events)). A call rejected at lookup sends no events (a call refused with `488` after a `"video": false` answer sends only `call_hangup`). `uid` and `channel` are empty if the call ended while unbridged.

```json
{
  "event": "call_hangup",
  "callid": "a1b2c3d4-5678-90ef-1234-567890abcdef",
  "timestamp": 1736953246,
  "uid": "54321",
  "channel": "agora_xyz789",
  "to": "+441473943851",
  "from": "+447712886300",
  "direction": "inbound",
  "hangup_cause": "NORMAL_CLEARING",
  "duration": "145",
  "billsec": "131",
  "sip_disposition": "send_bye",
  "appid": "xyz789abc123"
}
```

**Additional fields**:
- `hangup_cause` - FreeSWITCH hangup cause
- `duration` - Total call duration in seconds, as a string
- `billsec` - Seconds since the call was answered, as a string, greeting and time without an Agora bridge included (not time in the Agora channel)
- `sip_disposition` - SIP hangup disposition

### Asynchronous Events

#### dtmf_received

Sent whenever a DTMF digit is detected on the PSTN/SIP leg of the call. Also fired once when digits are pushed onto the leg via the `/send_dtmf` API, so a client that sends DTMF will see its own digits echoed back as a webhook event. Fires for both inbound and outbound calls, any time between `agora_bridge_start` and `call_hangup`; on outbound calls, digits pressed before the bridge starts (for example during the beep) can also come before `agora_bridge_start`, through the per-call queue. Digits pressed during the bridge and the `/send_dtmf` echo are sent outside the per-call queue (see [Delivery Semantics](#delivery-semantics)). The digits come from RFC 4733 telephone events or SIP INFO (see [SIP Entrypoints](#sipentry)); in-band tones are not detected.

```json
{
  "event": "dtmf_received",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953220,
  "uid": "43455",
  "channel": "agora_iok2rg",
  "direction": "outbound",
  "appid": "abc123def456",
  "video": false,
  "digits": "1"
}
```

**Additional field**: `digits` - The DTMF digit detected, a single character (`0`-`9`, `*`, `#`, `A`-`D`) per event. On the `/send_dtmf` echo, the whole string that was sent.

#### agora_bridge_failed

Sent when a [Re-bridge](#rebridge) destination-join fails, or the same
failure on a channel switch through [Bridge](#bridge). The SIP leg is
kept up; the call remains active. `call_hangup` is NOT emitted as a result
of this failure. **The call has no active Agora bridge at this point**
(re-bridge is break-before-make) — recover with [Bridge](#bridge) to open
a new Agora session on the same `callid`, or [End Call](#endcall).

```json
{
  "event": "agora_bridge_failed",
  "callid": "3636eaab-7dfe-4030-8b06-a7d0ff464360",
  "timestamp": 1736953220,
  "uid": "123",
  "channel": "agora_new_channel",
  "appid": "abc123def456",
  "video": false,
  "rebridge": true,
  "reason": "join failed",
  "detail": "invalid_token"
}
```

**Additional fields**:
- `rebridge` - always `true` on this event.
- `reason` - always `join failed` on this event.
- `detail` - the cause (e.g. `invalid_token`, `token_expired`, `connect_timeout`, `no_bridge_response`).

### Signed webhooks <a name="signed-webhooks"></a>

Signing is optional: we set it up on request for your App ID, a number (DID) or a SIP domain. The lifecycle events of a signed call, and signed [lookup](#calllookup) requests, carry two headers:

- `Agora-Signature-V2`: HMAC-SHA256 of the request body, in lowercase hex
- `Agora-Signature`: HMAC-SHA1 of the same body, in lowercase hex

The HMAC key is the signing secret we give you, used as text (its UTF-8 bytes: do not hex-decode it). Compute the HMAC over the raw body bytes exactly as received, before parsing or re-serializing the JSON, and compare it with the header; check it before you act on the request. Signed events and lookups also carry `event_id` (a UUID) and `notify_ms` (when it was sent, in Unix milliseconds): use them to reject repeats and stale requests. Events of unsigned calls do not have these fields, but a signed call whose key the gateway has lost can send its events with them and without the signature headers: their presence proves nothing, so on a signed integration require and verify the signature headers.

On a signed account:
- [Outbound PSTN](#outbound), [Inbound PSTN](#inbound) and [Inbound SIP](#inboundsip) need an `https://` `webhook_url`: an `http://` one is refused with `400` `{"error":"webhook_url must be https for a signed account"}`.
- A signed lookup's answer with an `http://` `webhook_url` is accepted, but that URL is dropped: the call goes ahead and sends no lifecycle events.
- Outbound PSTN can answer `503` `{"error":"no gateway that can sign this call is available"}`: retry.

### Webhook Endpoint Requirements

Your webhook endpoint should:
- Accept HTTP POST requests with JSON body
- Return `200 OK` status
- Respond quickly (< 2 seconds recommended): a slow response holds back that call's later events
- Tolerate gaps: events are not retried (see below)

### Delivery Semantics

- **Fire-and-forget.** The gateway sends each webhook in the background and does not block call processing on the response.
- **In order, one at a time, per call.** `call_answered`, `agora_bridge_start`, `agora_bridge_end`, `call_hangup` and inbound `call_initiated` go through a queue per call: each is sent after the one before it has been answered or has timed out, so `agora_bridge_end` arrives before `call_hangup`. A slow or dead endpoint delays only that call's later events, by up to 5 seconds per event. Other calls are not affected.
- **Outside the queue.** These are sent independently and can overlap or overtake queued events: `dtmf_received` for digits pressed during the bridge or echoed after `/send_dtmf` (digits pressed before an outbound call's bridge go through the queue), `call_initiated` and `call_ringing` on outbound calls, `call_hangup` on an outbound call never answered, and the `rebridge:true` and `agora_bridge_failed` events. Compare `timestamp` (whole seconds) if order matters.
- **Timeouts.** 2 second connect timeout, 5 second maximum total timeout. Events outside the queue, other than digits pressed during the bridge, use a single 5 second timeout.
- **No retries.** After a non-200 response, a timeout, or a TCP error the event is **not** redelivered. Make sure `call_hangup` consumers tolerate occasional gaps.
- **No `token` ever included.** The Agora RTC token passed in the initiating API call is intentionally stripped from all webhook payloads.

## SIP Entrypoints <a name="sipentry"></a>

Each region has two pairs of ports:

- **Voice (5080, 5081):** audio only. The gateway transcodes the audio between your SIP codec and Agora. A video offer on these ports is answered with audio only. A call's connection to the Agora channel ends after one hour (an outbound call's `timeout`), and the call with it.
- **Video + Voice (5090, 5091):** video calls, and voice-only calls too. Video passes through without transcoding when the Agora side publishes the same codec, and so does Opus audio with 20 ms packets; G.711, G.722 and other Opus packet times are transcoded. With several users in the channel the caller hears them mixed and sees them in a grid (see [WEB-CODEC-MATCHING.md](WEB-CODEC-MATCHING.md)).

These apply to every region below:

- **Admission:** a call is accepted when it comes from an IP address on your account's allowlist, or when it is addressed to a SIP domain provisioned for you (the host of the Request-URI); other calls get SIP `403`. `direct_` addresses are accepted only from an allowlisted address. By default, a source that is not on the allowlist and whose calls the gateway refuses with `403` or `404` (for example, lookups that deny them) five times, each within ten minutes of the one before, then has its new calls ignored for 24 hours; the entrypoint's own `403` (for example, for a domain that is not provisioned) does not count, and requests within calls already up still pass.
- **Audio codecs:** Opus, G.722, PCMU and PCMA.
- **Video codecs:** H.264, VP8 and AV1. On video entrypoints the gateway passes video and audio through, so the browser must publish the SIP client's codecs: see [Video SIP calls: match the SIP side's codecs](WEB-CODEC-MATCHING.md). H.264 devices should use packetization mode 1 with SPS/PPS in band (mode 0 is not reliably supported, mode 2 not at all), and send keyframes on RTCP PLI/FIR requests. Only the first video line of an offer is used: a second (content) video line and BFCP are declined, so a room system cannot share content.
- **DTMF:** RFC 4733 telephone events, or SIP INFO with `application/dtmf-relay` or `application/dtmf`; in-band tones are not detected. Use one method: a device that sends each key both ways can produce each digit twice.
- **Media encryption:** SRTP with SDES keys (`a=crypto`) is available on all entrypoints in every region (Europe, USA and Asia). It is optional: it is used when your device offers it (TLS signalling alone does not turn it on), and we recommend it together with TLS signalling (ports 5081 and 5091), which keeps the SRTP keys in the SDP protected. DTLS-SRTP is not supported. After a re-INVITE a device must carry on its SRTP stream, or change its key or SSRC: restarting its packet index under the same key and SSRC stops the media.
- **Timers:** SIP session timers, when used, must be at least 120 seconds, and the refresher must refresh the session: a device can use UPDATE or re-INVITE; when the gateway is the refresher, it sends a re-INVITE at half the interval. On the video entrypoints a call with no media for 300 seconds ends (1800 seconds while on hold).

**Your own SIP domain, without a port or `;transport=tls`:** point your domain at us and let DNS carry the port, so
callers dial a short address such as `sips:user@sip.example.com`:

| Record | Name | Value |
|---|---|---|
| CNAME | `sip.example.com` | the entrypoint's name (e.g. `sip.usa.lb.01.agora.io`) |
| SRV | `_sips._tcp.sip.example.com` | priority 0, weight 0, port 5091 (voice and video) or 5081 (voice only), target the entrypoint's name |

A caller then reaches TLS on the right port when it either dials `sips:` instead of `sip:` (TLS by its scheme, like
`https:`), or has TLS set as the transport for that account or trunk and dials `sip:user@sip.example.com`. A bare `sip:`
address on a device with no TLS setting means plain SIP on port 5060, which we do not accept. Some SIP clients rewrite a
`sips:` address to `sip:`; set TLS on the account there. For devices that dial a bare `sip:` address and do full DNS
lookups (most carriers), a NAPTR record (`SIPS+D2T` to `_sips._tcp.sip.example.com`) on the same name makes them choose
TLS; DNS allows no other record beside a CNAME, so the name then needs A records for the entrypoint's addresses instead.
Ask us to provision the domain first: TLS checks our certificate against your domain, and we add it once it resolves to us.

### Europe
**Region**: Europe

#### Voice

**Transport**: UDP, TCP
     `sip.eu.lb.01.agora.io:5080`

**Transport**: TLS
     `sip.eu.lb.01.agora.io:5081;transport=tls`

#### Video + Voice

**Transport**: UDP, TCP
     `sip.eu.lb.01.agora.io:5090`

**Transport**: TLS
     `sip.eu.lb.01.agora.io:5091;transport=tls`

### USA
**Region**: USA

#### Voice

**Transport**: UDP, TCP
     `sip.usa.lb.01.agora.io:5080`

**Transport**: TLS
     `sip.usa.lb.01.agora.io:5081;transport=tls`

#### Video + Voice

**Transport**: UDP, TCP
     `sip.usa.lb.01.agora.io:5090`

**Transport**: TLS
     `sip.usa.lb.01.agora.io:5091;transport=tls`

### Asia
**Region**: Asia

#### Voice

**Transport**: UDP, TCP
     `sip.as.lb.01.agora.io:5080`

**Transport**: TLS
     `sip.as.lb.01.agora.io:5081;transport=tls`

#### Video + Voice

**Transport**: UDP, TCP
     `sip.as.lb.01.agora.io:5090`

**Transport**: TLS
     `sip.as.lb.01.agora.io:5091;transport=tls`


## Agora Gateway IPs <a name="gatewayips"></a>

Please add the following IP addresses to any Access Control Lists which restrict outbound calls from Agora's SIP Gateway by IP addresses.

13.41.31.20/32      
3.9.67.24/32      
52.3.185.227/32      
52.9.29.181/32      
34.233.232.16/32      
3.142.129.19/32      
52.15.168.71/32      
3.150.139.106/32      
3.18.93.182/32      
13.40.252.243/32      
13.41.139.134/32      
13.204.36.207/32      
43.204.1.53/32      

## Configure Twilio <a name="configtwilio"></a>
Configure your own Twilio account to work with the Inbound and Outbound calling APIs above.

[Twilio Inbound](https://drive.google.com/file/d/1HK0vTP9pEsYLFaCP884uLw075qVvbVuv/view?usp=sharing)

[Twilio Outbound](https://drive.google.com/file/d/18XvvCLDhPkhbTJB1YC1JCjP5z9ZTWx06/view?usp=sharing)
