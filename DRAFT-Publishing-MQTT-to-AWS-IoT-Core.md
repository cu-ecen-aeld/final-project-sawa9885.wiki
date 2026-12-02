> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Read once and confirm it matches what you did.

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

![The MQTT test client, Subscribe to a topic form](images/aws-iot-mqtt-test-client-subscribe.png)

## 3. Publish one message

On the device:

```bash
D=/etc/demo-iot
echo '{"hello":"world"}' | mosquitto_pub -h "$(cat $D/endpoint)" -p 8883 \
    --cafile /etc/ssl/certs/ca-certificates.crt \
    --cert $D/device.crt --key $D/device.key \
    -i pi-demo-1 -t demo/pi-demo-1/hello -q 1 -s
echo "exit status $?"
```

`-s` makes the message all of standard input, so I piped it in. Exit status 0 means the broker accepted it. In my project I ran this form with `-r` added, first from a Linux PC (WSL) with the same three files, then from the Pi. Both times exit status was 0 and the message was in AWS IoT Core.

On 2026-12-02 I ran exactly this command from a Linux PC (WSL), with the three files made on the [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning) page. It printed `exit status 0`, and the message showed up in the test client:

![The hello message from pi-demo-1 in the MQTT test client](images/aws-iot-mqtt-hello-received.png)

The same command with `-t demo/other` printed `Error: The connection was lost.` and exit status 7, because the policy allows only the one topic.

In my project, a daemon called gwmon runs `mosquitto_pub` every 5 minutes with a health report on standard input ([details](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue13-health.md)). I subscribed to `aesd/gateway/+/health` in the test client and one of those reports arrived:

![The health report from my project arriving in the AWS IoT MQTT test client](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/issue13-mqtt-test-client.png)

*The health report from my project arriving in the MQTT test client.*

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
