> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Read once and confirm it matches what you did. (Checked on 2026-12-02: the $1.00 price is the figure on the Device Management pricing page, and CloudTrail shows the thing was created with the AWS CLI.)

# Remote shell with AWS IoT secure tunneling

I wanted an SSH shell on my board when it sits behind someone else's router, with no port forwarding, no VPN and no open port on the board. AWS IoT secure tunneling does this: the board only makes outgoing connections to AWS, and when I need a shell I open a tunnel in AWS and my SSH traffic goes through it.

Terms used below:

- **AWS IoT Core**: the AWS service that devices connect to over MQTT (a small publish/subscribe message protocol).
- **Thing**: AWS's record for one device. It has a name, a certificate, and a policy that says what the device may do.
- **Tunnel**: a short-lived relay in AWS with two ends, a source (my PC) and a destination (the board). Each end gets its own token.

```mermaid
sequenceDiagram
    participant PC as My PC (ssh + localproxy)
    participant AWS as AWS secure tunneling
    participant Dev as Board (Device Client)
    Note over Dev: connected to AWS by MQTT,<br/>waiting for a tunnel notice
    PC->>AWS: open-tunnel (thing, service SSH)
    AWS->>Dev: MQTT message with the destination token
    Dev->>AWS: outgoing connection
    PC->>AWS: localproxy with the source token
    PC->>Dev: ssh to localhost:5555, carried to port 22
```

The board still checks my SSH key. A tunnel without the right key only reaches a login prompt that accepts nothing.

## 1. I created a thing that may only receive tunnel notices

I created a thing (`<device>-tunnel`) with its own certificate, using the AWS CLI as in [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning), and attached this policy. It lets the board connect under its own thing name and listen on its own tunnel topic, nothing else:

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

If someone steals the certificate, all they can do is wait for tunnel notices. The people who open tunnels need the IAM permissions `iot:OpenTunnel`, `iot:CloseTunnel`, `iot:DescribeTunnel` and `iot:ListTunnels` for that thing.

## 2. I put the AWS IoT Device Client on the board

The **AWS IoT Device Client** (v1.10.1) is AWS's program that keeps the MQTT connection and starts the device end of a tunnel. I built it with every feature off except secure tunneling. On the board it needs four files: certificate (mode 644), private key (600), endpoint and thing name, in a directory with mode 700. It refuses to start with looser permissions. A loop script restarts it if it exits, and an init script starts the loop at boot.

I made the Buildroot packages with an LLM (Claude Code, [public session](https://claude.ai/code/cshk_01CSAPnxBTBTRh5jk4ugaU6pVi3LQF38pioZ4gsNNQDvGQ)):

- **Two packages.** The client's CMake build downloads the AWS IoT Device SDK for C++ with git during configure. Buildroot must download and hash-check everything itself, so the SDK (v1.30.3, the version the client pins) became its own package: [`aws-iot-device-sdk-cpp-v2`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/base_external/package/aws-iot-device-sdk-cpp-v2). The client package, [`aws-iot-device-client`](https://github.com/cu-ecen-aeld/final-project-sawa9885/tree/main/base_external/package/aws-iot-device-client), builds against it.
- **One patch** to the client's build: no `git config --global`, no `-Werror`, shared OpenSSL, no googletest, a link order that resolves.
- **CMake 4** (Buildroot 2026.02) refused the SDK's old minimum version, so both packages pass `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`.
- Unused features are off with `-DEXCLUDE_*=ON` (jobs, Device Defender, fleet provisioning, shadows, samples).

## 3. I built localproxy on my PC

AWS's [`localproxy`](https://github.com/aws-samples/aws-iot-securetunneling-localproxy) (v3.3.1) runs on the PC and turns the tunnel into a local port. I built it on Ubuntu with CMake 3.31. It downloads its own Boost and protobuf, which took about 4 minutes.

## 4. I opened a session

With the AWS CLI signed in on my PC:

```bash
THING=<device>-tunnel
# Open the tunnel ($1.00). AWS sends the board its token by MQTT.
aws iotsecuretunneling open-tunnel \
    --destination-config thingName=$THING,services=SSH \
    --timeout-config maxLifetimeTimeoutMinutes=30 > tunnel.json
# localproxy reads the token from this variable, so it stays off the command line.
export AWSIOT_TUNNEL_ACCESS_TOKEN=$(jq -r .sourceAccessToken tunnel.json)
localproxy -r <region> -s 5555 -b 127.0.0.1 --destination-client-type V1 &
ssh -i <your key> -p 5555 root@localhost
# When done:
aws iotsecuretunneling close-tunnel --tunnel-id $(jq -r .tunnelId tunnel.json)
rm tunnel.json
```

I got a root shell on the board from my laptop on a phone hotspot, a network the board could not otherwise be reached from. Logins with no key or the wrong key were refused. With the client running, the board had no new listening port, only an outgoing connection on 443.

I ran it again on 2026-12-02, with the board on a phone hotspot. This is the terminal:

```console
$ ssh -i <my key> -p 5555 root@localhost 'echo "logged in as $(whoami) on $(hostname)"; uptime'
logged in as root on aesd-pi5
 21:24:58 up 1 min,  load average: 0.06, 0.03, 0.00

$ ssh -p 5555 -o BatchMode=yes -o IdentityFile=/dev/null root@localhost true
root@localhost: Permission denied (publickey).
```

The first login used my key. The second had no key and was refused.

The console can open the tunnel too: **Remote operations → Secure tunnels → Create tunnel**, quick setup, service SSH.

![The Create tunnel page with Quick setup (SSH) selected](images/aws-iot-create-tunnel.png)

While the session was open, the tunnel's page showed both ends connected:

![The tunnel's page: source and destination connected, status Open](images/aws-iot-tunnel-connected.png)

## What I'd tell another student

- **Use `--destination-client-type V1`** with this Device Client version. Without it the tunnel connected but SSH hung before the login banner. I lost a tunnel ($1.00) to this.
- **Cost**: $1.00 per tunnel opened (us-east-1), however long it stays open (up to 12 h). Close it when done.
- **A short network outage can go unnoticed** for up to about 20 minutes (the SDK's default MQTT keep-alive), so a tunnel opened then may not reach the board. Opening it again works.
- When I killed the client, it was back and reconnected within about 6 s.
- **A tunnel is a root shell on a device on someone else's network.** Open one only with the owner's agreement, and keep the list of people allowed to open tunnels short.

Full notes: [docs/issue15-secure-tunnel.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue15-secure-tunnel.md). AWS docs: [secure tunneling](https://docs.aws.amazon.com/iot/latest/developerguide/secure-tunneling.html).
