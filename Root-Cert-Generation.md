# Root Certificate Generation

Unified Attestation requires RSA and ECDSA root cert/key pairs. Use OpenSSL and update `config.yaml` with the resulting file paths.

## RSA root
```bash
openssl genrsa -out ua_root_rsa.key.pem 2048
openssl req -x509 -new -key ua_root_rsa.key.pem -sha256 -days 3650 \
  -subj "/C=DE/O=Unified Attestation/CN=UA Root RSA" \
  -out ua_root_rsa.crt.pem
```

## ECDSA root
```bash
openssl ecparam -name prime256v1 -genkey -noout -out ua_root_ecdsa.key.pem
openssl req -x509 -new -key ua_root_ecdsa.key.pem -sha256 -days 3650 \
  -subj "/C=DE/O=Unified Attestation/CN=UA Root ECDSA" \
  -out ua_root_ecdsa.crt.pem
```

## Update config.yaml
```
ua_root_rsa_cert_path: /app/root/ua_root_rsa.crt.pem
ua_root_rsa_private_key_path: /app/root/ua_root_rsa.key.pem
ua_root_ecdsa_cert_path: /app/root/ua_root_ecdsa.crt.pem
ua_root_ecdsa_private_key_path: /app/root/ua_root_ecdsa.key.pem
```

For local dev, point to your local absolute paths.
