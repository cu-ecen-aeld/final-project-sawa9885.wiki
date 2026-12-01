> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Cost section: check the current AWS prices; this page only states the one price the project measured.
> - [ ] Decide whether the "How these pages were made" section stays.
> - [ ] Screenshot needed: the AWS IoT console home page, with the menu entries the other pages use (All devices, Security, Message routing, Remote operations, MQTT test client).

# AWS IoT Core on an embedded Linux device

These pages show how to connect a small Linux device (here a Raspberry Pi 5 running a Buildroot image) to **AWS IoT Core**, send it data, and reach it remotely. They are written for someone who has never used AWS IoT. Everything on them was done on real hardware in the final project [Raspberry Pi 5 LoRaWAN gateway](Project-Overview); where a step was not tried in exactly the form shown, the page says so.

## What AWS IoT Core is

AWS IoT Core is a service in Amazon's cloud that devices connect to over the internet. At its centre is an **MQTT broker**: devices publish small messages to named **topics**, and other programs subscribe to those topics. Around it are a registry of devices and a security system.

```mermaid
flowchart LR
    dev["Your device<br/>(embedded Linux)"]
    subgraph aws["AWS IoT Core"]
        broker["MQTT broker"]
        reg["Registry of things"]
        sec["Certificates and policies"]
    end
    app["Your PC, a dashboard,<br/>or another AWS service"]
    dev -- "MQTT over TLS, port 8883<br/>device certificate" --> broker
    broker --> app
    sec -. "checks every connect,<br/>publish and subscribe" .-> broker
```

The words you will meet on every page:

| Word | Meaning |
|---|---|
| **Thing** | The registry entry for one device. Just a name with optional attributes. |
| **Certificate** | An X.509 certificate and its private key. The device proves who it is with them when it connects. AWS keeps the certificate; only the device has the private key. |
| **Policy** | A JSON document that says what a certificate may do: connect with which client ID, publish or subscribe to which topics. Anything not allowed is refused. |
| **Endpoint** | The host name of your account's MQTT broker, like `<endpoint>-ats.iot.<region>.amazonaws.com`. Every account has its own. |
| **Topic** | A name like `devices/pi-1/temperature`. Topics are created by using them. |

A device needs **one certificate, attached to one thing, with one policy**. Getting those onto the device is called **provisioning**.

## What you need

- An AWS account, and the **AWS CLI** on your PC, signed in (`aws sts get-caller-identity` must work). All the pages use one region; the project used `us-east-1`.
- On the device: TLS (OpenSSL), the **CA certificate bundle** (Buildroot package `ca-certificates`), and a **correct clock**. A board without a clock battery starts with the wrong date, and TLS then rejects AWS's server certificate. Run NTP (the project used `chrony`) and wait for it before connecting.
- A way to get files onto the device without putting them in your git repo or your image. The project copies them to the SD card's boot partition, and an init script moves them into `/etc` at boot.

## The pages

| Page | What you will do |
|---|---|
| [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning) | Create a thing, certificate and policy by hand, put them on one device, check that it connects. Start here. |
| [Automatic provisioning at first boot](DRAFT-AWS-IoT-Automatic-Provisioning) | Let a freshly flashed device ask the cloud for its own credentials, so many devices need no hand work. |
| [Publishing MQTT to AWS IoT Core](DRAFT-Publishing-MQTT-to-AWS-IoT-Core) | Send a message from the device with `mosquitto_pub` and watch it arrive. |
| [Remote shell with AWS IoT secure tunneling](DRAFT-Remote-Shell-with-AWS-IoT-Secure-Tunneling) | Open an SSH session to a device behind someone else's firewall, without opening any port. |

## What it costs

AWS IoT Core bills per connection time and per message, and secure tunneling per tunnel. The one price the project measured: **$1.00 for each secure tunnel opened** (us-east-1), whatever its length. A device that publishes a small message every few minutes is a light load, but check [AWS IoT Core pricing](https://aws.amazon.com/iot-core/pricing/) and [Device Management pricing](https://aws.amazon.com/iot-device-management/pricing/) for current numbers, and delete what you created when you are done (each page says how).

## Keep secrets out of your repo

The private key is the device's identity: anyone with it can be that device. Never commit it. Add `*.key`, `*.pem` and `*.crt` to `.gitignore`, keep downloaded files in a folder outside the repo, and do not paste them into a chat. The endpoint host name is not a secret, but it identifies your account; leave it out of public logs too.

## How these pages were made

The project's code was written with an LLM (Claude Code), in chat sessions that are public and linked from the repo's [README](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#ai-use). The LLM wrote the Buildroot packages, scripts and first drafts; every step was then run on the hardware and against AWS, and the results pages in [docs/](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/docs) record what worked and what did not.
