#Day 9
 # requirements.txt

Flask==1.0  # Old and has known vulnerabilities
requests==2.19.1  # Outdated with SSL-related issues
Django==2.2.10  # Vulnerable to XSS and SQL injection
 <!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Vulnerable Page</title>
    <!-- jQuery version with known vulnerabilities -->
    <script src="https://code.jquery.com/jquery-1.11.1.min.js"></script>
</head>
<body>
    <h1>Hello Vulnerable World!</h1>
    <script>
        $(document).ready(function () {
            alert("This uses outdated jQuery!");
        });
    </script>
</body>
</html>


 # Dockerfile
FROM python:3.6  # Deprecated and vulnerable

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
 https://wayground.com/join?gc=50168220
 name: "CodeQL"

on:
  push:
    branches: [ "main" ]
  pull_request:
    # The branches below must be a subset of the branches above
    branches: [ "main" ]
  schedule:
    - cron: '0 3 * * 1'  # every Monday at 3 AM

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest

    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'python' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v3
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v3

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v3
  from cryptography.fernet import Fernet

# Generate and save a key
def generate_key():
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

# Load the previously generated key
def load_key():
    return open("secret.key", "rb").read()

# Encrypt a message
def encrypt_message(message: str, key: bytes) -> bytes:
    f = Fernet(key)
    encrypted = f.encrypt(message.encode())
    return encrypted

# Decrypt a message
def decrypt_message(encrypted_message: bytes, key: bytes) -> str:
    f = Fernet(key)
    decrypted = f.decrypt(encrypted_message)
    return decrypted.decode()


if _name_ == "_main_":
    generate_key()
    key = load_key()

    original_message = "TopSecret123"
    encrypted = encrypt_message(…
 from Crypto.Cipher import AES
import hashlib

# 🚫 Hardcoded secret key
SECRET_KEY = 'my_weak_secret'  # CodeQL will detect this as hardcoded secret

# 🚫 Weak hash function (MD5)
def get_md5_hash(data):
    return hashlib.md5(data.encode()).hexdigest()

# 🚫 Using ECB mode (Electronic Codebook)
def encrypt_message(message):
    key = SECRET_KEY.ljust(16)[:16].encode()  # force to 16 bytes
    cipher = AES.new(key, AES.MODE_ECB)
    padded_message = message + ' ' * (16 - len(message) % 16)  # naive padding
    encrypted = cipher.encrypt(padded_message.encode())
    return encrypted

def decrypt_message(encrypted):
    key = SECRET_KEY.ljust(16)[:16].encode()
    cipher = AES.new(key, AES.MODE_ECB)
    decrypted = cipher.decrypt(encrypted).decode().strip()
    return decrypted

if _name_ == "_main_":
    message = "SensitiveData123"
    
    # Hashing (bad practice: MD5)
    print("MD5 Hash:", get_md5_hash(message))

    # Encryption (bad practice: ECB mode, hardcoded key)
    encrypted = encrypt_message(message)
    print("Encrypted:", encrypted)

    decrypted = decrypt_message(encrypted)
    print("Decrypted:", decrypted)