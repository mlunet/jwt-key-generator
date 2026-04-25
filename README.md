# JWT Secret Key Generator

Java utility to generate cryptographically secure secret keys for **HS256** algorithms. This tool ensures that your JWT implementation meets the minimum entropy requirements for secure token signing.

## Features

- **HS256 Compliant**: Generates keys with the exact length (256-bit) required by the algorithm.
- **Secure Randomness**: Leverages the JJWT library's internal security providers.
- **Base64 Encoding**: Outputs the key in a human-readable string format.

## Prerequisites

- **Java 21** or higher.
- **JJWT Library** (io.jsonwebtoken:jjwt-api).

## Usage

1. **Clone the repository**:
    ```bash
    git clone [https://github.com/mlunet/jwt-key-generator.git](https://github.com/mlunet/jwt-key-generator.git)
    ```
2. **Run the Main class**:
The program will output a secure string:
    ```plaintext
    Your key: ...[Base64_encoded_string]...
    ```