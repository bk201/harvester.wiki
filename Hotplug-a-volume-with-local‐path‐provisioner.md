- Prepare a disk. Assume the disk on the host is `/dev/sdb` , we make a fs on it and mount to `/opt/ssd/local-path-provisioner`
    
    ```bash
    sgdisk -Z /dev/sdb
    sgdisk -n 1:0:0 /dev/sdb
    mkfs.ext4 /dev/sdb1
    mkdir /opt/ssd
    mount /dev/sdb1 /opt/ssd
    mkdir /opt/ssd/local-path-provisioner
    ```

- Write a elemental cloud-init file to mount the SSD on boot.

    Get the UUID of the partition.
    ```
    $ blkid /dev/sdb1
    /dev/sda1: UUID="9c9d2cc4-8960-43ee-970e-fea43656efe1" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="f77686b9-3057-4d00-9628-41b2a68efc93"
    ```

    Create a file `/oem/91_mount.yaml` with the content:
    ```yaml
    name: Mount SSD
    stages:
      boot:
      - commands:
        - mount -U 9c9d2cc4-8960-43ee-970e-fea43656efe1 /opt/ssd
    ```
    
- Install local-path-provisioner
    
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.26/deploy/local-path-storage.yaml
    ```
    
- Config local-path-provisioner by edit its cm:
    
    ```bash
    kubectl edit cm local-path-config -n local-path-storage
    ```
    
    Update `config.json`, assume VM will run on `node3` here:
    
    ```yaml
      config.json: |-
        {
                "nodePathMap":[
                {
                        "node":"DEFAULT_PATH_FOR_NON_LISTED_NODES",
                        "paths":["/opt/local-path-provisioner"]
                },
                {
                        "node":"node3",
                        "paths":["/opt/ssd/local-path-provisioner"]
                }
                ]
        }
    ```
    
    Update `setup`
    
    ```yaml
      setup: |-
        #!/bin/sh
        set -eu
        mkdir -m 0777 -p "$VOL_DIR"
        IMG="$VOL_DIR/disk.img"
        if [ ! -e "$IMG" ]; then
          truncate -s "$VOL_SIZE_BYTES" "$IMG"
        fi
    ```
    
- Create a PVC with local-path-provisioner. Remember to change the **namespace** and **storage** accordingly.
    
    ```bash
    cat <<EOF | kubectl apply -f -
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      namespace: harvester-public
      name: local-path-pvc
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: local-path
      resources:
        requests:
          storage: 100Gi
    EOF
    ```
    
- Create a VM
- Use the GUI to attach the volume `local-path-pvc` to the VM.