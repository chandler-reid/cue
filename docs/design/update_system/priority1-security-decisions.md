# Priority 1: Core Security - Decision Document

## Project Context

DAW plugin update system for cross-platform C++ plugin using iPlug2, targeting macOS, Windows, and Linux.

## Core Security Decisions

### 1. Cryptographic Signature System

- **Algorithm**: Ed25519 (via libsodium)
- **Rationale**: Fast, secure, 64-byte signatures, widely supported
- **Signing scope**: Entire manifest file (JSON)
- **Verification**: Client-side before applying any updates

### 2. Key Management

**Development Keys**:

- Purpose: Sign beta/development builds
- Storage: Developer machine, password-protected
- Rotation: Annual or on compromise

**Production Keys**:

- Purpose: Sign stable releases
- Storage: GCP Secret Manager with IAM controls
- Access: CI/CD pipeline only, audit logged
- Rotation: Annual with 30-day overlap period

**Public Key Distribution**:

- Embedded in plugin binary at compile time
- Separate keys for stable vs beta channels
- Old keys retained for 90 days during rotation

### 3. Manifest Design

**Structure**:

```json
{
  "version": 3,
  "generated_at": "2025-10-06T12:00:00Z",
  "channels": {
    "stable": {
      "latest_version": "1.2.0",
      "platforms": {
        "macos": {
          "version": "1.2.0",
          "rolloutPercentage": 100,
          "downloadUrl": "https://...",
          "sha256": "abc123...",
          "size": 15728640
        }
      }
    },
    "beta": { ... }
  }
}
```

**Signed Manifest**:

```json
{
  "manifest": { ... },
  "signature": "base64-encoded-ed25519-signature",
  "signed_at": "2025-10-06T12:00:00Z",
  "key_id": "prod-2025-v1"
}
```

### 4. Update Delivery

**Infrastructure**:

- Cloud Storage (GCP) for binary hosting
- CDN: Cloud CDN for global distribution
- Manifest location: `https://updates.yourplugin.com/manifest.json`
- Binary location: `https://updates.yourplugin.com/v{version}/{platform}/plugin.{ext}`

**Verification Chain**:

1. Client downloads manifest
2. Verify Ed25519 signature with embedded public key
3. Download binary from URL in manifest
4. Verify SHA-256 hash matches manifest
5. Apply update only if both checks pass

### 5. Security Best Practices

**Binary Integrity**:

- SHA-256 hash in manifest (verified before installation)
- Size check (detect truncated downloads)
- HTTPS-only downloads (TLS 1.2+)

**Replay Protection**:

- `generated_at` timestamp in manifest
- Client rejects manifests older than 7 days
- Prevents downgrade attacks

**Key Rotation Process**:

1. Generate new key pair
2. Add new public key to plugin (version N+1)
3. Deploy version N+1
4. After 90 days, start signing with new private key
5. Remove old public key in version N+2

### 6. Threat Model Coverage

**Protected Against**:

- ✅ Man-in-the-middle attacks (signatures + HTTPS)
- ✅ Binary tampering (SHA-256 verification)
- ✅ Downgrade attacks (timestamp validation)
- ✅ Compromised CDN (signatures prevent serving malicious files)
- ✅ DNS spoofing (certificate pinning optional, signatures required)

**Not Protected Against** (acceptable for solo dev):

- ❌ Compromised developer machine (secure your keys!)
- ❌ Supply chain attacks on dependencies (use trusted sources)
- ❌ Client-side malware (OS-level protection required)

## Implementation Notes

**Libraries**:

- libsodium: `crypto_sign_detached()` for signing
- libsodium: `crypto_sign_verify_detached()` for verification
- OpenSSL: SHA-256 hashing (or use libsodium's `crypto_hash_sha256()`)
- libcurl: HTTPS downloads

**Performance**:

- Ed25519 signature verification: <1ms
- SHA-256 hash verification: ~15MB/s (acceptable for plugin binaries)

**Testing Requirements**:

- Verify signature validation rejects tampered manifests
- Verify signature validation rejects wrong public key
- Verify SHA-256 validation rejects modified binaries
- Test key rotation flow

## Cost Estimates

- Cloud Storage: $0.026/GB/month (~$0.50 for 20GB of releases)
- Cloud CDN: $0.08/GB egress (~$80 for 1TB downloads/month)
- Secret Manager: $0.06/secret/month (~$0.12 for 2 keys)

**Total**: ~$1-5/month at small scale, ~$50-100/month at 10K users

## Next Steps

Once implemented:

- Test signature verification with test keys
- Set up GCP Secret Manager for production keys
- Implement key rotation automation
- Document emergency key revocation procedure
