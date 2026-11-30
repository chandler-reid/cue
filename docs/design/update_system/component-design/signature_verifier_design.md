# Priority 4.2: SignatureVerifier Component Design

**Date:** October 6, 2025
**Status:** Design Complete
**Component:** Cryptographic signature verification using Ed25519

---

## Overview

The SignatureVerifier implements Priority 1 security decisions: Ed25519 signature verification using libsodium to ensure manifest and package integrity. It prevents tampering, man-in-the-middle attacks, and ensures only authentic updates are installed.

### Core Responsibilities

1. **Verify manifest signatures** - Ensure manifest hasn't been tampered with
2. **Verify package signatures** - Ensure downloaded packages are authentic
3. **Manage public keys** - Handle embedded keys and key rotation
4. **Prevent downgrade attacks** - Validate timestamp progression
5. **Handle verification failures** - Clear error reporting for debugging

---

## Design Decisions

### Why Ed25519?

From Priority 1, we chose Ed25519 because:

- **Small signatures**: 64 bytes (vs RSA's 256+ bytes)
- **Fast verification**: Critical for plugin startup time (~0.1ms per verification)
- **Industry standard**: Used by Signal, Tor, OpenSSH, age encryption
- **libsodium support**: Battle-tested, audited implementation
- **No side channels**: Constant-time operations prevent timing attacks

### Verification Points

```cpp
enum class SignatureType {
    MANIFEST,    // Verifies entire manifest JSON
    PACKAGE      // Verifies downloaded .zip/.exe/.tar.gz
};
```

**Manifest verification:** On every update check
**Package verification:** After downloading, before installation

### Security Properties

✅ **Authenticity** - Only we can sign manifests/packages (private key never leaves build server)
✅ **Integrity** - Any tampering detected immediately
✅ **Non-repudiation** - Signatures prove we released specific versions
✅ **Freshness** - Timestamps prevent replay attacks

---

## Data Structures

### Public Key Management

```cpp
// Embedded in binary at compile time
struct EmbeddedKey {
    std::string key_id;                     // "primary-2024-10-01"
    std::array<uint8_t, 32> public_key;    // Ed25519 public key (32 bytes)
    bool active;                            // Can be disabled for key rotation
};

// Multiple keys for rotation
class PublicKeyStore {
private:
    std::vector<EmbeddedKey> embedded_keys_;

public:
    // Find key by ID
    std::optional<EmbeddedKey> findKey(const std::string& key_id);

    // Get all active keys
    std::vector<EmbeddedKey> getActiveKeys();

    // Compile-time embedded keys (from Priority 1)
    static PublicKeyStore createDefault() {
        return PublicKeyStore({
            {
                .key_id = "primary-2024-10-01",
                .public_key = {
                    0x3a, 0x7f, 0x9b, 0x2c, /* ... 28 more bytes ... */
                },
                .active = true
            },
            // Future: Add new keys for rotation
            // Old keys remain for backward compatibility
        });
    }
};
```

**Key Generation (on build server only):**

```bash
# Generate Ed25519 keypair
sodium-generate-keypair > keypair.txt

# Extract public key (embed in client)
head -n 1 keypair.txt > public.key

# Extract private key (keep on build server, encrypt at rest)
tail -n 1 keypair.txt > private.key
chmod 600 private.key
```

### Signature Metadata

```cpp
struct SignatureMetadata {
    std::string key_id;                  // "primary-2024-10-01"
    std::string algorithm;               // "ed25519"
    int64_t signed_at;                   // Unix timestamp
    std::array<uint8_t, 64> signature;  // Ed25519 signature (64 bytes)
};

struct VerificationResult {
    bool valid;
    std::optional<SignatureMetadata> metadata;
    std::optional<Error> error;
};
```

### Manifest Signature Format (from Priority 1)

```json
{
  "schema_version": "1.0.0",
  "releases": [...],
  "signature": {
    "key_id": "primary-2024-10-01",
    "algorithm": "ed25519",
    "signed_at": 1696118400,
    "value": "YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXoxMjM0NTY3ODkwYWJjZGVmZ2hpamts"
  }
}
```

**Canonical Signing Format:**

```cpp
// To sign manifest:
// 1. Remove "signature" field
// 2. Serialize to canonical JSON (sorted keys, no whitespace)
// 3. Sign the bytes
// 4. Add signature back to manifest

// Example:
std::string manifest_without_sig = R"({"releases":[],"schema_version":"1.0.0"})";
// Sign manifest_without_sig bytes
```

### Package Signature Format

Separate `.sig` file alongside package:

```text
plugin-1.2.3-macos.zip
plugin-1.2.3-macos.zip.sig
```

`.sig` file contents (JSON):

```json
{
  "key_id": "primary-2024-10-01",
  "algorithm": "ed25519",
  "signed_at": 1696118400,
  "signature": "YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXoxMjM0NTY3ODkwYWJjZGVmZ2hpamts",
  "file_name": "plugin-1.2.3-macos.zip",
  "file_size": 15728640,
  "checksum_sha256": "abc123def456..."
}
```

**Why separate .sig file?**

- Can download package and signature independently
- Can verify signature before full download (check .sig first)
- Easier to regenerate signatures without modifying packages

---

## Implementation

### Class Interface

```cpp
class SignatureVerifier {
public:
    explicit SignatureVerifier(PublicKeyStore key_store);

    // High-level verification methods
    Result<void> verifyManifest(const std::string& manifest_json);
    Result<void> verifyPackage(
        const std::filesystem::path& package_path,
        const std::filesystem::path& signature_path
    );

    // Streaming verification for large files (>100MB)
    Result<void> verifyPackageStreaming(
        const std::filesystem::path& package_path,
        const std::filesystem::path& signature_path
    );

    // Low-level verification (for testing)
    Result<void> verify(
        const std::vector<uint8_t>& message,
        const SignatureMetadata& signature
    );

    // For testing/debugging
    int getVerificationCount() const { return verification_count_; }

private:
    PublicKeyStore key_store_;
    TelemetryClient telemetry_;
    mutable int verification_count_ = 0;

    // Helper methods
    Result<SignatureMetadata> parseSignature(const std::string& signature_json);
    Result<EmbeddedKey> lookupKey(const std::string& key_id);
    bool verifyWithLibsodium(
        const std::vector<uint8_t>& message,
        const std::array<uint8_t, 64>& signature,
        const std::array<uint8_t, 32>& public_key
    );
    std::vector<uint8_t> computeSHA256(const std::vector<uint8_t>& data);
};
```

### Core Verification Logic

#### Manifest Verification

```cpp
Result<void> SignatureVerifier::verifyManifest(const std::string& manifest_json) {
    telemetry_.logEvent("signature_verification_started", {
        {"type", "manifest"}
    });

    // Step 1: Parse manifest JSON
    nlohmann::json parsed;
    try {
        parsed = nlohmann::json::parse(manifest_json);
    } catch (const nlohmann::json::exception& e) {
        return std::unexpected(
            Error(ErrorCode::JSON_PARSE_ERROR)
                .with_context("error", e.what())
        );
    }

    // Step 2: Extract signature field
    if (!parsed.contains("signature")) {
        return std::unexpected(
            Error(ErrorCode::SIGNATURE_MISSING, "Manifest has no signature field")
        );
    }

    // Step 3: Parse signature metadata
    auto sig_result = parseSignature(parsed["signature"].dump());
    if (!sig_result) {
        return std::unexpected(sig_result.error());
    }
    auto signature = *sig_result;

    // Step 4: Create canonical message (manifest without signature)
    auto message_obj = parsed;
    message_obj.erase("signature");

    // Serialize to canonical JSON (sorted keys, no whitespace)
    std::string canonical_message = message_obj.dump(-1, ' ', false,
                                                     nlohmann::json::error_handler_t::strict);

    // Step 5: Convert to bytes
    std::vector<uint8_t> message_bytes(
        canonical_message.begin(),
        canonical_message.end()
    );

    // Step 6: Verify signature
    auto verify_result = verify(message_bytes, signature);
    if (!verify_result) {
        telemetry_.logEvent("signature_verification_failed", {
            {"type", "manifest"},
            {"key_id", signature.key_id},
            {"error", verify_result.error().message()}
        });
        return verify_result;
    }

    telemetry_.logEvent("signature_verification_succeeded", {
        {"type", "manifest"},
        {"key_id", signature.key_id}
    });

    verification_count_++;
    return {};
}
```

#### Package Verification

```cpp
Result<void> SignatureVerifier::verifyPackage(
    const std::filesystem::path& package_path,
    const std::filesystem::path& signature_path) {

    telemetry_.logEvent("signature_verification_started", {
        {"type", "package"},
        {"package", package_path.filename().string()}
    });

    // Step 1: Read signature file
    std::ifstream sig_file(signature_path);
    if (!sig_file) {
        return std::unexpected(
            Error(ErrorCode::SIGNATURE_FILE_NOT_FOUND)
                .with_context("path", signature_path.string())
        );
    }

    std::string sig_json(
        (std::istreambuf_iterator<char>(sig_file)),
        std::istreambuf_iterator<char>()
    );

    // Step 2: Parse signature metadata
    auto sig_result = parseSignature(sig_json);
    if (!sig_result) {
        return std::unexpected(sig_result.error());
    }
    auto signature = *sig_result;

    // Step 3: Check file size matches (optional, but good practice)
    auto file_size = std::filesystem::file_size(package_path);
    auto parsed_sig = nlohmann::json::parse(sig_json);
    if (parsed_sig.contains("file_size")) {
        int64_t expected_size = parsed_sig["file_size"];
        if (file_size != expected_size) {
            return std::unexpected(
                Error(ErrorCode::FILE_SIZE_MISMATCH)
                    .with_context("expected", std::to_string(expected_size))
                    .with_context("actual", std::to_string(file_size))
            );
        }
    }

    // Step 4: Read package file into memory
    std::ifstream package_file(package_path, std::ios::binary);
    if (!package_file) {
        return std::unexpected(
            Error(ErrorCode::PACKAGE_FILE_NOT_FOUND)
                .with_context("path", package_path.string())
        );
    }

    std::vector<uint8_t> package_bytes(
        (std::istreambuf_iterator<char>(package_file)),
        std::istreambuf_iterator<char>()
    );

    // Step 5: Verify signature
    auto verify_result = verify(package_bytes, signature);
    if (!verify_result) {
        telemetry_.logEvent("signature_verification_failed", {
            {"type", "package"},
            {"package", package_path.filename().string()},
            {"key_id", signature.key_id},
            {"error", verify_result.error().message()}
        });
        return verify_result;
    }

    // Step 6: Verify SHA-256 checksum (if present)
    if (parsed_sig.contains("checksum_sha256")) {
        std::string expected_checksum = parsed_sig["checksum_sha256"];
        auto computed_hash = computeSHA256(package_bytes);

        // Convert to hex string
        std::stringstream ss;
        for (auto byte : computed_hash) {
            ss << std::hex << std::setw(2) << std::setfill('0') << (int)byte;
        }
        std::string computed_checksum = ss.str();

        if (computed_checksum != expected_checksum) {
            return std::unexpected(
                Error(ErrorCode::CHECKSUM_MISMATCH)
                    .with_context("expected", expected_checksum)
                    .with_context("computed", computed_checksum)
            );
        }
    }

    telemetry_.logEvent("signature_verification_succeeded", {
        {"type", "package"},
        {"package", package_path.filename().string()},
        {"key_id", signature.key_id}
    });

    verification_count_++;
    return {};
}
```

#### Low-Level Verification

```cpp
Result<void> SignatureVerifier::verify(
    const std::vector<uint8_t>& message,
    const SignatureMetadata& signature) {

    // Step 1: Validate algorithm
    if (signature.algorithm != "ed25519") {
        return std::unexpected(
            Error(ErrorCode::UNSUPPORTED_ALGORITHM)
                .with_context("algorithm", signature.algorithm)
        );
    }

    // Step 2: Look up public key
    auto key_result = lookupKey(signature.key_id);
    if (!key_result) {
        return std::unexpected(key_result.error());
    }
    auto public_key = *key_result;

    // Step 3: Check key is active
    if (!public_key.active) {
        return std::unexpected(
            Error(ErrorCode::KEY_REVOKED)
                .with_context("key_id", signature.key_id)
        );
    }

    // Step 4: Verify with libsodium
    bool valid = verifyWithLibsodium(
        message,
        signature.signature,
        public_key.public_key
    );

    if (!valid) {
        return std::unexpected(
            Error(ErrorCode::SIGNATURE_INVALID)
                .with_context("key_id", signature.key_id)
        );
    }

    return {};
}
```

### libsodium Integration

```cpp
bool SignatureVerifier::verifyWithLibsodium(
    const std::vector<uint8_t>& message,
    const std::array<uint8_t, 64>& signature,
    const std::array<uint8_t, 32>& public_key) {

    // Initialize libsodium (call once at startup)
    static bool initialized = []() {
        if (sodium_init() < 0) {
            throw std::runtime_error("Failed to initialize libsodium");
        }
        return true;
    }();

    // Verify Ed25519 signature
    // Returns 0 on success, -1 on failure
    int result = crypto_sign_verify_detached(
        signature.data(),              // signature (64 bytes)
        message.data(),                // message
        message.size(),                // message length
        public_key.data()              // public key (32 bytes)
    );

    return result == 0;
}

std::vector<uint8_t> SignatureVerifier::computeSHA256(const std::vector<uint8_t>& data) {
    std::array<unsigned char, 32> hash;
    crypto_hash_sha256(hash.data(), data.data(), data.size());

    return std::vector<uint8_t>(hash.begin(), hash.end());
}
```

### Helper Methods

```cpp
Result<SignatureMetadata> SignatureVerifier::parseSignature(
    const std::string& signature_json) {

    try {
        auto sig = nlohmann::json::parse(signature_json);

        // Required fields
        if (!sig.contains("key_id") ||
            !sig.contains("algorithm") ||
            !sig.contains("signed_at") ||
            !sig.contains("value")) {
            return std::unexpected(
                Error(ErrorCode::MALFORMED_SIGNATURE,
                      "Missing required signature fields")
            );
        }

        // Decode base64 signature
        std::string sig_base64 = sig["value"];
        auto sig_bytes = base64_decode(sig_base64);

        if (sig_bytes.size() != 64) {
            return std::unexpected(
                Error(ErrorCode::MALFORMED_SIGNATURE)
                    .with_context("signature_length", std::to_string(sig_bytes.size()))
                    .with_context("expected_length", "64")
            );
        }

        // Build metadata
        SignatureMetadata metadata;
        metadata.key_id = sig["key_id"];
        metadata.algorithm = sig["algorithm"];
        metadata.signed_at = sig["signed_at"];
        std::copy(sig_bytes.begin(), sig_bytes.end(), metadata.signature.begin());

        return metadata;

    } catch (const nlohmann::json::exception& e) {
        return std::unexpected(
            Error(ErrorCode::JSON_PARSE_ERROR)
                .with_context("error", e.what())
        );
    }
}

Result<EmbeddedKey> SignatureVerifier::lookupKey(const std::string& key_id) {
    auto key = key_store_.findKey(key_id);

    if (!key.has_value()) {
        return std::unexpected(
            Error(ErrorCode::UNKNOWN_KEY)
                .with_context("key_id", key_id)
                .with_context("available_keys", getAvailableKeyIds())
        );
    }

    return *key;
}

std::string SignatureVerifier::getAvailableKeyIds() {
    auto keys = key_store_.getActiveKeys();
    std::stringstream ss;
    for (size_t i = 0; i < keys.size(); i++) {
        ss << keys[i].key_id;
        if (i < keys.size() - 1) ss << ", ";
    }
    return ss.str();
}
```

---

## Optimization: Streaming Verification for Large Files

For packages larger than 100MB, loading the entire file into memory is inefficient. Use streaming verification instead:

```cpp
Result<void> SignatureVerifier::verifyPackageStreaming(
    const std::filesystem::path& package_path,
    const std::filesystem::path& signature_path) {

    telemetry_.logEvent("signature_verification_started", {
        {"type", "package_streaming"},
        {"package", package_path.filename().string()}
    });

    // Step 1: Parse signature file
    std::ifstream sig_file(signature_path);
    if (!sig_file) {
        return std::unexpected(
            Error(ErrorCode::SIGNATURE_FILE_NOT_FOUND)
                .with_context("path", signature_path.string())
        );
    }

    std::string sig_json(
        (std::istreambuf_iterator<char>(sig_file)),
        std::istreambuf_iterator<char>()
    );

    auto sig_result = parseSignature(sig_json);
    if (!sig_result) {
        return std::unexpected(sig_result.error());
    }
    auto signature = *sig_result;

    // Step 2: Compute SHA-256 hash while streaming file
    crypto_hash_sha256_state state;
    crypto_hash_sha256_init(&state);

    std::ifstream file(package_path, std::ios::binary);
    if (!file) {
        return std::unexpected(
            Error(ErrorCode::PACKAGE_FILE_NOT_FOUND)
                .with_context("path", package_path.string())
        );
    }

    std::array<char, 65536> buffer; // 64KB buffer

    while (file.read(buffer.data(), buffer.size()) || file.gcount() > 0) {
        crypto_hash_sha256_update(
            &state,
            reinterpret_cast<const unsigned char*>(buffer.data()),
            file.gcount()
        );
    }

    std::array<unsigned char, 32> hash;
    crypto_hash_sha256_final(&state, hash.data());

    // Step 3: Verify signature on hash (not entire file)
    std::vector<uint8_t> hash_vec(hash.begin(), hash.end());
    auto verify_result = verify(hash_vec, signature);

    if (!verify_result) {
        telemetry_.logEvent("signature_verification_failed", {
            {"type", "package_streaming"},
            {"package", package_path.filename().string()},
            {"error", verify_result.error().message()}
        });
        return verify_result;
    }

    telemetry_.logEvent("signature_verification_succeeded", {
        {"type", "package_streaming"},
        {"package", package_path.filename().string()}
    });

    verification_count_++;
    return {};
}
```

**Performance Comparison:**

- **In-memory:** Load 500MB package → 2GB RAM, slow
- **Streaming:** 64KB buffer → minimal RAM, fast

---

## Security Considerations

### 1. Downgrade Attack Prevention

```cpp
class DowngradeProtection {
private:
    std::filesystem::path state_file_;

public:
    explicit DowngradeProtection(const std::filesystem::path& state_file)
        : state_file_(state_file) {}

    Result<void> validateTimestamp(int64_t new_timestamp) {
        // Load last known timestamp from persistent storage
        auto last_timestamp = loadLastTimestamp();

        // Reject if new timestamp is older
        if (new_timestamp < last_timestamp) {
            telemetry_.logEvent("downgrade_attack_detected", {
                {"last_timestamp", std::to_string(last_timestamp)},
                {"new_timestamp", std::to_string(new_timestamp)}
            });

            return std::unexpected(
                Error(ErrorCode::DOWNGRADE_ATTACK_DETECTED)
                    .with_context("last_timestamp", std::to_string(last_timestamp))
                    .with_context("new_timestamp", std::to_string(new_timestamp))
            );
        }

        // Allow small clock skew (5 minutes)
        auto now = std::chrono::system_clock::now();
        auto now_unix = std::chrono::system_clock::to_time_t(now);

        if (new_timestamp > now_unix + 300) {
            return std::unexpected(
                Error(ErrorCode::TIMESTAMP_IN_FUTURE)
                    .with_context("timestamp", std::to_string(new_timestamp))
                    .with_context("current_time", std::to_string(now_unix))
            );
        }

        // Save new timestamp
        saveTimestamp(new_timestamp);

        return {};
    }

private:
    int64_t loadLastTimestamp() {
        if (!std::filesystem::exists(state_file_)) {
            return 0; // First run
        }

        std::ifstream file(state_file_);
        int64_t timestamp = 0;
        file >> timestamp;
        return timestamp;
    }

    void saveTimestamp(int64_t timestamp) {
        std::ofstream file(state_file_);
        file << timestamp;
    }
};
```

**Attack Scenario:**

1. Attacker intercepts old manifest (v1.0.0) with valid signature
2. Replays old manifest to downgrade user
3. **Prevention:** Timestamp check rejects old manifest

### 2. Key Rotation Support

```cpp
// Example: Rotating from old key to new key

// Phase 1: Add new key (both keys active)
PublicKeyStore::createWithRotation() {
    return PublicKeyStore({
        // Old key (still active for backward compatibility)
        {
            .key_id = "primary-2024-10-01",
            .public_key = { /* old key bytes */ },
            .active = true  // Keep active for 30 days
        },
        // New key (use for all new signatures)
        {
            .key_id = "primary-2025-01-15",
            .public_key = { /* new key bytes */ },
            .active = true
        }
    });
}

// Phase 2: After 30 days, disable old key
PublicKeyStore::createAfterRotation() {
    return PublicKeyStore({
        {
            .key_id = "primary-2024-10-01",
            .public_key = { /* old key bytes */ },
            .active = false  // Revoked
        },
        {
            .key_id = "primary-2025-01-15",
            .public_key = { /* new key bytes */ },
            .active = true
        }
    });
}
```

**Rotation Process:**

1. Generate new keypair
2. Release plugin version with both keys active
3. Start signing manifests with new key
4. Wait 30 days (most users update)
5. Release plugin version with old key disabled
6. Securely delete old private key

### 3. Memory Safety

```cpp
// Securely wipe sensitive data from memory
class SecureBuffer {
private:
    std::vector<uint8_t> data_;

public:
    explicit SecureBuffer(size_t size) : data_(size) {}

    ~SecureBuffer() {
        // Prevent compiler optimization from removing memset
        sodium_memzero(data_.data(), data_.size());
    }

    uint8_t* data() { return data_.data(); }
    const uint8_t* data() const { return data_.data(); }
    size_t size() const { return data_.size(); }
};

// Usage for sensitive operations
SecureBuffer private_key_buffer(64);
// ... use buffer ...
// Automatically wiped when out of scope
```

---

## Error Handling

### Error Codes

```cpp
enum class ErrorCode {
    // Signature errors
    SIGNATURE_MISSING,
    SIGNATURE_FILE_NOT_FOUND,
    SIGNATURE_INVALID,
    MALFORMED_SIGNATURE,
    UNSUPPORTED_ALGORITHM,

    // Key errors
    UNKNOWN_KEY,
    KEY_REVOKED,

    // Security errors
    DOWNGRADE_ATTACK_DETECTED,
    TIMESTAMP_IN_FUTURE,

    // File errors
    PACKAGE_FILE_NOT_FOUND,
    FILE_READ_ERROR,
    FILE_SIZE_MISMATCH,
    CHECKSUM_MISMATCH,

    // Parsing errors
    JSON_PARSE_ERROR,
    BASE64_DECODE_ERROR
};
```

### Error Structure

```cpp
struct Error {
    ErrorCode code;
    std::string message;
    std::map<std::string, std::string> context;

    Error(ErrorCode code, const std::string& message = "")
        : code(code), message(message.empty() ? defaultMessage(code) : message) {}

    Error& with_context(const std::string& key, const std::string& value) {
        context[key] = value;
        return *this;
    }

    std::string toString() const {
        std::stringstream ss;
        ss << "[" << errorCodeToString(code) << "] " << message;
        if (!context.empty()) {
            ss << " {";
            for (const auto& [key, value] : context) {
                ss << " " << key << "=" << value;
            }
            ss << " }";
        }
        return ss.str();
    }

private:
    static std::string defaultMessage(ErrorCode code);
    static std::string errorCodeToString(ErrorCode code);
};
```

### User-Facing Error Messages

```cpp
std::string getUser FriendlyError(const Error& error) {
    switch (error.code) {
        case ErrorCode::SIGNATURE_INVALID:
            return "Update verification failed. The update may have been tampered with. "
                   "Please try again later or contact support.";

        case ErrorCode::UNKNOWN_KEY:
            return "This version of the plugin is too old to verify the update. "
                   "Please download the latest version from our website.";

        case ErrorCode::DOWNGRADE_ATTACK_DETECTED:
            return "Security warning: An attempt was made to install an older version. "
                   "This update has been blocked.";

        case ErrorCode::CHECKSUM_MISMATCH:
            return "The downloaded update file is corrupted. "
                   "Please try downloading again.";

        default:
            return "Update verification failed. Please try again later.";
    }
}
```

---

## Testing Strategy

### Unit Tests

```cpp
class SignatureVerifierTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Generate test keypair
        crypto_sign_keypair(test_public_key_.data(), test_private_key_.data());

        // Create key store with test key
        key_store_ = PublicKeyStore({
            {
                .key_id = "test-key",
                .public_key = test_public_key_,
                .active = true
            }
        });

        verifier_ = std::make_unique<SignatureVerifier>(key_store_);
    }

    std::array<uint8_t, 32> test_public_key_;
    std::array<uint8_t, 64> test_private_key_;
    PublicKeyStore key_store_;
    std::unique_ptr<SignatureVerifier> verifier_;

    // Helper: Create valid signature for message
    SignatureMetadata signMessage(const std::vector<uint8_t>& message) {
        std::array<uint8_t, 64> signature;
        crypto_sign_detached(
            signature.data(),
            nullptr,
            message.data(),
            message.size(),
            test_private_key_.data()
        );

        return SignatureMetadata{
            .key_id = "test-key",
            .algorithm = "ed25519",
            .signed_at = std::time(nullptr),
            .signature = signature
        };
    }
};

// Test: Valid signature passes
TEST_F(SignatureVerifierTest, ValidSignature) {
    std::string message = "test message";
    std::vector<uint8_t> message_bytes(message.begin(), message.end());

    auto signature = signMessage(message_bytes);
    auto result = verifier_->verify(message_bytes, signature);

    EXPECT_TRUE(result.has_value());
}

// Test: Invalid signature fails
TEST_F(SignatureVerifierTest, InvalidSignature) {
    std::string message = "test message";
    std::vector<uint8_t> message_bytes(message.begin(), message.end());

    // Create signature with wrong key
    std::array<uint8_t, 32> wrong_public_key;
    std::array<uint8_t, 64> wrong_private_key;
    crypto_sign_keypair(wrong_public_key.data(), wrong_private_key.data());

    std::array<uint8_t, 64> wrong_signature;
    crypto_sign_detached(
        wrong_signature.data(),
        nullptr,
        message_bytes.data(),
        message_bytes.size(),
        wrong_private_key.data()
    );

    SignatureMetadata sig{
        .key_id = "test-key",
        .algorithm = "ed25519",
        .signed_at = std::time(nullptr),
        .signature = wrong_signature
    };

    auto result = verifier_->verify(message_bytes, sig);

    EXPECT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::SIGNATURE_INVALID);
}

// Test: Tampered message fails
TEST_F(SignatureVerifierTest, TamperedMessage) {
    std::string original = "test message";
    std::vector<uint8_t> original_bytes(original.begin(), original.end());

    auto signature = signMessage(original_bytes);

    // Tamper with message
    std::string tampered = "test messag3"; // Changed 'e' to '3'
    std::vector<uint8_t> tampered_bytes(tampered.begin(), tampered.end());

    auto result = verifier_->verify(tampered_bytes, signature);

    EXPECT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::SIGNATURE_INVALID);
}

// Test: Unknown key fails
TEST_F(SignatureVerifierTest, UnknownKey) {
    std::vector<uint8_t> message = {1, 2, 3};

    SignatureMetadata signature;
    signature.key_id = "unknown-key-2099";
    signature.algorithm = "ed25519";
    signature.signed_at = std::time(nullptr);

    auto result = verifier_->verify(message, signature);

    EXPECT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::UNKNOWN_KEY);
}

// Test: Revoked key fails
TEST_F(SignatureVerifierTest, RevokedKey) {
    PublicKeyStore revoked_store({
        {
            .key_id = "revoked-key",
            .public_key = test_public_key_,
            .active = false  // Revoked
        }
    });

    SignatureVerifier revoked_verifier(revoked_store);

    std::string message = "test";
    std::vector<uint8_t> message_bytes(message.begin(), message.end());

    std::array<uint8_t, 64> signature;
    crypto_sign_detached(
        signature.data(),
        nullptr,
        message_bytes.data(),
        message_bytes.size(),
        test_private_key_.data()
    );

    SignatureMetadata sig{
        .key_id = "revoked-key",
        .algorithm = "ed25519",
        .signed_at = std::time(nullptr),
        .signature = signature
    };

    auto result = revoked_verifier.verify(message_bytes, sig);

    EXPECT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::KEY_REVOKED);
}

// Test: Manifest verification end-to-end
TEST_F(SignatureVerifierTest, ManifestVerification) {
    // Create manifest without signature
    nlohmann::json manifest;
    manifest["schema_version"] = "1.0.0";
    manifest["releases"] = nlohmann::json::array();

    std::string manifest_str = manifest.dump();
    std::vector<uint8_t> manifest_bytes(manifest_str.begin(), manifest_str.end());

    // Sign manifest
    std::array<uint8_t, 64> signature;
    crypto_sign_detached(
        signature.data(),
        nullptr,
        manifest_bytes.data(),
        manifest_bytes.size(),
        test_private_key_.data()
    );

    // Add signature to manifest
    nlohmann::json sig_json;
    sig_json["key_id"] = "test-key";
    sig_json["algorithm"] = "ed25519";
    sig_json["signed_at"] = std::time(nullptr);
    sig_json["value"] = base64_encode(signature.data(), signature.size());

    manifest["signature"] = sig_json;

    std::string signed_manifest = manifest.dump();

    // Verify
    auto result = verifier_->verifyManifest(signed_manifest);
    EXPECT_TRUE(result.has_value());
}

// Test: Downgrade attack detection
TEST(DowngradeProtection, DetectsDowngrade) {
    TemporaryFile temp_file;
    DowngradeProtection protection(temp_file.path());

    // First timestamp
    EXPECT_TRUE(protection.validateTimestamp(1000).has_value());

    // Try to downgrade
    auto result = protection.validateTimestamp(900);
    EXPECT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::DOWNGRADE_ATTACK_DETECTED);

    // Forward is OK
    EXPECT_TRUE(protection.validateTimestamp(1100).has_value());
}
```

### Integration Tests

```cpp
// Test: Package file verification with real files
TEST(SignatureVerifierIntegration, PackageFileVerification) {
    // Create temporary package file
    TemporaryDirectory temp_dir;
    auto package_path = temp_dir.path() / "test_package.zip";
    auto sig_path = temp_dir.path() / "test_package.zip.sig";

    // Write package content
    std::ofstream package_file(package_path, std::ios::binary);
    std::string package_content = "fake package data for testing";
    package_file.write(package_content.data(), package_content.size());
    package_file.close();

    // Generate keypair
    std::array<uint8_t, 32> public_key;
    std::array<uint8_t, 64> private_key;
    crypto_sign_keypair(public_key.data(), private_key.data());

    // Sign package
    std::vector<uint8_t> package_bytes(package_content.begin(), package_content.end());
    std::array<uint8_t, 64> signature;
    crypto_sign_detached(
        signature.data(),
        nullptr,
        package_bytes.data(),
        package_bytes.size(),
        private_key.data()
    );

    // Write signature file
    nlohmann::json sig_json;
    sig_json["key_id"] = "test-key";
    sig_json["algorithm"] = "ed25519";
    sig_json["signed_at"] = std::time(nullptr);
    sig_json["signature"] = base64_encode(signature.data(), signature.size());
    sig_json["file_name"] = "test_package.zip";
    sig_json["file_size"] = package_content.size();

    std::ofstream sig_file(sig_path);
    sig_file << sig_json.dump();
    sig_file.close();

    // Verify
    PublicKeyStore key_store({
        {
            .key_id = "test-key",
            .public_key = public_key,
            .active = true
        }
    });

    SignatureVerifier verifier(key_store);
    auto result = verifier.verifyPackage(package_path, sig_path);

    EXPECT_TRUE(result.has_value());
}

// Test: Performance benchmark
TEST(SignatureVerifierPerformance, VerificationSpeed) {
    // Generate keypair
    std::array<uint8_t, 32> public_key;
    std::array<uint8_t, 64> private_key;
    crypto_sign_keypair(public_key.data(), private_key.data());

    // Create 1MB message
    std::vector<uint8_t> message(1024 * 1024);
    std::fill(message.begin(), message.end(), 0x42);

    // Sign
    std::array<uint8_t, 64> signature;
    auto sign_start = std::chrono::high_resolution_clock::now();
    crypto_sign_detached(
        signature.data(),
        nullptr,
        message.data(),
        message.size(),
        private_key.data()
    );
    auto sign_end = std::chrono::high_resolution_clock::now();

    // Verify
    auto verify_start = std::chrono::high_resolution_clock::now();
    int result = crypto_sign_verify_detached(
        signature.data(),
        message.data(),
        message.size(),
        public_key.data()
    );
    auto verify_end = std::chrono::high_resolution_clock::now();

    EXPECT_EQ(result, 0);

    auto sign_duration = std::chrono::duration_cast<std::chrono::microseconds>(
        sign_end - sign_start
    );
    auto verify_duration = std::chrono::duration_cast<std::chrono::microseconds>(
        verify_end - verify_start
    );

    std::cout << "Sign 1MB: " << sign_duration.count() << "μs" << std::endl;
    std::cout << "Verify 1MB: " << verify_duration.count() << "μs" << std::endl;

    // Verification should be fast (<1ms)
    EXPECT_LT(verify_duration.count(), 1000);
}
```

---

## Dependencies

### libsodium

```bash
# macOS
brew install libsodium

# Ubuntu/Debian
sudo apt-get install libsodium-dev

# Windows (vcpkg)
vcpkg install libsodium
```

**CMakeLists.txt:**

```cmake
find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBSODIUM REQUIRED libsodium)

target_link_libraries(plugin_updater
    PRIVATE
        ${LIBSODIUM_LIBRARIES}
)

target_include_directories(plugin_updater
    PRIVATE
        ${LIBSODIUM_INCLUDE_DIRS}
)
```

### Other Dependencies

- **nlohmann/json** - JSON parsing
- **Base64 library** - Encode/decode signatures (or implement yourself, ~20 lines)

---

## Usage Examples

### In UpdateClient

```cpp
Result<Manifest> UpdateClient::fetchAndVerifyManifest() {
    // Fetch manifest JSON from server
    auto manifest_json = http_client_.get(config_.manifest_url);
    if (!manifest_json) {
        return std::unexpected(manifest_json.error());
    }

    // Verify signature
    SignatureVerifier verifier(PublicKeyStore::createDefault());
    auto verify_result = verifier.verifyManifest(*manifest_json);

    if (!verify_result) {
        telemetry_.logEvent("manifest_verification_failed", {
            {"error", verify_result.error().message()}
        });

        // Show user-friendly error
        ui_controller_.showError(
            getUserFriendlyError(verify_result.error())
        );

        return std::unexpected(verify_result.error());
    }

    // Check timestamp (downgrade protection)
    auto parsed = nlohmann::json::parse(*manifest_json);
    int64_t timestamp = parsed["signature"]["signed_at"];

    DowngradeProtection downgrade(getDowngradeProtectionPath());
    auto timestamp_result = downgrade.validateTimestamp(timestamp);
    if (!timestamp_result) {
        return std::unexpected(timestamp_result.error());
    }

    // Parse manifest
    auto manifest = Manifest::parse(*manifest_json);

    return manifest;
}
```

### In Downloader

```cpp
Result<void> Downloader::verifyDownloadedPackage(
    const std::filesystem::path& package_path) {

    // Download .sig file
    std::string sig_url = config_.download_url + ".sig";
    auto sig_content = http_client_.get(sig_url);
    if (!sig_content) {
        return std::unexpected(sig_content.error());
    }

    // Save .sig file
    auto sig_path = package_path.string() + ".sig";
    std::ofstream sig_file(sig_path);
    sig_file << *sig_content;
    sig_file.close();

    // Verify package signature
    SignatureVerifier verifier(PublicKeyStore::createDefault());

    // Use streaming for large files
    if (std::filesystem::file_size(package_path) > 100 * 1024 * 1024) {
        return verifier.verifyPackageStreaming(package_path, sig_path);
    } else {
        return verifier.verifyPackage(package_path, sig_path);
    }
}
```

---

## Key Features Summary

✅ **Ed25519** - Fast, secure, industry-standard signatures
✅ **Key rotation** - Multiple active keys for seamless transitions
✅ **Downgrade protection** - Prevents replay attacks with timestamps
✅ **Streaming verification** - Efficient for large files (>100MB)
✅ **Memory-safe** - Secure wiping of sensitive data
✅ **Dual verification** - Both manifest and package signatures
✅ **Checksum validation** - SHA-256 hash verification
✅ **Detailed errors** - Context-rich error reporting
✅ **Testable** - Comprehensive unit and integration tests
✅ **Observable** - Telemetry for security monitoring

---

## Implementation Checklist

- [ ] Install libsodium dependency
- [ ] Implement `PublicKeyStore` with embedded keys
- [ ] Implement `SignatureMetadata` structure
- [ ] Implement `SignatureVerifier` class
- [ ] Implement `verifyManifest()` method
- [ ] Implement `verifyPackage()` method
- [ ] Implement `verifyPackageStreaming()` for large files
- [ ] Implement `DowngradeProtection` class
- [ ] Implement base64 encoding/decoding
- [ ] Implement `computeSHA256()` helper
- [ ] Write unit tests for all verification paths
- [ ] Write integration tests with real libsodium
- [ ] Write performance benchmarks
- [ ] Add telemetry events
- [ ] Document key rotation procedure
- [ ] Create key generation scripts for build server

---

## Next Component

**ManifestFetcher** - Downloads manifest from server, handles caching, retries, network failures, and HTTP-specific concerns. It will use the `SignatureVerifier` we just designed.

Ready to continue?
