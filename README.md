# rust-common

Helpers shared by MyJetTools services and apps: time zones, country and phone codes, User-Agent parsing and more.

## Custom User-Agent

An app that sets its own User-Agent must write `DeviceType` and `Os` into it. This is how a service tells our app from a browser and knows which device and system it runs on.

```text
MyApp/1 (Device=iPhone; DeviceType=Mobile; Model=iPhone14,3; Os=iOS; OsVersion=27.2.1; App=com.example.app)
```

| Key | Required | Value |
| --- | --- | --- |
| `DeviceType` | **yes** | `Mobile`, `Tablet` or `Desktop`. Without it the string is read as a browser's and `Os` is ignored. |
| `Os` | **yes** | `iOS`, `iPadOS`, `macOS`, `Android`, `Windows` or `Linux`. |
| `Device` | no | The device: `iPhone`, `Mac`, `samsung SM-S921B`. |
| `Model` | no | Its model: `iPhone14,3`. |
| `OsVersion` | no | The version of the system: `27.2.1`. |
| `App` | no | The id of the app: `com.example.app`. |

`MyApp` is the name of the product. `1` is the version of this format, not of the app. An app may add keys of its own, the library skips them.

- Write the keys, and the values of `DeviceType` and `Os`, exactly as in the table.
- Separate the pairs with `; ` and put them all in one pair of parentheses right after the product.
- A value must not contain `;`, `(`, `)`, `=`, `\` or anything that is not printable ASCII. Replace each such character with `_`.
- Leave out an optional key that has no value.
- A WebView app keeps the string of the WebView and adds its own at the end:

```text
Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 MyApp/1 (Device=iPhone; DeviceType=Mobile; Os=iOS; App=com.example.app)
```

### Reading it

Use `UserAgentString`, feature `user_agent`. For our app:

- `is_app()` is `true` and `get_browser()` is `None`;
- `get_device_type()` and `get_platform_brand()` answer from `DeviceType` and `Os`. If the value is not one from the table, the answer is guessed from the words of the whole string, as it is for a browser.
