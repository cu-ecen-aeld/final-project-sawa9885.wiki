> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] The project's function registers a **LoRaWAN gateway** (AWS IoT Core for LoRaWAN). The generic version below, which makes an MQTT thing instead, was **not** built or tested. Keep the page as a design with the tested numbers, or cut it down?
> - [ ] Check that mentioning AWS's own fleet provisioning (not used here) is fair and current.
> - [ ] Screenshots needed: the CloudFormation stack's resources tab after `deploy.sh`; the DynamoDB allow-list with one `unused` and one `used` entry (fingerprints cropped); the thing list after a first boot.

# Automatic provisioning at first boot

[Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning) takes a few minutes per device and a person who copies secret files around. With automatic provisioning, **the only per-device step is writing the SD card**: every device gets the same image, and a freshly flashed device asks the cloud for its own certificate the first time it boots.

The project did this in issue #10 (design and results: [docs/issue10-provisioning.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue10-provisioning.md)). A card flashed by the script and booted with nothing typed was connected to AWS **28 s after the kernel started**.

## The idea: the device pulls its credentials

A device cannot simply ask "please give me a certificate": anyone could ask. So each card gets a **one-time secret** when it is written. The cloud keeps only a fingerprint (SHA-256) of that secret, and hands out exactly one certificate per secret.

```mermaid
sequenceDiagram
    participant PC as PC (flash script)
    participant Card as Device (first boot)
    participant Fn as Provisioning function (AWS Lambda)
    participant List as Allow-list (DynamoDB)
    participant IoT as AWS IoT
    PC->>Card: write image + random secret + function address
    PC->>List: store SHA-256(secret) as "unused"
    Note over Card: boots, gets network, waits for the clock
    Card->>Fn: HTTPS POST {device id, secret}
    Fn->>List: mark fingerprint "used" (only if "unused")
    Fn->>IoT: create certificate, attach it to the device
    Fn-->>Card: certificate, private key, endpoint
    Note over Card: installs them (0600), deletes the secret, starts its client
    Card->>IoT: connects with its own certificate
```

Why not the MAC address or serial number as the proof? Because they are not secret: anyone who learns one could claim to be that device.

## The parts

| Part | What it does | In the project |
|---|---|---|
| Flash script (PC) | Writes the image, makes a 256-bit random secret, writes it to the card's boot partition, records only its fingerprint | [`scripts/flash-gateway.ps1`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/scripts/flash-gateway.ps1) (PowerShell, because the card reader is on Windows) |
| Allow-list | Fingerprints with a state, `unused` or `used`. Marking one used is a single conditional write, so a secret works once | A DynamoDB table |
| Provisioning function | Public HTTPS address. Checks the secret, creates the credentials, returns them as JSON | AWS Lambda in Python, [`provisioning/`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/provisioning) |
| First-boot client (device) | Started by an init script. Does nothing if credentials exist; otherwise asks the function, retrying until it gets an answer | [`gateway-provision`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/base_external/rootfs_overlay/usr/sbin/gateway-provision), a shell script using `curl` and `jq` |

## AWS-side setup

The project creates everything with one CloudFormation template ([`provisioning/template.yaml`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/provisioning/template.yaml)) and one command:

```bash
provisioning/deploy.sh
```

It runs the host tests, then creates a stack with the function, its public address (a Lambda function URL), its IAM role, the DynamoDB table and a log group. *(screenshot needed: the stack's resources tab)*

The function's role allows **only** what it does. For a generic MQTT device it would need about these IoT actions (the project's role has the LoRaWAN equivalents instead):

- `iot:CreateKeysAndCertificate`, `iot:UpdateCertificate`, `iot:DeleteCertificate`
- `iot:CreateThing`, `iot:AttachThingPrincipal`, `iot:AttachPolicy` (on one fixed policy)
- `iot:DescribeEndpoint`
- `dynamodb:UpdateItem` on the allow-list table, and writing its own log

It must **not** be able to add fingerprints: only the flash script does that.

## What happens on the device

1. An init script moves the secret and the function's address from the boot partition into `/etc` (mode 0600).
2. The client waits up to 60 s for NTP to set the clock (TLS fails before that).
3. It posts the device ID and the secret over HTTPS. `curl` reads the secret from standard input, so it never appears on a command line.
4. **200**: it installs the files, deletes the secret, and starts the real client. **403** (unknown secret) or **409** (already used): it gives up until the next boot. **No answer or 5xx**: it tries again after 5, 10, 20, 40 s, then every 60 s, so a device powered on before the network works still gets there.

Tested results from issue #10:

| Case | Result |
|---|---|
| First boot, Ethernet | Connected 14.5 s after the DHCP lease, nothing typed |
| Second boot | `no provisioning request`; the function received 0 requests |
| Same secret again | HTTP 409, logged, nothing created in AWS |
| Unknown secret | HTTP 403, logged, nothing created in AWS |
| No network for 100 s | 5 failed tries with growing gaps, connected 57 s after the network returned |

## Limits to know

- The secret is on the card in clear until first boot. Someone who copies the card before then can provision once in its place.
- If the answer is lost (power cut in that second), the secret is used up: flash the card again.
- The function's address is public. Requests without a valid secret cost one failed write and one log line.
- AWS IoT Core has a built-in alternative, **fleet provisioning** (devices share a "claim" certificate and exchange it for their own). The project did not use or test it; the design above was chosen so that each card's proof is unique and works only once.
