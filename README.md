# Kasdoor Go SDK

<p align="center">
  <a href="#badge">
    <img alt="semantic-release" src="https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg">
  </a>
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/actions/workflows/ci.yml">
    <img alt="GitHub Workflow Status (branch)" src="https://img.shields.io/github/actions/workflow/status/kasdoor/kasdoor-go-sdk/ci.yml?branch=master">
  </a>
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/releases/latest">
    <img alt="GitHub Release" src="https://img.shields.io/github/v/release/kasdoor/kasdoor-go-sdk.svg">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/actions/workflows/ci.yml">
    <img alt="golangci-lint" src="https://github.com/kasdoor/kasdoor-go-sdk/actions/workflows/ci.yml/badge.svg">
  </a>
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/blob/master/LICENSE">
    <img src="https://img.shields.io/github/license/kasdoor/kasdoor-go-sdk?style=flat-square" alt="license">
  </a>
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/issues">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues/kasdoor/kasdoor-go-sdk?style=flat-square">
  </a>
  <a href="#">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/kasdoor/kasdoor-go-sdk?style=flat-square">
  </a>
  <a href="https://github.com/kasdoor/kasdoor-go-sdk/network">
    <img alt="GitHub forks" src="https://img.shields.io/github/forks/kasdoor/kasdoor-go-sdk?style=flat-square">
  </a>
  <a href="https://discord.gg/5rPsrAzK7S">
    <img alt="Kasdoor" src="https://img.shields.io/discord/1022748306096537660?style=flat-square&logo=discord&label=discord&color=5865F2">
  </a>
</p>

Kasdoor Go SDK is the official Go client library for [Kasdoor](https://kasdoor.ai/), which allows you to easily integrate Kasdoor authentication and authorization into your Go applications. This SDK provides a comprehensive set of APIs to interact with Kasdoor server, enabling you to manage users, organizations, applications, roles, permissions, and much more.

## 📋 Table of Contents

- [Features](#-features)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Authentication](#-authentication)
- [Resource Management](#-resource-management)
- [API Reference](#-api-reference)
- [Examples](#-examples)
- [Documentation](#-documentation)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

- **OAuth 2.0 Authentication**: Complete OAuth 2.0 flow implementation with token refresh
- **User Management**: Create, read, update, and delete users with comprehensive profile support
- **Organization Management**: Manage organizations and organizational structures
- **Role-Based Access Control (RBAC)**: Full support for roles, permissions, and policies
- **Resource Management**: Manage applications, certificates, providers, and more
- **Session Management**: Handle user sessions and authentication states
- **Multi-Factor Authentication (MFA)**: Support for TOTP and other MFA methods
- **Email & SMS**: Send verification codes and notifications
- **Payment & Subscriptions**: Handle user payments and subscription management
- **Webhook Support**: Configure and manage webhooks for event notifications
- **Global and Client-Specific Configuration**: Flexible configuration options

## 📦 Installation

To install the Kasdoor Go SDK, you need Go 1.23 or higher. Run the following command in your Go project:

```bash
go get github.com/kasdoor/kasdoor-go-sdk@latest
```

Then import the SDK in your Go files:

```go
import "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
```

## 🚀 Quick Start

Here's a minimal example to get you started with Kasdoor Go SDK:

```go
package main

import (
    "fmt"
    "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
)

func main() {
    // Initialize the SDK with your Kasdoor instance configuration
    kasdoorsdk.InitConfig(
        "http://localhost:8000",           // endpoint
        "CLIENT_ID",                        // clientId
        "CLIENT_SECRET",                    // clientSecret
        "CERTIFICATE_CONTENT",              // certificate (x509 format)
        "my-organization",                  // organizationName
        "my-application",                   // applicationName
    )

    // Get all users
    users, err := kasdoorsdk.GetUsers()
    if err != nil {
        panic(err)
    }
    
    fmt.Printf("Found %d users\n", len(users))
}
```

## ⚙️ Configuration

The SDK requires six configuration parameters. You can configure the SDK in two ways:

### Method 1: Global Configuration

Initialize once and use throughout your application:

```go
kasdoorsdk.InitConfig(endpoint, clientId, clientSecret, certificate, organizationName, applicationName)

// Then use SDK functions directly
users, err := kasdoorsdk.GetUsers()
token, err := kasdoorsdk.GetOAuthToken(code, state)
```

### Method 2: Client-Specific Configuration

Create multiple clients with different configurations:

```go
client1 := kasdoorsdk.NewClient(endpoint, clientId, clientSecret, certificate, organizationName, applicationName)
users, err := client1.GetUsers()

client2 := kasdoorsdk.NewClient(endpoint2, clientId2, clientSecret2, certificate2, organizationName2, applicationName2)
users2, err := client2.GetUsers()
```

### Configuration Parameters

| Parameter        | Required | Description                                                  |
|------------------|----------|--------------------------------------------------------------|
| endpoint         | Yes      | Kasdoor server URL (e.g., `http://localhost:8000`)          |
| clientId         | Yes      | Application client ID from Kasdoor                           |
| clientSecret     | Yes      | Application client secret from Kasdoor                       |
| certificate      | Yes      | x509 certificate content of your application (PEM format)    |
| organizationName | Yes      | Organization name in Kasdoor                                 |
| applicationName  | Yes      | Application name in Kasdoor                                  |

### Getting Configuration Parameters from Kasdoor

1. **endpoint**: Your Kasdoor server URL
2. **clientId** and **clientSecret**: Found in your application settings in Kasdoor admin panel
3. **certificate**: Copy the certificate content from your application's "Cert" field (must be in x509 PEM format)
4. **organizationName**: The organization that owns your application
5. **applicationName**: Your application's name in Kasdoor

### Customizing HTTP Client

You can customize the HTTP client used by the SDK to configure network behavior such as timeouts, proxies, or custom transport settings. This is particularly useful in restricted network environments or when you need specific connection parameters.

Use the `SetHttpClient()` function to provide a custom HTTP client:

```go
import (
    "net/http"
    "time"
    "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
)

// Create a custom HTTP client
httpClient := &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
        // Add proxy settings if needed
        // Proxy: http.ProxyFromEnvironment,
    },
}

// Set the custom HTTP client before making any API calls
kasdoorsdk.SetHttpClient(httpClient)

// Now all SDK operations will use your custom HTTP client
token, err := kasdoorsdk.GetOAuthToken(code, state)
```

**Note**: Call `SetHttpClient()` before initializing the SDK configuration or making any API calls to ensure all operations use your custom client.

### Custom HTTP Headers

You can add custom HTTP headers to all API requests by directly accessing the `CustomHeaders` field. This is useful for:
- Setting localized error messages with `Accept-Language`
- Adding custom tenant identifiers
- Including trace IDs for debugging
- Passing application-specific metadata

```go
// Create a client
client := kasdoorsdk.NewClient(endpoint, clientId, clientSecret, certificate, organizationName, applicationName)

// Set custom headers by directly modifying the public field
client.CustomHeaders = map[string]string{
    "Accept-Language": "de",
    "X-Tenant-ID":     "tenant-123",
    "X-Trace-ID":      "trace-abc-123",
}

// Or add individual headers
client.CustomHeaders["X-API-Version"] = "v2"

// Now all API calls will include these headers
users, err := client.GetUsers()

// Clear all custom headers
client.CustomHeaders = make(map[string]string)
```

**Note**: Custom headers will override any existing headers with the same name, except for `Content-Type` and `Authorization` headers which are managed by the SDK.

## 🔐 Authentication

### OAuth 2.0 Flow

The SDK provides complete OAuth 2.0 authentication flow support.

#### Step 1: Redirect User to Kasdoor Login

Direct users to your Kasdoor login page:

```
https://your-kasdoor-instance.com/login/oauth/authorize?client_id=CLIENT_ID&response_type=code&redirect_uri=REDIRECT_URI&scope=read&state=STATE
```

#### Step 2: Handle OAuth Callback

After successful authentication, Kasdoor redirects back to your application with `code` and `state` parameters:

```go
// Extract code and state from the callback URL
code := r.URL.Query().Get("code")
state := r.URL.Query().Get("state")

// Exchange code for access token
token, err := kasdoorsdk.GetOAuthToken(code, state)
if err != nil {
    panic(err)
}

// Parse the JWT token to get user information
claims, err := kasdoorsdk.ParseJwtToken(token.AccessToken)
if err != nil {
    panic(err)
}

// Store the access token in claims for future use
claims.AccessToken = token.AccessToken
```

#### Step 3: Store User Session

After getting user information, store it in your session:

```go
import "encoding/json"

data, err := json.Marshal(claims)
if err != nil {
    panic(err)
}
// Store in session (implementation depends on your session management)
session.Set("user", data)
```

### Token Refresh

Refresh an expired access token using the refresh token:

```go
newToken, err := kasdoorsdk.RefreshOAuthToken(refreshToken)
if err != nil {
    panic(err)
}
```

### Calling APIs With the User's Access Token

By default, the SDK calls the Kasdoor APIs as the application itself, i.e., it authenticates
with the client ID and client secret, so the calls have the application's (admin) permissions.

If you want to call the APIs on behalf of the signed-in user instead, use `WithAccessToken()`
with the access token returned by `GetOAuthToken()`. It returns a new client that sends the
`Authorization: Bearer <access_token>` header, so Kasdoor treats the request as being made by
that user, and the user's own permissions apply:

```go
token, err := kasdoorsdk.GetOAuthToken(code, state)
if err != nil {
    panic(err)
}

// Create a client that acts as the user who owns the access token
userClient := kasdoorsdk.WithAccessToken(token.AccessToken)

// Get the user of the access token, i.e., "who am I"
user, err := userClient.GetAccount()

// Any other API can be called in the same way
users, err := userClient.GetUsers()
```

The original client (or the global client) is not affected, so it's safe to create one such
client per incoming HTTP request. A client created by `NewClient()` works the same way:

```go
client := kasdoorsdk.NewClient(endpoint, clientId, clientSecret, certificate, organizationName, applicationName)
user, err := client.WithAccessToken(accessToken).GetAccount()
```

**Note**: a non-admin user can only access their own data. If an API returns a permission
error, the user simply isn't allowed to call it — use the application's client (without
`WithAccessToken()`) for admin operations.

### Timeouts and Cancellation

Use `WithContext()` to send the API requests with a `context.Context`, e.g., to cancel them
together with the incoming HTTP request or to set a deadline. Like `WithAccessToken()`, it
returns a new client and the original client is not affected:

```go
ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
defer cancel()

users, err := kasdoorsdk.WithContext(ctx).GetUsers()
if errors.Is(err, context.DeadlineExceeded) {
    // Kasdoor didn't answer in time
}

// It can be combined with WithAccessToken()
user, err := client.WithAccessToken(accessToken).WithContext(ctx).GetAccount()
```

### JWT Token Parsing

Parse and validate JWT tokens:

```go
claims, err := kasdoorsdk.ParseJwtToken(accessToken)
if err != nil {
    panic(err)
}

// Access user information
fmt.Printf("User: %s\n", claims.Name)
fmt.Printf("Email: %s\n", claims.Email)
fmt.Printf("Organization: %s\n", claims.Owner)
```

### Verify the MCP gateway identity token

When an MCP server in Kasdoor has an identity header configured (e.g. `X-Kasdoor-Identity`), the Kasdoor MCP gateway attaches a short-lived JWT describing the caller to every request it forwards. Verify it with the certificate of the MCP server's application, and pass the MCP server's URL as the audience:

```go
claims, err := kasdoorsdk.ParseMcpIdentityToken(r.Header.Get("X-Kasdoor-Identity"), "https://mcp.example.com/mcp")
if err != nil {
    http.Error(w, err.Error(), http.StatusUnauthorized)
    return
}

fmt.Printf("User: %s\n", claims.Subject)
fmt.Printf("Tool: %s, trace: %s\n", claims.Tool, claims.TraceId)
fmt.Printf("Groups: %v, roles: %v\n", claims.Groups, claims.Roles)
if claims.Act != nil {
    fmt.Printf("Acting agent: %s (%s)\n", claims.Act.Agent, claims.Act.ClientId)
}
```

A leading `Bearer ` is accepted, so the value of an `Authorization` header can be passed as is. The token is rejected if its signature is invalid, it has expired, its `tokenType` is not `mcp-identity`, or the audience doesn't match.

## 📦 Resource Management

The SDK provides comprehensive APIs to manage various resources in Kasdoor.

### Object Owner

Every object in Kasdoor is identified by an ID of the form `owner/name`, where the owner is
an organization (`role`, `group`, `user`, `product`, `ldap`, ...) or the built-in `admin` owner
(`organization`, `application`, `token`).

By default the SDK fills in the owner for you: the `organizationName` passed to
`InitConfig()` / `NewClient()`, or `admin` for the object types listed above. You can address
an object in another organization by passing a qualified `owner/name` ID instead of a plain
name, and by setting the `Owner` field explicitly when creating or updating an object:

```go
// Uses the client's own organization: "my-org/my-role"
role, err := kasdoorsdk.GetRole("my-role")

// Uses the owner given in the name: "other-org/my-role"
role, err := kasdoorsdk.GetRole("other-org/my-role")

// Created in "other-org" instead of the client's organization
_, err := kasdoorsdk.AddRole(&kasdoorsdk.Role{
    Owner: "other-org",
    Name:  "my-role",
})
```

> [!IMPORTANT]
> **Behavior change:** `Add{Resource}()`, `Update{Resource}()` and `Delete{Resource}()` used to
> overwrite the `Owner` field of the object with the client's organization, and to ignore any
> owner set by the caller. They now only fill `Owner` in when it is empty. If your code sets
> `Owner` to a value other than the client's organization (for example the literal `"admin"`),
> the request is now sent to that owner instead of being silently redirected, so clear the
> field or set it to the intended organization.

### User Management

```go
// Get all users in your organization
users, err := kasdoorsdk.GetUsers()

// Get a specific user by name
user, err := kasdoorsdk.GetUser("username")

// Get user by email
user, err := kasdoorsdk.GetUserByEmail("user@example.com")

// Get user by phone number
user, err := kasdoorsdk.GetUserByPhone("+1234567890")

// Get paginated users
users, totalCount, err := kasdoorsdk.GetPaginationUsers(
    1,          // page number
    10,         // page size
    map[string]string{},  // query filters
)

// Create a new user
user := &kasdoorsdk.User{
    Owner:       "my-organization",
    Name:        "new-user",
    DisplayName: "New User",
    Email:       "newuser@example.com",
    Phone:       "+1234567890",
    Password:    "password123",
}
success, err := kasdoorsdk.AddUser(user)

// Update an existing user
user.DisplayName = "Updated Name"
success, err := kasdoorsdk.UpdateUser(user)

// Update specific user fields
success, err := kasdoorsdk.UpdateUserForColumns(user, []string{"displayName", "email"})

// Delete a user
success, err := kasdoorsdk.DeleteUser(user)

// Set/change user password
success, err := kasdoorsdk.SetPassword("owner", "username", "oldPassword", "newPassword")

// Get user count
count, err := kasdoorsdk.GetUserCount("1") // "1" for online users, "0" for all users
```

### Organization Management

```go
// Get all organizations
orgs, err := kasdoorsdk.GetOrganizations()

// Get a specific organization
org, err := kasdoorsdk.GetOrganization("org-name")

// Add a new organization
org := &kasdoorsdk.Organization{
    Name:        "new-org",
    DisplayName: "New Organization",
    // ... other fields
}
success, err := kasdoorsdk.AddOrganization(org)

// Update an organization
success, err := kasdoorsdk.UpdateOrganization(org)

// Delete an organization
success, err := kasdoorsdk.DeleteOrganization(org)
```

### Role Management

```go
// Get all roles
roles, err := kasdoorsdk.GetRoles()

// Get a specific role
role, err := kasdoorsdk.GetRole("role-name")

// Add a new role
role := &kasdoorsdk.Role{
    Owner:       "my-organization",
    Name:        "admin",
    DisplayName: "Administrator",
    Users:       []string{"user1", "user2"},
    IsEnabled:   true,
}
success, err := kasdoorsdk.AddRole(role)

// Update a role
success, err := kasdoorsdk.UpdateRole(role)

// Delete a role
success, err := kasdoorsdk.DeleteRole(role)
```

### Permission Management

```go
// Get all permissions
permissions, err := kasdoorsdk.GetPermissions()

// Get a specific permission
permission, err := kasdoorsdk.GetPermission("permission-name")

// Add a new permission
permission := &kasdoorsdk.Permission{
    Owner:        "my-organization",
    Name:         "read-permission",
    DisplayName:  "Read Permission",
    Resources:    []string{"resource1", "resource2"},
    Actions:      []string{"read", "list"},
    Effect:       "Allow",
    IsEnabled:    true,
}
success, err := kasdoorsdk.AddPermission(permission)

// Update a permission
success, err := kasdoorsdk.UpdatePermission(permission)

// Delete a permission
success, err := kasdoorsdk.DeletePermission(permission)

// Enforce permission check
allowed, err := kasdoorsdk.Enforce("user", "resource", "action")
```

### Application Management

```go
// Get all applications
apps, err := kasdoorsdk.GetApplications()

// Get a specific application
app, err := kasdoorsdk.GetApplication("app-name")

// Add a new application
app := &kasdoorsdk.Application{
    Owner:       "my-organization",
    Name:        "my-app",
    DisplayName: "My Application",
    // ... other configuration
}
success, err := kasdoorsdk.AddApplication(app)

// Update an application
success, err := kasdoorsdk.UpdateApplication(app)

// Delete an application
success, err := kasdoorsdk.DeleteApplication(app)
```

### Session Management

```go
// Get all sessions
sessions, err := kasdoorsdk.GetSessions()

// Get a specific session
session, err := kasdoorsdk.GetSession("session-id")

// Delete a session
success, err := kasdoorsdk.DeleteSession(session)
```

### Provider Management

Manage third-party authentication providers (OAuth, SAML, etc.):

```go
// Get all providers
providers, err := kasdoorsdk.GetProviders()

// Get a specific provider
provider, err := kasdoorsdk.GetProvider("provider-name")

// Add, update, or delete providers
success, err := kasdoorsdk.AddProvider(provider)
success, err := kasdoorsdk.UpdateProvider(provider)
success, err := kasdoorsdk.DeleteProvider(provider)
```

### Certificate Management

```go
// Get all certificates
certs, err := kasdoorsdk.GetCertificates()

// Get a specific certificate
cert, err := kasdoorsdk.GetCertificate("cert-name")

// Add, update, or delete certificates
success, err := kasdoorsdk.AddCertificate(cert)
success, err := kasdoorsdk.UpdateCertificate(cert)
success, err := kasdoorsdk.DeleteCertificate(cert)
```

### Email and SMS

```go
// Send email
err := kasdoorsdk.SendEmail("Email Title", "email-content", "sender@example.com", "receiver@example.com")

// Send SMS
err := kasdoorsdk.SendSms("randomCode", "+1234567890")
```

### Token Management

```go
// Get all tokens
tokens, err := kasdoorsdk.GetTokens()

// Get a specific token
token, err := kasdoorsdk.GetToken("owner", "token-name")

// Update or delete tokens
success, err := kasdoorsdk.UpdateToken(token)
success, err := kasdoorsdk.DeleteToken(token)
```

### Resource Management

Upload and manage resources (files, images, etc.):

```go
// Upload a resource
success, resource, err := kasdoorsdk.UploadResource(
    "user",
    "tag",
    "parent",
    "fullFilePath",
    fileBuffer,
)

// Delete a resource
success, err := kasdoorsdk.DeleteResource(resource)
```

### Record Management

Records are the audit logs of Kasdoor. Any client can add a record, but reading the records needs
the access token of an admin user:

```go
// Add a record
success, err := kasdoorsdk.AddRecord(&kasdoorsdk.Record{Action: "my-action", User: "alice"})

// Read the records as an admin user
adminClient := kasdoorsdk.WithAccessToken(adminAccessToken)
records, err := adminClient.GetRecords()
record, err := adminClient.GetRecord("record-name")
```

### Webhook Management

```go
// Get all webhooks
webhooks, err := kasdoorsdk.GetWebhooks()

// Get a specific webhook
webhook, err := kasdoorsdk.GetWebhook("webhook-name")

// Add, update, or delete webhooks
success, err := kasdoorsdk.AddWebhook(webhook)
success, err := kasdoorsdk.UpdateWebhook(webhook)
success, err := kasdoorsdk.DeleteWebhook(webhook)
```

## 📚 API Reference

### Available Resources

The SDK provides comprehensive support for managing the following Kasdoor resources:

| Resource      | Description                                   | Key Operations                    |
|---------------|-----------------------------------------------|-----------------------------------|
| **User**      | User accounts and profiles                    | CRUD, authentication, password    |
| **Organization** | Organization entities                      | CRUD operations                   |
| **Application** | Application configurations                  | CRUD operations                   |
| **Role**      | User roles                                    | CRUD, assignment                  |
| **Permission** | Access permissions                           | CRUD, enforcement                 |
| **Provider**  | Third-party authentication providers          | CRUD operations                   |
| **Token**     | Access and refresh tokens                     | Get, update, delete               |
| **Certificate** | SSL/TLS certificates                        | CRUD operations                   |
| **Session**   | User sessions                                 | Get, delete                       |
| **Webhook**   | Event webhooks                                | CRUD operations                   |
| **Group**     | User groups                                   | CRUD operations                   |
| **Syncer**    | User synchronization from external systems    | CRUD operations                   |
| **Adapter**   | Policy adapters                               | CRUD operations                   |
| **Enforcer**  | Policy enforcers                              | CRUD operations                   |
| **Model**     | Policy models                                 | CRUD operations                   |
| **Policy**    | Access control policies                       | CRUD operations                   |
| **Payment**   | Payment records                               | CRUD operations                   |
| **Product**   | Products/services                             | CRUD operations                   |
| **Subscription** | User subscriptions                         | CRUD operations                   |
| **Plan**      | Subscription plans                            | CRUD operations                   |
| **Pricing**   | Pricing configurations                        | CRUD operations                   |
| **Transaction** | Payment transactions                        | CRUD operations                   |
| **Resource**  | File and media resources                      | Upload, delete                    |
| **Invitation** | User invitations                             | CRUD operations                   |
| **Record**    | Audit and activity records                    | Get operations                    |

### Method Patterns

Most resources follow consistent method patterns:

- `Get{Resource}s()` - Get all resources
- `Get{Resource}(name)` - Get a specific resource
- `Add{Resource}(resource)` - Create a new resource
- `Update{Resource}(resource)` - Update an existing resource
- `Delete{Resource}(resource)` - Delete a resource

## 💡 Examples

### Complete Authentication Example

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
)

func main() {
    // Initialize SDK
    kasdoorsdk.InitConfig(
        "http://localhost:8000",
        "CLIENT_ID",
        "CLIENT_SECRET",
        "CERTIFICATE",
        "my-organization",
        "my-app",
    )

    // Handle OAuth callback
    http.HandleFunc("/callback", func(w http.ResponseWriter, r *http.Request) {
        code := r.URL.Query().Get("code")
        state := r.URL.Query().Get("state")

        token, err := kasdoorsdk.GetOAuthToken(code, state)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }

        claims, err := kasdoorsdk.ParseJwtToken(token.AccessToken)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }

        // Store in session
        response, err := json.Marshal(claims)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        w.Header().Set("Content-Type", "application/json")
        w.Write(response)
    })

    http.ListenAndServe(":8080", nil)
}
```

### User Management Example

```go
package main

import (
    "fmt"
    "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
)

func main() {
    kasdoorsdk.InitConfig("http://localhost:8000", "CLIENT_ID", "CLIENT_SECRET", "CERT", "org", "app")

    // Create a new user
    newUser := &kasdoorsdk.User{
        Owner:       "my-organization",
        Name:        "john_doe",
        DisplayName: "John Doe",
        Email:       "john@example.com",
        Password:    "secure_password",
    }

    success, err := kasdoorsdk.AddUser(newUser)
    if err != nil {
        panic(err)
    }
    fmt.Printf("User created: %v\n", success)

    // Get and update user
    user, err := kasdoorsdk.GetUser("john_doe")
    if err != nil {
        panic(err)
    }

    user.DisplayName = "John D."
    success, err = kasdoorsdk.UpdateUser(user)
    if err != nil {
        panic(err)
    }
    fmt.Printf("User updated: %v\n", success)
}
```

### Permission Enforcement Example

```go
package main

import (
    "fmt"
    "github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk"
)

func main() {
    kasdoorsdk.InitConfig("http://localhost:8000", "CLIENT_ID", "CLIENT_SECRET", "CERT", "org", "app")

    // Check if user has permission
    allowed, err := kasdoorsdk.Enforce("user123", "resource1", "read")
    if err != nil {
        panic(err)
    }

    if allowed {
        fmt.Println("Access granted")
    } else {
        fmt.Println("Access denied")
    }
}
```

## 📖 Documentation

For more detailed information, please refer to:

- [Kasdoor Official Documentation](https://kasdoor.ai/docs/overview/)
- [Kasdoor GitHub Repository](https://github.com/kasdoor/kasdoor)
- [API Documentation](https://door.kasdoor.com/swagger)
- [GoDoc Reference](https://pkg.go.dev/github.com/kasdoor/kasdoor-go-sdk/kasdoorsdk)

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🌟 Star History

If you find this project useful, please consider giving it a star! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=kasdoor/kasdoor-go-sdk&type=Date)](https://star-history.com/#kasdoor/kasdoor-go-sdk&Date)
