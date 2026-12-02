> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] My function registers a **LoRaWAN gateway** (AWS IoT Core for LoRaWAN). The generic MQTT-thing permissions in step 1 were **not** built or tested. Keep them, or cut them?
> - [ ] Check that the line on AWS's own fleet provisioning (not used here) is fair and current.

# Automatic provisioning at first boot

Provisioning means giving a device its own identity in AWS IoT Core (Amazon's service that devices connect to): a certificate and private key it uses to log in. [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning) takes a few minutes per device and a person who copies secret files around. I made my device ask the cloud for its own certificate the first time it boots, so the only per-device step is writing the SD card.

| | Manual | Automatic |
|---|---|---|
| Per device | Create a certificate, copy files to the board | Flash the card |
| Secret files on the PC | Yes | No |
| Same image on every device | No | Yes |

## How it works

A device cannot just ask for a certificate, because anyone could ask. So the flash script puts a **one-time secret** (64 random hex characters) on each card. The cloud keeps only its SHA-256 **fingerprint** (a hash, not secret) in an **allow-list**, and hands out one certificate per secret.

```mermaid
sequenceDiagram
    participant PC as PC (flash script)
    participant Dev as Device
    participant Fn as Function (Lambda)
    participant IoT as AWS IoT
    PC->>Dev: image + secret
    PC->>Fn: fingerprint stored as "unused"
    Dev->>Fn: HTTPS POST {device id, secret}
    Fn->>IoT: create certificate
    Fn-->>Dev: certificate, key, endpoint
    Dev->>IoT: connects
```

## Steps

**1. I deployed the AWS side.** **Lambda** runs a function on request, **DynamoDB** is a table, and **CloudFormation** creates AWS resources from a template. With the AWS CLI signed in, I ran:

```bash
provisioning/deploy.sh
```

It ran my host tests, then created the function, its public URL, an IAM role (the function's permissions), the allow-list table and a log group.

The stack's Resources tab in the CloudFormation console lists seven resources:

| Logical ID | Type |
|---|---|
| AllowListTable | AWS::DynamoDB::Table |
| Function | AWS::Lambda::Function |
| FunctionLogGroup | AWS::Logs::LogGroup |
| FunctionRole | AWS::IAM::Role |
| FunctionUrl | AWS::Lambda::Url |
| UrlInvokePermission | AWS::Lambda::Permission |
| UrlPermission | AWS::Lambda::Permission |

The role allows only what the function does. For a generic MQTT device it would need about these (my role has the LoRaWAN equivalents):

- `iot:CreateKeysAndCertificate`, `iot:UpdateCertificate`, `iot:DeleteCertificate`
- `iot:CreateThing`, `iot:AttachThingPrincipal`, `iot:AttachPolicy` (on one fixed policy)
- `iot:DescribeEndpoint`
- `dynamodb:UpdateItem` on the allow-list, and writing its own log

It cannot add fingerprints. Only the flash script does that.

**2. I flashed a card.** In an elevated PowerShell:

```powershell
scripts/flash-gateway.ps1 -DiskNumber <n> -Force
```

It wrote the image, put `provision.secret` and `provision.url` on the boot partition, stored the fingerprint as `unused`, and ended with `RESULT ok`. It never prints the secret.

This is the allow-list table today, read with `aws dynamodb scan` (fingerprints left out). All three secrets have been used, so none of them works again:

| created_at | label | state | used_at |
|---|---|---|---|
| 2026-11-19T02:28:48Z | issue10 re-provision test | used | 2026-11-19T02:38:46Z |
| 2026-11-19T02:31:10Z | issue10-e2e-pi5 | used | 2026-11-19T02:33:18Z |
| 2026-11-21T07:42:09Z | (none) | used | 2026-11-21T07:44:26Z |

**3. I booted it with nothing typed.** On the device:

1. An init script moved the secret and URL into `/etc` (mode 0600).
2. My client script waited up to 60 s for NTP to set the clock.
3. It posted the device ID and secret over HTTPS with `curl` (secret on standard input, never on a command line).
4. The function marked the fingerprint `used` in one conditional write, so a secret works once, and returned the certificate.
5. The client installed the files (0600), deleted the secret and started the real client.

It was connected **14.5 s after the DHCP lease**, 28 s after the kernel started.

My function registers a LoRaWAN gateway, so it shows up in the console under **Manage → LPWAN devices → Gateways**:

![The LoRaWAN Gateways page in the AWS IoT console](images/aws-iot-lorawan-gateways.png)

**4. I rebooted.** It logged `no provisioning request`. The function received 0 requests.

**5. I tried bad secrets.** The same secret again got HTTP 409. A random one got HTTP 403. Both were logged and nothing was created in AWS.

**6. I took the network away.** On a running board I stopped the network for 100 s and started the client as the boot does (not a cold boot). It failed 5 times, waiting 5, 10, 20, 40, then 60 s plus some randomness, and connected 57 s after the network returned.

## What I'd tell another student

- Wait for the clock before HTTPS. My Pi has no RTC battery, and TLS rejects the server with a wrong date.
- WSL2 could not open my PC's card reader (`wsl --mount` does not support removable media), so the flash script is PowerShell.
- The secret sits on the card in the clear until first boot. Someone who copies the card first can provision once in its place.
- If the reply is lost (power cut in that second), the secret is used up. Flash the card again.
- AWS IoT Core has a built-in alternative, **fleet provisioning** (devices share a "claim" certificate and trade it for their own). I did not use or test it.

## Links

- [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning)
- Design and full results: [docs/issue10-provisioning.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue10-provisioning.md)
- Code: [`provisioning/`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/provisioning) (function and template)
