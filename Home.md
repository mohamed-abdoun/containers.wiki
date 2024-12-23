

## 1. **Set Up a New Namespace**

Use the `unshare` command to create an isolated namespace.

### Command:
```bash
sudo unshare --mount --uts --ipc --net --pid --fork --user --map-root-user bash
```

### Test:
- **Verify PID Namespace**: Run `ps aux` inside the new shell. You should see only your current process and its children.
- **Verify UTS Namespace**: Change the hostname and check it:
  ```bash
  hostname mycontainer
  hostname  # Should return "mycontainer"
  ```

---

## 2. **Set Up a Root Filesystem**

Containers require an isolated root filesystem. Use `debootstrap` or a prebuilt minimal root filesystem.

### Command:
#### Install `debootstrap`:
```bash
sudo apt-get install debootstrap
```

#### Create a Minimal Debian Filesystem:
```bash
sudo debootstrap stable /path/to/newroot http://deb.debian.org/debian
```

#### Bind-Mount the Filesystem:
```bash
sudo mount --bind /path/to/newroot /path/to/newroot
```

#### Enter the Filesystem with `chroot`:
```bash
sudo chroot /path/to/newroot /bin/bash
```

### Test:
- **Verify Filesystem Isolation**: Inside the `chroot` shell, run `ls /`. The directory structure should match the minimal filesystem created by `debootstrap`, not your host system.

---

## 3. **Set Up Cgroups for Resource Isolation**

Cgroups are used to limit resources like memory, CPU, and I/O for the container.

### Command:
#### Create a Memory Cgroup:
```bash
sudo mkdir -p /sys/fs/cgroup/memory/mycontainer
echo 500M | sudo tee /sys/fs/cgroup/memory/mycontainer/memory.limit_in_bytes
echo $$ | sudo tee /sys/fs/cgroup/memory/mycontainer/cgroup.procs
```

### Test:
- **Verify Memory Limit**: Check the memory limit inside the cgroup:
  ```bash
  cat /sys/fs/cgroup/memory/mycontainer/memory.limit_in_bytes
  ```
  It should show `500000000` (500 MB).

---

## 4. **Configure Networking**

Create an isolated network namespace and connect it to the host using virtual Ethernet interfaces.

### Command:
#### Create a Network Namespace:
```bash
sudo ip netns add mycontainer
```

#### Create Virtual Ethernet Interfaces:
```bash
sudo ip link add veth0 type veth peer name veth1
```

#### Assign One Interface to the Namespace:
```bash
sudo ip link set veth1 netns mycontainer
```

#### Configure IP Addresses:
- For the host (`veth0`):
  ```bash
  sudo ip addr add 192.168.1.1/24 dev veth0
  sudo ip link set veth0 up
  ```
- For the container (`veth1`):
  ```bash
  sudo ip netns exec mycontainer ip addr add 192.168.1.2/24 dev veth1
  sudo ip netns exec mycontainer ip link set veth1 up
  ```

#### Enable External Connectivity (Optional):
Add NAT rules for internet access from inside the container:
```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE
```

### Test:
- **Verify Network Namespace**: List network interfaces inside the namespace:
  ```bash
  sudo ip netns exec mycontainer ip addr show
  ```
- **Ping Host from Container**: Inside the network namespace, test connectivity to the host:
  ```bash
  sudo ip netns exec mycontainer ping -c 3 192.168.1.1
  ```

---

## 5. **Run a Process Inside the Container**

Start a process (e.g., `bash`) in your isolated environment.

### Command:
Use `chroot` to run a process inside your container's root filesystem:

```bash
sudo chroot /path/to/newroot /bin/bash
```

Alternatively, if you want to combine namespaces and root filesystem isolation in one step:

```bash
sudo unshare --mount --uts --ipc --net --pid --fork --user --map-root-user chroot /path/to/newroot /bin/bash
```

### Test:
- **Verify Process Isolation**: Run `ps aux` inside the container shell and compare it with processes running on the host.
- **Verify Filesystem Isolation**: Check that `/` corresponds to your minimal filesystem by running `ls /`.



