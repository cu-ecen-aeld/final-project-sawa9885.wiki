> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] The project published with `mosquitto_pub -s` (message from standard input) and `-r` (retained). The `-m` form in step 2 was not run in this exact form; run it once from the Pi or a PC and paste the result.
> - [ ] Screenshot needed: the MQTT test client with the `demo/pi-demo-1/hello` message from step 2. The existing screenshot below is the project's health report and shows the gateway's EUI in its topic (already public in the repo, but project-specific): replace it.
> - [ ] Screenshot needed: MQTT test client, "Subscribe to a topic" form.

# Publishing MQTT to AWS IoT Core

Send a message from an embedded Linux device to AWS IoT Core and watch it arrive. You need a device with its own certificate and a one-topic policy from [Manual provisioning](DRAFT-AWS-IoT-Manual-Provisioning): thing `pi-demo-1`, topic `demo/pi-demo-1/hello`, files `device.crt`, `device.key` and `endpoint` in `/etc/demo-iot/`.

## How MQTT works here

```mermaid
flowchart LR
    dev["Device<br/>mosquitto_pub"] -- "1. TLS connect, port 8883,<br/>client ID pi-demo-1, device certificate" --> broker["AWS IoT Core<br/>MQTT broker"]
    dev -- "2. PUBLISH to demo/pi-demo-1/hello" --> broker
    broker -- "3. delivers to every subscriber" --> client["MQTT test client<br/>in the AWS console"]
```

- **Topic**: the message's address, a path like `demo/pi-demo-1/hello`. Subscribers can use wildcards: `demo/+/hello` matches every device.
- **QoS 1**: the broker acknowledges the message; `mosquitto_pub -q 1` waits for that before it exits, so its exit status tells you whether the message arrived.
- **Retained**: with `-r`, the broker keeps the last message on that topic and gives it to anyone who subscribes later. Handy for "latest status" messages. The policy then also needs `iot:RetainPublish`.
- **Client ID**: must match what the policy allows (here the thing name). Two connections with the same client ID kick each other off.

## 1. Put `mosquitto_pub` on the device

In Buildroot, select the **mosquitto** package (`BR2_PACKAGE_MOSQUITTO=y`). You only need its client, so turn the broker off (`# BR2_PACKAGE_MOSQUITTO_BROKER is not set`). Also select **ca-certificates** for the Amazon root CA, and make sure the clock is set by NTP. The project's image has mosquitto 2.0 this way (issue #13).

## 2. Publish one message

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

Exit status 0 means the broker accepted it. You can run the same command from a Linux PC with the same three files: that is the quickest way to test new credentials.

## 3. Watch it arrive

1. AWS IoT console, **MQTT test client** (under Test). *(screenshot needed: subscribe form)*
2. **Subscribe to a topic**: `demo/#`. Subscribe.
3. Run step 2 again. The message appears with its topic and time.

This is what a message looked like in the project (gwmon's health report, published every 5 minutes):

![A JSON message in the AWS IoT MQTT test client](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/issue13-mqtt-test-client.png)

From the command line instead, for a retained message:

```bash
aws iot-data get-retained-message --topic demo/pi-demo-1/hello \
    --endpoint-url "https://$(aws iot describe-endpoint --endpoint-type iot:Data-ATS --query endpointAddress --output text)"
```

(The payload comes back base64-encoded.)

## When it does not work

| Symptom | Likely cause |
|---|---|
| Exit status 7, connection closed right after connecting | The policy does not allow this client ID or this topic. The project saw exactly this when it tried another topic and another client ID. |
| TLS or certificate error | The device's clock is wrong, or the CA bundle is missing. |
| "Host name was invalid" | The `endpoint` file has a CR at the end (written on Windows). |
| Nothing in the test client | You subscribed to a different topic, or you are in a different AWS region in the console. |

## Doing it from a program

To publish regularly, call `mosquitto_pub` from your program or a cron job, or use an MQTT library (for example `libmosquitto`, which the same package installs). The project's daemon runs `mosquitto_pub` as a child process with a time limit, so a slow network can never block its main loop: see [docs/issue13-health.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue13-health.md) if you need that pattern.
