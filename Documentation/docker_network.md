Here is a complete, student-friendly Markdown teaching guide covering Docker's **Bridge**, **Host**, and **None** network drivers—with real-world analogies, internal Linux networking mechanics, and step-by-step hands-on labs.

---

```markdown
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

### Why Teach Both Default and Custom Bridges?

* **Default `bridge` (`docker0`):** Containers can only talk via IP address—**automatic DNS name resolution is disabled** for backward compatibility.
* **User-Defined `bridge` (`docker network create`):** Enables Docker's embedded DNS server (`127.0.0.11`), allowing containers to reach each other by **container name** (e.g., `http://api:5000`).

### Step-by-Step Setup & Interaction

```bash
# Step 1: Create a custom isolated bridge network
docker network create --driver bridge academy-net

# Step 2: Inspect the subnet and gateway Docker assigned automatically
docker network inspect academy-net --format '{{range .IPAM.Config}}Subnet: {{.Subnet}} | Gateway: {{.Gateway}}{{end}}'

# Step 3: Start a backend Nginx container on academy-net (NO host port published!)
docker run -d --name web-backend --network academy-net nginx:1.27-alpine

# Step 4: Start a client container on the SAME network and test DNS + HTTP
docker run --rm --network academy-net alpine:3.20 sh -c "
  apk add -q curl &&
  echo '--- DNS Lookup via 127.0.0.11 ---' &&
  nslookup web-backend &&
  echo '--- HTTP Request by Container Name ---' &&
  curl -sI http://web-backend | head -n 1
"

# Step 5: Prove network isolation from a container on the DEFAULT bridge
docker run --rm alpine:3.20 ping -c 2 -W 1 web-backend || echo "BLOCKED: Different bridge networks cannot resolve or reach each other!"

# Step 6: Publish a port (-p) so external users on the host can reach web-backend
docker run -d --name web-public --network academy-net -p 8081:80 nginx:1.27-alpine
curl -sI http://localhost:8081 | head -n 1

```

### What Students Observe

* `web-backend` is completely unreachable from outside the host unless `-p` is specified.
* Containers inside `academy-net` communicate freely using service names (`http://web-backend`), while containers on other bridge networks are isolated by kernel `iptables` rules.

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
