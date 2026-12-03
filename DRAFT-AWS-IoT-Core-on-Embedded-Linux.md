> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Read once and confirm it matches what you did. (Prices were checked against the two AWS pricing pages on 2026-12-02.)

# AWS IoT Core on an embedded Linux device

For my final project, [Raspberry Pi 5 LoRaWAN gateway](Project-Overview), I connected a Pi 5 running Buildroot to AWS IoT Core. These pages show what I did, step by step. Where a step was not tried in exactly the form shown, the page says so.

## What AWS IoT Core is

AWS IoT Core is an Amazon cloud service that devices connect to. At its centre is an **MQTT broker**, a server that passes small messages. Devices publish to named **topics**, and other programs subscribe to them.

```mermaid
flowchart LR
    dev["Your device<br/>(embedded Linux)"]
    broker["AWS IoT Core<br/>MQTT broker"]
    app["Your PC or<br/>another AWS service"]
    dev -- "MQTT over TLS, port 8883<br/>device certificate" --> broker
    broker --> app
```

![The AWS IoT console home page with its left menu](images/aws-iot-console-home.png)

The things list (**Manage → All devices → Things**) with the two things my project uses:

![The Things list in the AWS IoT console](images/aws-iot-things-list.png)

| Word | Meaning |
|---|---|
| **Thing** | The registry entry for one device. |
| **Certificate** | An X.509 certificate and private key. The device proves who it is with them. |
| **Policy** | A JSON document saying which client ID and topics a certificate may use. |
| **Endpoint** | The host name of your account's broker, like `<endpoint>-ats.iot.<region>.amazonaws.com`. |
| **Topic** | A name like `devices/pi-1/temperature`. Topics are created by using them. |

A device needs one certificate, attached to one thing, with one policy. Getting those onto the device is called **provisioning**.

## What I built with it

- A gateway that registers itself with AWS at first boot.
- Health reports the gateway publishes to AWS IoT Core over MQTT.
- A remote SSH shell to the gateway through AWS, with no open port.

## What you need

- An AWS account and the AWS CLI on your PC, signed in. `aws sts get-caller-identity` must work. I used region `us-east-1`.
- On the device: OpenSSL, the Buildroot package `ca-certificates`, and a correct clock. My Pi has no clock battery, so it boots with the wrong date and TLS rejects AWS. I ran `chrony` (NTP) and waited for it before connecting.

## The pages, in order

1. [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning): create a thing, certificate and policy by hand and check that one device connects. Start here.
2. [Automatic provisioning at first boot](DRAFT-AWS-IoT-Automatic-Provisioning): a freshly flashed device asks the cloud for its own credentials.
3. [Publishing MQTT to AWS IoT Core](DRAFT-Publishing-MQTT-to-AWS-IoT-Core): send a message with `mosquitto_pub` and watch it arrive.
4. [Remote shell with AWS IoT secure tunneling](DRAFT-Remote-Shell-with-AWS-IoT-Secure-Tunneling): SSH to a device behind someone else's firewall.

## What I'd tell another student

- **Cost.** For one board this is close to free. In us-east-1 on 2026-12-02: a connected device costs $0.08 per million minutes, LoRaWAN messages cost $2.30 per million, and a new account gets 500,000 messages and 2,250,000 connection minutes free for 12 months. The exception is secure tunneling: $1.00 for each tunnel opened, whatever its length. Prices change, so check [AWS IoT Core pricing](https://aws.amazon.com/iot-core/pricing/) and [Device Management pricing](https://aws.amazon.com/iot-device-management/pricing/), and delete what you create when you are done.
- **Secrets.** Anyone with the private key can be your device. Add `*.key`, `*.pem` and `*.crt` to `.gitignore`.

## How these pages were made

I wrote the project's code with an LLM (Claude Code), in public chat sessions linked from the [README](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#ai-use). I ran every step on the hardware and against AWS, and the pages in [docs/](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/docs) record what worked and what did not.
