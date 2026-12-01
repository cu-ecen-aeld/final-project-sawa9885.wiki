> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Check the $1.00 per tunnel price against the current pricing page.
> - [ ] The tunneling thing was created with its own certificate and policy; confirm whether that was by CLI or console, and say so in step 1.
> - [ ] Screenshots needed: console "Secure tunnels → Create tunnel" (quick setup, service SSH); the tunnel's page showing both ends connected; a terminal with the SSH login through `localhost:5555` (no host names).

# Remote shell with AWS IoT secure tunneling

Open an SSH session to a device that sits behind someone else's router: no port forwarding, no VPN, no open port on the device.

## Why you would deploy it

A device in the field is on a network you do not control. You cannot SSH to it, and asking the owner to open a port is unsafe. With secure tunneling the device makes only **outgoing** connections to AWS. When you need a shell, you open a tunnel in AWS, and your SSH traffic rides through it. The project checked that the device had **no new listening port** with the client running, and got a root shell on it from a laptop on a phone hotspot, a network the device could not otherwise be reached from (issue #15, [docs/issue15-secure-tunnel.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue15-secure-tunnel.md)).

Think about it before you deploy it: a tunnel gives **a root shell on a device on a customer's network**. Open one only with the owner's agreement, close it when done, and keep the list of people allowed to open tunnels short.

## How it works

```mermaid
sequenceDiagram
    participant Eng as Your PC (ssh + localproxy)
    participant AWS as AWS IoT secure tunneling
    participant Dev as Device (AWS IoT Device Client)
    Note over Dev: always connected by MQTT, listening on<br/>$aws/things/<thing>/tunnels/notify
    Eng->>AWS: open-tunnel (thing, service SSH)
    AWS->>Dev: MQTT message with the destination token
    Dev->>AWS: WebSocket over TLS (outgoing)
    Eng->>AWS: localproxy with the source token (outgoing)
    Eng->>Dev: ssh -p 5555 root@localhost, carried through the tunnel to port 22
```

The device still checks your SSH key: a tunnel without the right key only reaches a login prompt that accepts nothing.

## What it costs

**$1.00 per tunnel opened** (us-east-1), however long it stays open (up to 12 h). The device's idle MQTT connection costs a little connection time each month. The project opened three tunnels in testing.

## 1. AWS side: a thing that may only receive tunnel notices

Create a thing (here `<device>-tunnel`) with its own certificate, as in [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning), but with this policy. It lets the device connect under its own thing name and listen on its own tunnel topic, nothing else:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "iot:Connect",
      "Resource": "arn:aws:iot:<region>:*:client/${iot:Connection.Thing.ThingName}",
      "Condition": { "Bool": { "iot:Connection.Thing.IsAttached": "true" } } },
    { "Effect": "Allow", "Action": "iot:Subscribe",
      "Resource": "arn:aws:iot:<region>:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/tunnels/notify" },
    { "Effect": "Allow", "Action": "iot:Receive",
      "Resource": "arn:aws:iot:<region>:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/tunnels/notify" }
  ]
}
```

A stolen device certificate can then only wait for tunnel notices for its own thing. The people who may open tunnels need the IAM permissions `iot:OpenTunnel` (and `iot:CloseTunnel`, `iot:DescribeTunnel`, `iot:ListTunnels`) for that thing.

## 2. Device side: the AWS IoT Device Client

The device runs AWS's **AWS IoT Device Client** (v1.10.1), built with every feature switched off except secure tunneling. It gets four files: certificate (mode 644), private key (600), endpoint and thing name, in a directory with mode 700. The client refuses to start with looser permissions. A small loop script restarts it if it exits, and an init script starts that loop after everything else.

### How the Buildroot packages were made

The packages were written with an LLM (Claude Code, [public session](https://claude.ai/code/cshk_01CSAPnxBTBTRh5jk4ugaU6pVi3LQF38pioZ4gsNNQDvGQ)) and fixed until they built and ran:

- **Two packages.** The client's own CMake build downloads the AWS IoT Device SDK for C++ with git while it configures. Buildroot must download everything itself and check a hash, so the SDK (v1.30.3, the version the client pins) is a package of its own, built as static libraries with Buildroot's OpenSSL, and the client is built against it.
- **One patch** to the client's build: no `git config --global`, no `-Werror`, shared OpenSSL, no googletest, a link order that resolves.
- **CMake 4** (in Buildroot 2026.02) refuses the SDK's old minimum version: both packages pass `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`.
- Features switched off at build time with `-DEXCLUDE_*=ON`: jobs, Device Defender, fleet provisioning, shadows, samples.

The package files: [`aws-iot-device-sdk-cpp-v2`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/base_external/package/aws-iot-device-sdk-cpp-v2) and [`aws-iot-device-client`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/base_external/package/aws-iot-device-client).

## 3. Your PC: localproxy

AWS's [`localproxy`](https://github.com/aws-samples/aws-iot-securetunneling-localproxy) (v3.3.1 in the project) runs on your PC and turns the tunnel into a local port. The project built it on Ubuntu with CMake 3.31; it downloads its own Boost and protobuf (about 4 minutes).

## 4. Open a session

On your PC, with the AWS CLI signed in:

```bash
THING=<device>-tunnel
# Open the tunnel ($1.00). AWS sends the device its token by MQTT.
aws iotsecuretunneling open-tunnel \
    --destination-config thingName=$THING,services=SSH \
    --timeout-config maxLifetimeTimeoutMinutes=30 > tunnel.json
# The source end listens on localhost:5555. The token goes in an environment variable, not the command line.
export AWSIOT_TUNNEL_ACCESS_TOKEN=$(jq -r .sourceAccessToken tunnel.json)
localproxy -r <region> -s 5555 -b 127.0.0.1 --destination-client-type V1 &
ssh -p 5555 root@localhost
# When done:
aws iotsecuretunneling close-tunnel --tunnel-id $(jq -r .tunnelId tunnel.json)
rm tunnel.json
```

`--destination-client-type V1` is required with this Device Client version: without it the tunnel connects but SSH hangs before the login banner (the project lost one tunnel to this).

The console can open the tunnel too: **Remote operations → Secure tunnels → Create tunnel**, quick setup, service SSH. *(screenshot needed)*

## What the project found

- Killing the client: it was back and reconnected within about 6 s; the device's other programs did not notice.
- AWS unreachable: the client keeps retrying by itself and reconnects when it can.
- A short network outage can go unnoticed for up to about 20 minutes (the SDK's default MQTT keep-alive), so a tunnel opened in that window may not reach the device. Opening it again then works.
