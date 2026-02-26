## Prepping the source instance

1. Attach the EBS volume to the EC2 instance (AWS console)
2. Mount the volume
   - `lsblk` to identify the volume. (Assuming `xvde` is the volume name in what follows)
   - `sudo mkfs -t xfs /dev/xvde` (If using a new volume)
   - `sudo mkdir /data/migration` (Mount point)
   - `sudo mount /dev/xvde /data/migration` (Mount volume)