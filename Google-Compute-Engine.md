The following example demonstrates how to create a UEFI-bootable image
for Google Compute Engine and deploy it using the Google Cloud CLI.

For Confidential VMs see the [AMD SEV-SNP version](https://github.com/usbarmory/go-boot/wiki/Google-Compute-Engine-(AMD-SEV%E2%80%90SNP)).

Set the following environment variables:

```
# /dev/loopX device for disk.raw
export LOOP_DEV=/dev/loop0

# mount point for disk.raw
export MNT_POINT=/tmp/go-boot-disk/

# unique gcloud bucket name
export BUCKET=go-boot-$(date +%s)-bucket
```

Creation of the raw image:

```
git clone https://github.com/usbarmory/go-boot && cd go-boot
make efi CONSOLE=com1

dd if=/dev/zero of=disk.raw bs=1M count=100
sudo losetup -f disk.raw
sudo mkfs.vfat -F 32 $LOOP_DEV
sudo mount $LOOP_DEV $MNT_POINT
sudo mkdir -p $MNT_POINT/EFI/BOOT
sudo cp go-boot.efi $MNT_POINT/EFI/BOOT/BOOTX64.EFI
# confidential VMs are always loading the EFI image from shimx64.efi
# regardless of Secure Boot configuration
sudo cp go-boot.efi $MNT_POINT/EFI/BOOT/shimx64.efi
sudo sync
sudo umount -l $MNT_POINT
sudo losetup -d $LOOP_DEV
tar -cvzf go-boot-disk.raw.tar.gz disk.raw
```

Upload of the raw image to a Google Cloud bucket and creation of
a confidential instance:

```
gcloud storage buckets create gs://$BUCKET
gcloud storage cp go-boot-disk.raw.tar.gz gs://$BUCKET
gcloud compute images create go-boot-image \
    --source-uri gs://$BUCKET/go-boot-disk.raw.tar.gz \
    --architecture=X86_64 \
    --guest-os-features=UEFI_COMPATIBLE

gcloud compute instances create go-boot-instance \
    --machine-type=t2d-standard-1 \
    --maintenance-policy=TERMINATE \
    --zone=europe-west1-b \
    --metadata="serial-port-enable=1" \
    --private-network-ip 10.132.0.2 \
    --image=go-boot-image
```

Connect to go-boot serial console:

```
gcloud compute connect-to-serial-port go-boot-instance --zone=europe-west1-b --port=1
```

Stop and delete instance:

```
gcloud storage rm gs://$BUCKET/go-boot-disk.raw.tar.gz
gcloud storage buckets delete gs://$BUCKET
gcloud compute instances stop go-boot-instance --zone europe-west1-b
gcloud compute instances delete go-boot-instance --zone europe-west1-b
gcloud compute images delete go-boot-image
```
