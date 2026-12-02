> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] The console route (step 2B) was not done in this project. Check the click path against the current console, or cut 2B.
> - [ ] Screenshots needed for 2B (marked below).
> - [ ] Confirm the example names (`pi-demo-1`, `demo/pi-demo-1/hello`) suit the course.

# Manual provisioning

This is how I gave one device its own identity in AWS IoT Core by hand. AWS IoT Core is Amazon's service that devices connect to over MQTT (a small publish/subscribe message protocol). Doing it by hand is fine for a few devices and is a good way to learn; for many devices, see [Automatic provisioning at first boot](DRAFT-AWS-IoT-Automatic-Provisioning).

Three things get created in AWS:
- a **thing**: the device's name in AWS;
- a **certificate** and its **private key**: the device's login;
- a **policy**: a list of what that certificate is allowed to do.

```mermaid
flowchart LR
    pc["My PC: AWS CLI"] -- "create thing,<br/>certificate, policy" --> aws["AWS IoT Core"]
    pc -- "device.crt, device.key,<br/>endpoint" --> dev["Device"]
    dev -- "connects as pi-demo-1" --> aws
```

I did this with a script, [`scripts/create-health-thing.sh`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/scripts/create-health-thing.sh). The steps below are the commands it runs, with a neutral name.

## 1. Pick names and write the policy

I picked a thing name, which is also the MQTT client ID, and one topic: thing `pi-demo-1`, topic `demo/pi-demo-1/hello`.

I saved this as `policy.json`, with my region and account ID filled in. `aws sts get-caller-identity --query Account --output text` prints the account ID. Keep it out of public pages.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "iot:Connect",
      "Resource": "arn:aws:iot:<region>:<account-id>:client/pi-demo-1" },
    { "Effect": "Allow", "Action": "iot:Publish",
      "Resource": "arn:aws:iot:<region>:<account-id>:topic/demo/pi-demo-1/hello" }
  ]
}
```

This lets the certificate connect only as `pi-demo-1` and publish only to that topic. When I tried another client ID or another topic, AWS closed the connection.

## 2A. Create everything with the AWS CLI (what I did)

I ran this on my PC, in an empty folder outside my git repo:

```bash
aws iot create-thing --thing-name pi-demo-1
aws iot create-policy --policy-name pi-demo-1 --policy-document file://policy.json
CERT_ARN=$(aws iot create-keys-and-certificate --set-as-active \
    --certificate-pem-outfile device.crt --private-key-outfile device.key \
    --query certificateArn --output text)
aws iot attach-policy --policy-name pi-demo-1 --target "$CERT_ARN"
aws iot attach-thing-principal --thing-name pi-demo-1 --principal "$CERT_ARN"
aws iot describe-endpoint --endpoint-type iot:Data-ATS --query endpointAddress --output text > endpoint
```

That left three files: `device.crt`, `device.key` and `endpoint` (the host name the device connects to). AWS does not keep the private key. If you lose `device.key`, make a new certificate.

## 2B. Or use the AWS console (not tried in this project)

1. AWS IoT console, **All devices → Things → Create things → Create single thing**. Name it `pi-demo-1`.
   *Screenshot to add: "Create things" page*
2. **Device certificate: Auto-generate a new certificate.**
   *Screenshot to add: "Configure device certificate" with "Auto-generate a new certificate"*
3. **Policies: Create policy**, switch the editor to JSON, paste `policy.json`, save, and tick it.
   *Screenshot to add: the policy JSON editor*
4. **Download** the device certificate, the private key and the Amazon root CA.
   *Screenshot to add: the download page with the four files*
5. **Settings** shows the **Device data endpoint**. Save it in a file called `endpoint`.

## 3. Put the files on the device

I copied the three files to the SD card's FAT boot partition. At the next boot, an init script ([`S35provision`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/base_external/rootfs_overlay/etc/init.d/S35provision)) moved them into `/etc` with mode 0600 and deleted them from the card. That way nothing secret is ever in the image.

If your device is on the network with SSH, copying them over works too. I did not use this:

```bash
scp device.crt device.key endpoint root@<device>:/etc/demo-iot/
ssh root@<device> 'chmod 700 /etc/demo-iot && chmod 600 /etc/demo-iot/*'
```

## 4. Check it works

I published one message from the device and watched it arrive: [Publishing MQTT to AWS IoT Core](DRAFT-Publishing-MQTT-to-AWS-IoT-Core), steps 2 and 3.

## 5. Clean up

To remove the device again (what `create-health-thing.sh delete` does):

```bash
aws iot detach-thing-principal --thing-name pi-demo-1 --principal "$CERT_ARN"
aws iot detach-policy --policy-name pi-demo-1 --target "$CERT_ARN"
aws iot update-certificate --certificate-id "${CERT_ARN##*/}" --new-status INACTIVE
aws iot delete-certificate --certificate-id "${CERT_ARN##*/}"
aws iot delete-policy --policy-name pi-demo-1
aws iot delete-thing --thing-name pi-demo-1
```

Setting a certificate to INACTIVE is also how you revoke a device: its next connection is refused.

## What went wrong

- The Windows AWS CLI wrote `endpoint` with CR LF line ends. The host name then had a CR on the end and DNS failed with "Host name was invalid". Strip it with `tr -d '\r'`.
- The device's clock must be right before it connects, or TLS rejects the server. See the [top page](DRAFT-AWS-IoT-Core-on-Embedded-Linux).

## Links

- [AWS IoT Core on Embedded Linux](DRAFT-AWS-IoT-Core-on-Embedded-Linux)
- [Automatic provisioning at first boot](DRAFT-AWS-IoT-Automatic-Provisioning)
- [Publishing MQTT to AWS IoT Core](DRAFT-Publishing-MQTT-to-AWS-IoT-Core)
- [AWS IoT Core developer guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)
