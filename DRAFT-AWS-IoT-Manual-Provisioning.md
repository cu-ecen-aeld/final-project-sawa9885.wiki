> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] The console steps (section 2B) were not done in this project: the CLI route (2A) was. Check the click path against the current console, or cut 2B.
> - [ ] Screenshots needed for 2B: "Create things" page; "Configure device certificate" with "Auto-generate a new certificate"; the policy JSON editor; the download page with the four files.
> - [ ] Confirm the example names (`pi-demo-1`, `demo/pi-demo-1/hello`) suit the course.

# Manual provisioning

Give **one** device its own identity in AWS IoT Core by hand: a thing, a certificate with its private key, and a policy that lets it do one thing. This is the right method for a handful of devices and for learning. For many devices, see [Automatic provisioning at first boot](DRAFT-AWS-IoT-Automatic-Provisioning).

**Before and after**

```mermaid
flowchart LR
    subgraph before["Before"]
        d1["Device:<br/>no credentials"]
        a1["AWS IoT Core:<br/>does not know it"]
    end
    subgraph after["After"]
        d2["Device:<br/>certificate, private key,<br/>endpoint (mode 0600)"]
        a2["AWS IoT Core:<br/>thing + certificate + policy,<br/>attached to each other"]
        d2 -- "connects as pi-demo-1" --> a2
    end
    before --> after
```

The project did this with the script [`scripts/create-health-thing.sh`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/scripts/create-health-thing.sh) (issue #13). The steps below are what it runs, with a neutral name.

## 1. Choose names and write the policy

Pick a thing name, which will also be the MQTT client ID, and one topic. Here: thing `pi-demo-1`, topic `demo/pi-demo-1/hello`.

Save this as `policy.json`, with your region and account ID filled in (`aws sts get-caller-identity --query Account --output text` prints the account ID; keep it out of public pages):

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

This certificate may connect only as `pi-demo-1` and publish only to that one topic. In the project, a connect with another client ID or a publish to another topic was refused: AWS closed the connection.

## 2A. Create everything with the AWS CLI (tested)

Run on your PC, in an empty folder **outside** your git repo:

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

You now have three files: `device.crt`, `device.key` and `endpoint`. AWS does not keep the private key: if you lose `device.key`, make a new certificate.

## 2B. Or create it in the AWS console (not tried in this project)

1. AWS IoT console, **All devices → Things → Create things → Create single thing**. Name it `pi-demo-1`. *(screenshot needed)*
2. **Device certificate: Auto-generate a new certificate.** *(screenshot needed)*
3. **Policies: Create policy**, switch the editor to JSON, paste `policy.json`, save, and tick it. *(screenshot needed)*
4. **Download** the device certificate, the private key and the Amazon root CA. *(screenshot needed)*
5. **Settings** shows the **Device data endpoint**: save it in a file called `endpoint`.

## 3. Put the files on the device

Copy the three files to the device, for example into `/etc/demo-iot/`, readable by root only:

```bash
scp device.crt device.key endpoint root@<device>:/etc/demo-iot/
ssh root@<device> 'chmod 700 /etc/demo-iot && chmod 600 /etc/demo-iot/*'
```

The project does not use `scp`: the files go on the SD card's FAT boot partition, and an init script ([`S35provision`](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/base_external/rootfs_overlay/etc/init.d/S35provision)) moves them into `/etc` at the next boot with mode 0600 and deletes them from the card. That way nothing secret is ever in the image.

Two traps the project hit:
- The **Windows** AWS CLI writes files with CR LF line ends. A host name with a CR on the end fails DNS ("Host name was invalid"). Strip it (`tr -d '\r'`).
- The device's **clock** must be right before it connects (see the [top page](DRAFT-AWS-IoT-Core-on-Embedded-Linux)).

## 4. Verify

Publish one message from the device and watch it arrive: [Publishing MQTT to AWS IoT Core](DRAFT-Publishing-MQTT-to-AWS-IoT-Core), steps 2 and 3.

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

Setting a certificate to INACTIVE is also how you **revoke** a device: its next connection is refused.
