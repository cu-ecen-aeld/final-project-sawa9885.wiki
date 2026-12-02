> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Step 3 uses `-m`. I only ran `mosquitto_pub` with `-s` (message from standard input) and `-r` (retained). Run the `-m` form once from the Pi or a PC and paste the result.
> - [ ] Screenshot needed: MQTT test client showing the `demo/pi-demo-1/hello` message. The screenshot below is my project's health report (gateway EUI in the topic): replace it.
> - [ ] Screenshot needed: MQTT test client, "Subscribe to a topic" form.

# Publishing MQTT to AWS IoT Core

This page shows how I sent one MQTT message from an embedded Linux board to AWS IoT Core and watched it arrive in the AWS console. MQTT is a small publish/subscribe protocol: a device sends a message to a topic on a broker, and the broker passes it to everyone subscribed. AWS IoT Core is Amazon's hosted MQTT broker, an easy way to get board data into the cloud.

Before you start you need a device identity from [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning): thing `pi-demo-1`, a policy that allows only topic `demo/pi-demo-1/hello`, and the files `device.crt`, `device.key` and `endpoint` in `/etc/demo-iot/`.

```mermaid
flowchart LR
    dev["Device<br/>mosquitto_pub"] -- "TLS, port 8883,<br/>device certificate" --> broker["AWS IoT Core"]
    broker -- "same topic" --> client["MQTT test client<br/>(AWS console)"]
```

Terms:

- **Topic**: the message's address, a path like `demo/pi-demo-1/hello`. `+` matches one level when you subscribe, `#` matches the rest.
- **Client ID**: the name the device connects as. It must match what the policy allows (here the thing name).
- **QoS 1**: the broker acknowledges the message. `mosquitto_pub -q 1` waits for that, so exit status 0 means the broker has it.
- **Retained** (`-r`): the broker keeps the last message on the topic for later subscribers. The policy then also needs `iot:RetainPublish`.

## 1. Put `mosquitto_pub` on the board

In Buildroot I selected `BR2_PACKAGE_MOSQUITTO=y` and turned the broker off (`# BR2_PACKAGE_MOSQUITTO_BROKER is not set`), since I only needed the client. I also selected `BR2_PACKAGE_CA_CERTIFICATES=y` for the Amazon root CA and set the clock with NTP. My image ended up with mosquitto 2.0.

## 2. Subscribe in the console

1. I opened the AWS IoT console, **Test → MQTT test client**.
2. Under **Subscribe to a topic** I entered `demo/#` and clicked **Subscribe**.

*Screenshot to add: MQTT test client, "Subscribe to a topic" form.*

## 3. Publish one message

On the device:

```bash
D=/etc/demo-iot
mosquitto_pub -h "$(cat $D/endpoint)" -p 8883 \
    --cafile /etc/ssl/certs/ca-certificates.crt \
    --cert $D/device.crt --key $D/device.key \
    -i pi-demo-1 -t demo/pi-demo-1/hello -q 1 \
    -m '{"msg": "hello from the Pi", "uptime_s": 123}'
echo "exit status $?"
```

Exit status 0 means the broker accepted it. The message should appear in the test client with its topic and time. I have not run this exact `-m` form yet; I published with `-s` (message from standard input) and `-r`. I first tested my credentials from a Linux PC (WSL) with the same three files.

*Screenshot to add: MQTT test client with the `demo/pi-demo-1/hello` message.*

In my project, a daemon called gwmon runs `mosquitto_pub` every 5 minutes with a health report ([details](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue13-health.md)). This is what one of those messages looked like:

![A JSON message in the AWS IoT MQTT test client](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/issue13-mqtt-test-client.png)

## 4. Read a retained message from the command line

If you published with `-r`:

```bash
aws iot-data get-retained-message --topic demo/pi-demo-1/hello \
    --endpoint-url "https://$(aws iot describe-endpoint --endpoint-type iot:Data-ATS --query endpointAddress --output text)"
```

The payload comes back base64-encoded.

## What went wrong

- **Exit status 7, "The connection was lost."** I tried another topic and another client ID on purpose. AWS closed the connection both times because the policy did not allow them.
- **Endpoint file with a CR at the end.** The Windows AWS CLI wrote the endpoint with a Windows line ending. Strip the CR before using the file on Linux.
- **TLS fails right after boot.** My Pi has no RTC battery, so the clock is wrong at every cold boot and TLS to AWS IoT Core failed until NTP set the time.

## Links

- [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning)
- [AWS IoT Core on Embedded Linux](DRAFT-AWS-IoT-Core-on-Embedded-Linux)
- [AWS IoT Core: MQTT](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)
