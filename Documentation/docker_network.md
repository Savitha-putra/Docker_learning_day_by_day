# Docker Network Drivers: `bridge`, `host`, and `none`

## 1. Quick Mental Model (How to Explain It to New Students)

Before running a single command, give students this **Apartment Building Analogy**:

| Driver | Real-World Analogy | IP Address | How Traffic Enters/Leaves | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **`bridge`** *(Default)* | **Gated Apartment Complex:** Each flat has an internal intercom number (`172.18.0.x`), and a main security gate forwards outside visitors to the right flat (`-p 8080:80`). | Private container IP (`172.17.x.x` or `172.18.x.x`) | **Port Mapping (`-p`)** & NAT (`iptables`) | Multi-container apps (Web + API + DB) on a single host |
| **`host`** | **Living in the Same House:** No separate room lock or intercom. If you shout on port `80`, everyone outside hears you directly on the house's main address. | **No separate IP** (uses the Linux host's IP directly) | Direct binding to host NIC (zero NAT overhead) | High-throughput proxies, network monitoring agents, low-latency workloads |
| **`none`** | **Soundproof Bunker (Air-Gapped):** Only a loopback interface (`127.0.0.1`) exists inside. No cables, no Wi-Fi, no outside world. | `127.0.0.1` only (`lo` interface) | **Blocked** (zero external network access) | Batch jobs, offline data crunching, security sandboxes |

---

## 2. How They Work Under the Hood (Linux Internals)

When Docker creates networks, it uses three native Linux kernel primitives—no magic:
1. **Network Namespaces (`netns`):** Gives a container its own isolated routing table, firewall rules, and network interfaces.
2. **`veth` Pairs (Virtual Ethernet Cables):** A virtual patch cable with two ends—one end (`eth0`) sits inside the container's namespace, and the other end (`vethXXXX`) plugs into a Linux bridge on the host.
3. **Linux Bridge (`docker0` / `br-<id>`) + `iptables` NAT:** Acts like a virtual Layer-2 switch connecting all containers on that bridge, while `iptables` `MASQUERADE` / `DNAT` rules translate traffic to and from the host's physical NIC (`eth0`).

### Visual Architecture

```text
[bridge driver]
Container A (eth0: 172.18.0.2) <──veth──┐
                                        ├──> [Linux Bridge: br-appnet] ──> iptables NAT ──> Host eth0
Container B (eth0: 172.18.0.3) <──veth──┘      (Embedded DNS: 127.0.0.11)

[host driver]
Container C ──(Shares Host Network Namespace directly)──> Host eth0 (No veth, No NAT, No -p needed)

[none driver]
Container D ──> [lo: 127.0.0.1 ONLY]  (No eth0, no veth, completely air-gapped)

```

---

## 3. Hands-On Lab 1: `bridge` Driver (Default vs. User-Defined)

Here is a super-simple, jargon-free guide to understanding Docker's custom bridge network (`academy-net`). Instead of heavy Linux terms (`iptables`, `DNAT`, `veth`, `IPAM`), this uses a **Gated Office Building** story so you can visualize every single command immediately—and teach it easily to your students too.

---

```markdown
# Docker Custom Bridge Network: The Zero-Jargon Guide

## 1. The One-Story Picture: "The Gated Office Building"

Forget Linux kernel terms for 2 minutes. Picture your computer (the Linux host) as a **City**, and a Docker network as a **Gated Office Building**:

1. **`docker network create academy-net`** = You build a brand-new gated office building called **Academy Building** with its own private intercom system.
2. **Containers inside `academy-net` (without `-p`)** = Employees sitting in private rooms *inside* the building. They can call each other using their **first names** (`web-backend`), because the building receptionist knows who sits in which room.
3. **Containers on the default network (`docker0`)** = People standing in a **different building** across the street. Security guards block them from entering or even calling your building.
4. **`-p 8081:80`** = You open **Main Gate #8081** on the street and tell the security guard: *"Anyone who walks up to Gate 8081 from outside, send them straight to Room 80 (`web-public`) inside!"*

---

## 2. Every Step Explained in Plain English

### Step 1: Build the Private Office Building
```bash
docker network create --driver bridge academy-net

```

* **What you just did:** You created a private virtual Wi-Fi router / switch inside Docker named `academy-net`.
* **Why we do this:** By default, Docker puts all containers in one old shared room (`docker0`) where containers **cannot** find each other by name. Creating your own network fixes that.

---

### Step 2: Check the Address Range (Subnet) & Main Router (Gateway)

```bash
docker network inspect academy-net --format '{{range .IPAM.Config}}Subnet: {{.Subnet}} | Gateway: {{.Gateway}}{{end}}'

```

* **What you will see:** Something like `Subnet: 172.18.0.0/16 | Gateway: 172.18.0.1`
* **Plain English meaning:**
* **Subnet (`172.18.0.0/16`):** Docker reserved internal phone numbers `172.18.0.2`, `172.18.0.3`, `172.18.0.4`... for containers that join this building.
* **Gateway (`172.18.0.1`):** The main exit door. If a container inside `academy-net` needs to download something from the internet (like `apk add curl`), traffic goes out through `.1`.



---

### Step 3: Put a "Secret" Backend Server Inside (No `-p` Flag!)

```bash
docker run -d --name web-backend --network academy-net nginx:1.27-alpine

```

* **What you just did:** You started an Nginx web server named `web-backend` and plugged it into `academy-net` (it usually gets IP `172.18.0.2`).
* **Notice what is missing:** There is **no `-p` flag**.
* **What this means:**
* **From your browser / laptop (`localhost`):** Nobody can reach `web-backend`. The outside doors are locked.
* **From other containers inside `academy-net`:** `web-backend` is wide open on port `80`.
* **Real-world use:** Databases (PostgreSQL, Redis) and internal APIs always run like this—hidden from the public internet, visible only to your own app containers.



---

### Step 4: Bring a Friend Inside & Call `web-backend` by Name

```bash
docker run --rm --network academy-net alpine:3.20 sh -c "
  apk add -q curl &&
  echo '--- DNS Lookup via 127.0.0.11 ---' &&
  nslookup web-backend &&
  echo '--- HTTP Request by Container Name ---' &&
  curl -sI http://web-backend | head -n 1
"

```

* **What happens step by step:**
1. `--network academy-net` puts this temporary Alpine container inside the **same building**.
2. `nslookup web-backend` asks Docker's built-in receptionist (`127.0.0.11`): *"Hey, what is the IP address of `web-backend`?"* Docker replies: `172.18.0.2`.
3. `curl -sI http://web-backend` connects to `172.18.0.2:80` and gets back `HTTP/1.1 200 OK`.


* **Why this matters:** You never have to look up or hardcode IP addresses like `172.18.0.2`. You just use the container name (`http://web-backend`).

---

### Step 5: Test Security from Outside the Building (Default Network)

```bash
docker run --rm alpine:3.20 ping -c 2 -W 1 web-backend || echo "BLOCKED: Different bridge networks cannot resolve or reach each other!"

```

* **Notice what is missing:** We did **not** pass `--network academy-net` here! So Docker placed this Alpine container in the default network (`docker0`).
* **Why it fails (2 reasons):**
1. **It doesn't know the name:** The default network has no receptionist, so `web-backend` is unknown (`bad address`).
2. **The firewall blocks the connection:** Even if you type the raw IP (`ping 172.18.0.2`), Docker's firewall blocks traffic between two separate networks.


* **Why this matters:** If you run Project A on `project-a-net` and Project B on `project-b-net`, they cannot spy on or break each other.

---

### Step 6: Open One Public Door (`-p 8081:80`) for Users

```bash
docker run -d --name web-public --network academy-net -p 8081:80 nginx:1.27-alpine
curl -sI http://localhost:8081 | head -n 1

```

* **What `-p 8081:80` actually does:**
* Left side (`8081`) = Port on **your computer** (the outside street).
* Right side (`80`) = Port inside **`web-public`** (the room inside the building).


* **How the full chain works in real projects:**
```text
User Browser ──> localhost:8081 ──> [web-public] ──> http://web-backend (private!)
                   (Public Door)      (Frontend)        (Backend API / DB)

```


* `web-public` has **one foot facing outside** (`-p 8081:80`) so users can reach it, and **one foot inside `academy-net**` so it can talk privately to `web-backend`.



---

## 3. Cheat-Sheet Summary (4 Golden Rules to Remember)

| Command / Flag | Plain English Meaning |
| --- | --- |
| `docker network create my-net` | Create a private room where containers can talk using `--name`. |
| `--network my-net` | Put this container inside that private room. |
| **No `-p` flag** | Keep this container **private** (only other containers in `my-net` can reach it). |
| **`-p 8081:80`** | Open a **public doorway** from host port `8081` into container port `80`. |

---

## 4. Clean Up Command

```bash
docker rm -f web-backend web-public && docker network rm academy-net

```

```


```
Here is the same zero-jargon, story-driven Markdown guide for **`host`** and **`none`** network drivers—easy for you to digest and ready to share directly with your students.

---

```markdown
# Docker `host` & `none` Network Drivers: The Zero-Jargon Guide

## 1. Continuing Our Story: Two More Living Arrangements

In the `bridge` lab, containers lived inside a **Gated Office Building** with private room numbers (`172.18.0.x`) and a security guard (`-p`) at the front gate. Now compare that with `host` and `none`:

1. **`--network host` = "Living Directly in the Main House (No Bedroom Doors)"**
   * Docker does **not** build a separate room or give the container its own IP address.
   * The container moves straight into your Linux host computer's living room. Whatever port the app opens (`80`), it opens **directly on your host computer**.
2. **`--network none` = "Locked Inside a Soundproof Vault (Zero Wi-Fi, Zero Cables)"**
   * Docker puts the container in a sealed room with no Ethernet cable, no Wi-Fi, and no phone line.
   * It can only talk to **itself** (`127.0.0.1`), and nothing from outside can ever reach it.

---

## 2. Lab 2: `host` Driver — Every Step in Plain English

### Step 1: Run Nginx Directly on the Host's Network
```bash
docker run -d --name web-host --network host nginx:1.27-alpine

```

* **Notice what is missing:** There is **no `-p 8080:80` flag** here!
* **Why we don't use `-p`:** With `bridge`, `-p` acts like a translator forwarding a host port to a private container port. With `host`, there is **no translation**—Nginx binds straight to **Port 80 of your actual Linux machine**.
* **What happens if you pass `-p 8080:80` anyway?** Docker ignores it and prints a warning (`Published ports are discarded when using host network mode`).

---

### Step 2: Open Port 80 Directly on Your Host

```bash
curl -sI http://localhost:80 | head -n 1

```

* **What you will see:** `HTTP/1.1 200 OK`
* **Why this works immediately:** Even though we never mapped any port, Nginx is listening directly on your host's `localhost:80` and your host's public/LAN IP address.
* **Real-world use:** High-speed reverse proxies or monitoring agents (like Prometheus `node-exporter`) that need zero network translation overhead or direct access to host network stats.

---

### Step 3: Peek Inside the Container's Network Cards

```bash
docker exec web-host ip addr show | grep -E "^[0-9]+:|inet "

```

* **What you will see:** Your actual Linux host's network interfaces (`eth0`, `wlan0`, `docker0`, `lo`) and your host's real IP address!
* **Plain English meaning:** Normally, `docker exec` shows only a container's tiny virtual network card (`172.18.0.2`). Because `--network host` skips network isolation, the container sees the **exact same network cards as your host OS**.

---

### Step 4: Check `docker inspect` for a Container IP

```bash
docker inspect web-host --format 'IPAddress: "{{.NetworkSettings.IPAddress}}"'

```

* **What you will see:** `IPAddress: ""` (completely blank!).
* **Why it is blank:** Docker never assigned a separate `172.x.x.x` IP to this container—its IP *is* your host machine's IP.

---

### Important Classroom Demo: The Port Collision Trap

If you try running a **second** Nginx container with `--network host`:

```bash
docker run -d --name web-host-2 --network host nginx:1.27-alpine
docker logs web-host-2

```

* **What happens:** It crashes immediately with `Address already in use`!
* **Why:** Both containers are sharing the **same host machine**, and two apps cannot listen on Port `80` at the exact same time. *(Note: On Docker Desktop for Windows/Mac, `--network host` shares the background Linux VM's network rather than Windows/Mac `localhost` unless host networking is turned on in Docker Desktop settings.)*

---

## 3. Lab 3: `none` Driver — Every Step in Plain English

### Step 1: Launch a Container Inside an Air-Gapped Bunker

```bash
docker run -d --name sandbox-none --network none alpine:3.20 sleep 3600

```

* **What you just did:** You started a container with `--network none` and kept it awake for 1 hour (`sleep 3600`) so we can inspect its insides.
* **Why we do this:** Imagine running untrusted code, processing sensitive financial files, or converting offline videos where you want **100% guarantee** the container cannot leak data to the internet or scan other containers.

---

### Step 2: Check Network Cards Inside the Container

```bash
docker exec sandbox-none ip addr show

```

* **What you will see:** Only **`1: lo`** (`127.0.0.1/8`). There is **no `eth0**` network card at all!
* **Plain English meaning:** Docker literally did not plug any virtual network cable into this container. Only the internal "talk-to-myself" loopback device (`lo`) exists.

---

### Step 3: Test Localhost vs. Outside Internet

```bash
docker exec sandbox-none ping -c 1 127.0.0.1
docker exec sandbox-none ping -c 1 8.8.8.8 || echo "VERIFIED: Zero external connectivity"

```

* **What happens:**
1. `ping 127.0.0.1` **succeeds**—processes inside the container can still talk to each other over `localhost`.
2. `ping 8.8.8.8` **fails immediately** (`Network is unreachable`)—there is no cable leaving the container.



---

### Step 4: Check the Container's Map (Routing Table)

```bash
docker exec sandbox-none ip route

```

* **What you will see:** **Nothing (empty output)!**
* **Plain English meaning:** A routing table is a container's GPS map showing where to send internet traffic. Because there are zero roads leading out of this bunker, the map is completely blank.

---

## 4. Clean Up All Lab Resources

```bash
docker rm -f web-host web-host-2 sandbox-none 2>/dev/null || true

```

---

## 5. Side-by-Side Recap for Your Students

| Question | `bridge` (Default / Custom) | `host` | `none` |
| --- | --- | --- | --- |
| **Does it get its own private IP?** | Yes (`172.18.0.x`) | No (uses Host IP) | No (`127.0.0.1` only) |
| **Do you need `-p 8080:80`?** | **Yes**, to allow outside users in | **No**, ports open directly on host | **No**, ports cannot be published |
| **Can two containers both use port `80`?** | **Yes** (each has its own IP) | **No** (second container crashes!) | Yes (locally on `127.0.0.1`) |
| **Can it reach the internet?** | Yes (via gateway `.1`) | Yes (directly via host NIC) | **Never** (air-gapped) |

```

```
---

## 4. Hands-On Lab 2: `host` Driver (Zero Network Isolation)

### How It Differs

* Docker **skips creating a network namespace** for the container.
* The container shares the host's IP address, ports, and `localhost` interface.
* **`-p 8080:80` flags are ignored** (Docker will print a warning) because the container binds directly to the host's network stack.

### Step-by-Step Setup & Interaction

```bash
# Step 1: Run Nginx using the host network driver (Note: NO -p flag needed!)
docker run -d --name web-host --network host nginx:1.27-alpine

# Step 2: Access port 80 directly on the host machine
curl -sI http://localhost:80 | head -n 1

# Step 3: Inspect network interfaces inside the container vs. the host
docker exec web-host ip addr show | grep -E "^[0-9]+:|inet "

# Step 4: Notice that container IP is empty in docker inspect
docker inspect web-host --format 'IPAddress: "{{.NetworkSettings.IPAddress}}"'

```

### Key Teaching Warning (Port Collision Trap)

If you try running a **second** Nginx container with `--network host`, it will immediately crash with `bind() to 0.0.0.0:80 failed (98: Address already in use)` because both containers fight over the host's single port `80`. *(Note: On Docker Desktop for Mac/Windows, `--network host` binds to the Linux VM, not directly to macOS/Windows localhost unless host networking is explicitly enabled in settings.)*

---

## 5. Hands-On Lab 3: `none` Driver (Complete Air-Gap Isolation)

### How It Differs

* Docker creates an empty network namespace with **only the loopback (`lo`) device**.
* No `eth0` interface, no default gateway, no DNS server, and zero internet or LAN access.

### Step-by-Step Setup & Interaction

```bash
# Step 1: Launch an isolated container with --network none
docker run -d --name sandbox-none --network none alpine:3.20 sleep 3600

# Step 2: Check network interfaces inside the container (Only 'lo' exists!)
docker exec sandbox-none ip addr show

# Step 3: Verify loopback works, but external traffic is completely blocked
docker exec sandbox-none ping -c 1 127.0.0.1
docker exec sandbox-none ping -c 1 8.8.8.8 || echo "VERIFIED: Zero external connectivity"

# Step 4: Verify routing table is completely empty
docker exec sandbox-none ip route

```

---

## 6. Clean Up All Lab Resources

```bash
docker rm -f web-backend web-public web-host sandbox-none
docker network rm academy-net

```

---

## 7. Classroom Teaching Sequence (45-Minute Lesson Plan)

1. **Draw the 3-box diagram first (5 mins):** Show `veth` + `br0` (`bridge`), direct host NIC (`host`), and `lo`-only (`none`).
2. **Run `none` first (5 mins):** Easiest to grasp—students run `ip addr` and see `eth0` is literally missing.
3. **Run `host` second (10 mins):** Run Nginx without `-p`, hit `localhost:80`, then intentionally start a second Nginx on `--network host` so students see the `Address already in use` crash firsthand.
4. **Run `bridge` last (20 mins):** Show why default `bridge` fails DNS (`ping web-backend` fails), then create a custom bridge (`academy-net`) and show Docker's `127.0.0.11` DNS magic working automatically.
5. **Quick Recap Quiz (5 mins):** Ask students which driver they would pick for: *(a)* a Redis cache behind a Python API (`bridge`), *(b)* a Prometheus node exporter scraping host sockets (`host`), and *(c)* executing untrusted student code (`none`).

```

---

<FollowUp label="Want me to generate a student worksheet with 5 troubleshooting challenges and answers for these 3 network drivers?" query="Create a hands-on student troubleshooting lab worksheet with 5 broken Docker networking scenarios (bridge DNS failure, host port collision, missing -p flag, container-to-host communication, and none isolation) with step-by-step solutions in Markdown."/>

<ElicitationsGroup message="How would you like to expand this Docker networking lesson?">
  <Elicitation label="Create a student lab worksheet with 5 broken scenarios" query="Create a hands-on student troubleshooting worksheet with 5 broken Docker networking scenarios across bridge, host, and none drivers, including hints and solutions."/>
  <Elicitation label="Add Overlay & Macvlan drivers for senior students" query="Extend this Markdown guide with Overlay (multi-host Swarm/VXLAN) and Macvlan (direct physical LAN MAC address) network drivers with diagrams and commands."/>
  <Elicitation label="Generate 10 MCQs on Docker Networking for class assessment" query="Create 10 scenario-based multiple-choice questions on Docker bridge, host, and none network drivers, embedded DNS 127.0.0.11, veth pairs, and iptables NAT with answers."/>
</ElicitationsGroup>

```
