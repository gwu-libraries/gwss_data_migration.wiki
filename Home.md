## Source 

1. Attach the EBS volume to the EC2 instance (AWS console)
   - You'll need the EC2 instance ID
   - From Volumes on the EC2 dashboard, select the volume, then `Actions`->`Attach volume`
2. Mount the volume
   - `lsblk` to identify the volume. (Assuming `xvde` is the volume name in what follows)
   - `sudo mkfs -t xfs /dev/xvde` (If using a new volume)
   - `sudo mkdir /data/migration` (Mount point)
   - `sudo mount /dev/xvde /data/migration` (Mount volume)
3. Clone migration tools repo
   - `git clone https://github.com/gwu-libraries/fcrepo_migration_tools.git`
4. Install Java 11, create export directory, set permissions
   -  `cd fcrepo_migration_tools`
   -  `bash migrate.sh install`
5. Run initial export (this exports everything at the `rest/prod` endpoint, skipping audit files)
   - `tmux`
   - `bash migrate.sh export`
   - [crtl-b-d to detach terminal session
   - monitor Fedora Docker logs for progress
6. Finish export, removing audit paths
   - `bash ./migrate.sh export_rest`
   - `docker build -t fcrepo_pytools -f Dockerfile-pytools .`
   - `docker run --rm -v /data/migration/fedora-4.7.5-export:/data fcrepo_pytools remove-audits --ttl /data/rest.ttl`
7. Create RDF database
   - `docker run --rm -v /data/migration:/data fcrepo_pytools parse-graph --root /data/fedora-4.7.5-export --output /data/gwss-rdf`
8. Run migration script to create zipped files for batched import. Run script once for each Admin Set in the respository.
   - `docker run --rm -v /data/migration:/data fcrepo_pytools extract-to-bulkrax --admin-set=ETDs`
9. Unmount the EBS volume
   - `sudo umount /data/migration`
10. In the AWS console, detach the volume and attach to the Hyrax 5 instance. (Note that instances must be in the same region and subnet.)

## Target

11. Attach EBS volume 
    - `sudo mkdir -p /data/migration`
    - `mount /dev/xvde /data/migration` (assuming the volume is named `xvde`)
12. Create a group to match the group within the Rails app containers. (This will ensure permissions are correctly applied when running the migration script)
    - `sudo groupadd -g 8983 hyrax5`
    - `sudo usermod -a -G hyrax5 ubuntu` (assuming `ubuntu` is the logged in user)
13. Add group permissions (for writing) to the folder containing the files to be imported. 
    - `sudo chgrp -R /data/migration/bulkrax-imports`
    - `sudo chmod -R g+w /data/migration/bulkrax-imports`
14. Create a `compose.override.yml` file in the project home directory, in order to establish a bind mount to the migrated data, as follows:
```
services:
    rails:
        volumes:
            - /data/migration/bulkrax-imports:/app/scholarspace/tmp/imports
    worker:
        volumes:
            - /data/migration/bulkrax-imports:/app/scholarspace/tmp/imports
```


`ls /data/migration/bulkrax-imports/*.zip  > /data/migration/bulkrax-imports/zip_files.txt`

`sed -i 's/\/data\/migration\/bulkrax-imports\//tmp\/imports\//' /data/migration/bulkrax-imports/zip_files.txt`

```
nextfile=`sed -e \\\$$'{w/dev/stdout\n;d}' -i~ /data/migration/bulkrax-imports/zip_files.txt`
```
```
while [[ ! -z ${nextfile//$'\n'/} ]]; do
   nextfile=`sed -e \\\$$'{w/dev/stdout\n;d}' -i~ /data/migration/bulkrax-imports/zip_files.txt`
   echo $nextfile
done
```
```