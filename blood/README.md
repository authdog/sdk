# Authdog Blood SDK

Official [Blood](https://blood-lang.org) SDK for Authdog authentication and user management.

## Installation

Add this to your `package.blood`:

```blood
Package {
    name: "app"
    entry: "app.main"
    toolchain: "0.0.28"
    deps: [
        Dep {
            name: "authdog"
            source: .Git { url: "https://github.com/authdog/sdk", branch: "main", path: "blood" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

`caps` and `grants` are the permissions Blood asks you to approve. They are the ones the `http`
package needs; the SDK adds none. Run `blood pkg lock` once; `package.lock` then pins the commit. `blood pkg update` moves it.

Tested with Blood 0.0.28. The SDK depends only on Blood's `http` package. Your app chooses the TLS
implementation: the examples here use `tls.awslc`.

## Usage

```blood
/// Prints the user behind the access token in `AUTHDOG_ACCESS_TOKEN`.
pub fn main() fails { std.sys.IoError } {
    provide { http.Client.Host, tls.awslc.Sys, tls.awslc.Live } {
        if std.sys.Env.var_non_empty("AUTHDOG_ACCESS_TOKEN") is .Some(token) {
            std.sys.Stdio.write_out("${describe(token)}\n")?
        } else {
            std.sys.Stdio.eprintln("Set AUTHDOG_ACCESS_TOKEN to a user's access token.")
        }
    }
}

fn describe(access_token: str) -> str needs { http.Client } {
    let client = authdog.Client.new(.{ base_url: "https://api.authdog.com" })
    try {
        let user = client.user_info(access_token)?.user
        "Signed in as ${user.display_name ?? user.user_name} (${user.id})"
    } catch {
        authdog.Error.Authentication { .. } => "Not signed in",
        // The API also answers 404 when no user matches the token.
        authdog.Error.Api { status: .Some(404), .. } => "Not signed in",
        authdog.Error.Api { message, .. } => "API error: $message",
        authdog.Error.Parse { message } => message.clone(),
    }
}
```

Run it from this directory:

```bash
AUTHDOG_ACCESS_TOKEN=... blood run authdog_example.main
```

The client holds settings only. The connection comes from the `http.Client` you provide, so there is
nothing to close. `base_url` is required. `timeout_ms` limits the whole request and defaults to 10
seconds.

`GET /v1/userinfo` always sends `Authorization: Bearer <access-token>`. A configured `api_key` does
not replace that header.

It accepts tokens from every Authdog environment. If you use `user_info` to protect a server, compare
`user.environment_id` with your own environment ID.

## Management API

Set `api_key`, then call the function for the resource:

```blood
let client = authdog.Client.new(.{ base_url: "https://api.authdog.com", api_key: .Some(api_key.clone()) })

for tenant in authdog.tenants.list(client, .{})?.tenants {
    std.sys.Stdio.eprintln("${tenant.name} (${tenant.id})")
}

let found = authdog.users.search(client, "ten_1", "env_1", .{ q: .Some("ada"), limit: .Some(10) })?
```

Request bodies are JSON text. Lists of organizations, tenants, users and groups are typed; most other
results are `std.json.Value`.

`client.health()` plus `organizations`, `tenants`, `projects`, `environments`, `users`, `groups`,
`rbac`, `audit`, `events`, `webhooks`, `notification_channels`, `service_accounts`,
`personal_access_tokens`, `api_secrets`, `authzen`, `scim`, `hris`, `mcp`, `otel`, `oidc_clients`,
`actions`, `addons`, `billing`, `settings`, `elevate`, `email_providers`, `feature_flags`, `forms`,
`provisioning_tokens`, `impersonation`, `portal`, `security`, `threats`, `vanity_domains`,
`widgets`, `sms_providers`, and `connected_apps` wrap Waves 1–5 of the public API. See
`specs/004-api-parity/`. For any other path, use `client.request` or `client.request_as<T>`.

`environment_secret`, `scim_token`, and `hris_token` are optional settings: the AuthZEN/MCP runtime,
SCIM, and HRIS Bearers. AuthZEN discovery is unauthenticated.

## Errors

| Error | When |
|-------|------|
| `Authentication { message }` | HTTP 401 |
| `Api { status, message }` | Other HTTP failures; `status` is `.None` when no response arrived |
| `Parse { message }` | A successful response whose body is not the expected JSON |

`err.message()` and `err.status()` work on every variant.

For an invalid token, `GET /v1/userinfo` can answer 404 instead of 401. Treat both as not signed in.

## Testing your app

Provide `http.Client.Stub` instead of `http.Client.Host`, and no request leaves the test:

```blood
test "the API is up" {
    provide { http.Client.Stub(.empty()) } {
        http.ClientStubCtrl.on_get("/v1/health", 200, r#"{"ok":true}"#)
        assert authdog.Client.new(.{ base_url: "https://api.authdog.com" }).health()?.ok
    }
}
```

## Development

```bash
blood check
blood test
blood lint
blood build example/main.blood -o .blood/example
```

Or from the repo root: `moon run blood:test`.

## License

MIT License - see [LICENSE](../LICENSE) for details.
