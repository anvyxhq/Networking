# Networking

A small async/await HTTP client for iOS, built around typed endpoints. No third-party dependencies.

[![Swift](https://img.shields.io/badge/Swift-6.2+-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/iOS-16%2B-blue.svg)](https://developer.apple.com/ios/)
[![SPM](https://img.shields.io/badge/SPM-compatible-brightgreen.svg)](https://swift.org/package-manager/)

## Features

- **Typed endpoints** — `Endpoint<Response>` describes a request and its decoded result.
- **`async/await` client** — an `actor`-based `APIClient` with default headers and JSON decoding.
- **Structured errors** — `APIError` distinguishes transport, status, and decoding failures.

## Installation

```swift
.package(url: "https://github.com/anvyxhq/Networking.git", branch: "main")
```

> The latest tagged release uses the old module names, not the `Anvyx*` names. Use the `main` branch until the next tagged release.

## Usage

```swift
import AnvyxNetworkKit

struct User: Decodable { let id: Int; let name: String }

let client = APIClient(baseURL: URL(string: "https://api.example.com")!)

// GET
let user: User = try await client.send(Endpoint(path: "users/1"))

// POST with a JSON body
struct NewUser: Encodable { let name: String }
let created: User = try await client.send(
    Endpoint<User>(path: "users", method: .post).body(json: NewUser(name: "Anvyx"))
)

// Auth header for every request
await client.setHeader("Bearer \(token)", for: "Authorization")
```

## Requirements

- iOS 16+ · Swift 6.2+ (Xcode 26+)

## License

MIT
