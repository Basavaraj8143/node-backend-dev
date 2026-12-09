# IoT Module 1 – Important Questions (YouTube Video Summary)

> Q&A format. Caption fixes: "core app" = **CoAP**, "risk" = **REST**, "membrane system" = **embedded system**, "get host, fetch" = **GET, POST, PUT**, "MQTT" = Message Queue Telemetry Transport.

---

## Q1. Define IoT and mention its characteristics.

**Definition:** IoT (Internet of Things) is a network of **physical objects ("things") embedded with sensors, software and other technologies** that connect and exchange data with other devices/systems over the Internet. Things can be smart watches, industrial machines, smart cities, connected vehicles, etc.

**Characteristics**
1. **Dynamic and self-adapting:** changes with requirements. Example: a camera switching from low to high resolution as the object moves farther away.
2. **Self-configuring:** configures itself with minimal human effort.
3. **Interoperable communication protocols:** many protocols let devices communicate with each other.
4. **Unique identity:** each device has a unique ID so it can be tracked, monitored and configured remotely.
5. **Integrated into the information network:** devices share information stored centrally and each can access it (collective intelligence).

---

## Q2. What are the protocols in the physical design of IoT?

Four layers, each with its own protocols.

**1. Link layer:** how data is sent over the physical medium (copper, coaxial, radio).
- **802.3 Ethernet** (wired), **802.11 Wi-Fi** (wireless), **2G/3G/4G** (mobile). They differ in speed, efficiency and coverage.

**2. Network / Internet layer:** sends **IP datagrams** over the Internet.
- **IPv4:** 32-bit addresses (2³² addresses; exhausted in 2011).
- **IPv6:** 128-bit addresses (2¹²⁸), a huge address space.

**3. Transport layer:** end-to-end message transfer independent of the underlying network.
- **TCP:** connection-oriented, stateful, reliable, error detection; used for important data.
- **UDP:** connectionless, fast, no delivery guarantee; used for non-critical data.

**4. Application layer:** how applications interface with lower layers; uses **port numbers** for addressing.
- **HTTP:** request-response; methods like GET, POST, PUT, DELETE.
- **CoAP (Constrained Application Protocol):** for machines/constrained devices to communicate.
- **WebSocket:** **full-duplex** communication, based on TCP.
- **MQTT:** lightweight **publish-subscribe** messaging protocol.

| Layer | Protocols |
|---|---|
| Link | 802.3, 802.11, 2G/3G/4G |
| Network | IPv4, IPv6 |
| Transport | TCP, UDP |
| Application | HTTP, CoAP, WebSocket, MQTT |

---

## Q3. What is the logical design of IoT?

**Logical design** is a **high-level overview of the functionality** of the system without going into technical specifications. *(A definition is enough for the exam.)*

---

## Q4. Explain the functional blocks of IoT with a diagram.

An IoT system has functional blocks providing **identification, sensing, actuation, communication and management**:

1. **Device:** sensing, actuation, monitoring and control.
2. **Communication:** handles communication for the IoT system.
3. **Services:** device monitoring, device control, data publishing, data discovery.
4. **Management:** governs the system; manages resources and communication.
5. **Security:** authorization, authentication, message/content integrity, data security.
6. **Application:** interface for users to control and monitor the IoT system.

**Diagram (top to bottom):**
```text
            Application
     ┌─────────┴─────────┐
 Management           Security
     └─────────┬─────────┘
            Services
         Communication
            Device
```

---

## Q5. Explain the different IoT communication models with diagrams.

| Model | Description |
|---|---|
| **1. Request-Response** | Client sends a request; server fetches data from resources and sends back a response. |
| **2. Publish-Subscribe** | **Publishers** send data to **topics**; **consumers** subscribed to a topic receive it; a **broker** manages this. |
| **3. Push-Pull** | Producers **push** data into a **message queue**; consumers **pull** it from the queue. |
| **4. Exclusive Pair** | **Bidirectional, full-duplex**, **persistent connection** between client and server; data can be sent and received at the same time. |

```text
Request-Response:   Client ──request──▶ Server ──fetch──▶ Resource
                    Client ◀─response── Server

Publish-Subscribe:  Publisher ─▶ Broker[Topic A/B] ─▶ Consumers

Push-Pull:          Publisher ─push▶ [Queue] ─pull▶ Consumer

Exclusive Pair:     Client ◀══ persistent, full-duplex ══▶ Server
```

---

## Q6. Explain REST-based communication APIs in detail.

**REST (Representational State Transfer)** is based on the **request-response** model.

**Constraints**
- **Client-server:** independent of each other.
- **Stateless:** each request carries all information the server needs; the server doesn't remember previous requests.
- **Cacheable:** responses must state whether data can be cached/reused.
- **Layered system:** each component can only see the immediate layer (abstracted).
- **Uniform interface:** same method of communication between client and server.
- **Code on demand:** servers can provide executable code to the client when needed.

**Methods:** GET (retrieve), POST (create), PUT (update), DELETE (remove). Remember a few.

---

## Q7. Explain the various IoT enabling technologies.

1. **Wireless Sensor Networks (WSN):** distributed sensor devices monitoring environmental/physical conditions. Consists of **end nodes, routers and a coordinator** (collects data from nodes and forwards it). Examples: weather monitoring, indoor air quality, soil moisture monitoring.
2. **Cloud computing:** delivers applications/services over the Internet. Models: **IaaS** (infrastructure), **PaaS** (platform), **SaaS** (software). IoT uses the cloud to store and process data.
3. **Big data analytics:** data sets whose **volume, velocity or variety** is too large for traditional DB methods. Examples: weather sensor data, machine sensor data, health and fitness band data.
4. **Communication / application protocols:** define how data is formatted and transferred over the Internet.
5. **Embedded systems:** designed for a **specific task** and built into the main device (e.g. a washing machine only washes). IoT sensors are embedded systems and form an integral part of the device.

---

## Q8. Explain briefly the levels of IoT (1 to 6).

| Level | Nodes | Storage & analysis | Example |
|---|---|---|---|
| **1** | Single node: sensing + actuation | Data **stored locally**, **local analysis**, app hosted locally | **Home automation:** one node controls light/appliances; local DB; REST/WebSocket services; UI app |
| **2** | Single node | Data **stored in cloud**, local analysis | **Smart irrigation:** soil moisture monitored; irrigation turned ON when it drops (actuator) |
| **3** | Single node | Data **stored and analysed in cloud** | **Package-handling tracking:** gyroscope + accelerometer monitor vibration; cloud analysis triggers an alert above threshold |
| **4** | **Multiple nodes**, local analysis | Data in cloud; cloud-based app; **publish-subscribe**; each node runs its own controller service | **Noise monitoring:** nodes in different locations; cloud app visualises data |
| **5** | **Multiple end nodes + one coordinator** | Coordinator collects data from end nodes and sends to cloud; analysis in cloud | **Forest fire detection:** nodes monitor humidity, CO₂, temperature |
| **6** | **Multiple independent end nodes** | Data stored in cloud, analysis in cloud to aggregate and predict; cloud-based app | **Weather monitoring:** nodes at different locations monitor temperature, humidity, pressure |

**Key differences to remember**
- L1 → L2: data moves to the cloud.
- L2 → L3: analysis also moves to the cloud.
- L3 → L4: multiple nodes + local analysis.
- L4 → L5: adds a coordinator node.
- L5 → L6: multiple *independent* nodes sending directly to the cloud.

________________________________________________________________________

# IoT Module 2 – Important Questions (YouTube Video Summary)

> Q&A format. Caption fixes: "Netcon" = **NETCONF**, "Yang/Young/Y" = **YANG**, "SS protocol" = **SSH**, "NFP/NF" = **NFV**, "cap" = **CoAP**, "MBS" = **M-Bus**, "Ziggv" = **ZigBee**, "asset" = **ACID**, "articial notification" = **RPC/notification layer**.

---

## Q1. Differentiate between IoT and M2M.

| Aspect | M2M | IoT |
|---|---|---|
| Communication protocols | Focus on protocols **below the network layer** (ZigBee, Bluetooth, M-Bus) | Focus on protocols **above the network layer** (HTTP, WebSockets, CoAP) |
| Machines vs things | **Machines**; typically **homogeneous** machine types in a network | **Things**: physical objects with a unique identifier (IP/MAC address) |
| Hardware vs software | Focus on **hardware** | Focus on **software** |
| Data collection & analysis | Stored and analysed **on-premises** | Stored and analysed in the **cloud** |
| Applications | Accessed by **on-premise** apps (diagnosis, service management, enterprise apps) | Accessed by **cloud** apps (e.g. analytics) |

---

## Q2. Explain the SDN architecture and its key elements.

- **SDN (Software Defined Networking)** **decouples the control plane from the data plane**.
  - **Control plane:** management info; decides what data goes where, when, how, using which protocol.
  - **Data plane:** the actual data forwarding.

**Key elements**
1. **Centralized network controller:** easy control since planes are separate.
2. **Programmable open APIs:** build your own APIs for applications.
3. **Standard communication interface:** **OpenFlow** (defined by the Open Networking Foundation) is the accepted **southbound** protocol. It lets the forwarding plane of the device be accessed and manipulated directly using **flows** matched by predefined rules.

**Architecture diagram (top to bottom)**
```text
Network applications
        │  Northbound open API
Control layer (Network Operating System / Controller)
        │  Southbound API (OpenFlow)
Infrastructure layer (simple packet-forwarding hardware)
```

---

## Q3. Describe how NFV can be used for virtualizing IoT devices (home network example).

**NFV (Network Function Virtualization):** uses virtualization to consolidate **heterogeneous network devices** onto industry-standard high-volume **servers, switches and storage**. It is **complementary to SDN**: NFV provides the infrastructure on which SDN can run.

**Architecture**
- **VNF (Virtualized Network Function):** software implementation of a network function.
- **NFVI (NFV Infrastructure):** virtualized compute, network and storage resources (+ virtualization layer).
- **NFV Management & Orchestration (MANO):** manages the life cycle of physical and software resources supporting virtualization.

**Home network example**
- Traditional **home gateway** gives WAN connectivity for Internet, IPTV, VoIP etc. It performs **DHCP, NAT**, application-specific functions, assigns **private IPs** to devices and provides routing.
- With NFV, a **virtualized home gateway** (hosted in the network on NFV infrastructure) replaces the physical gateway's functions, so devices access services through it instead of a full physical gateway.

---

## Q4. Explain SNMP in detail.

- **SNMP (Simple Network Management Protocol):** widely used protocol to **monitor and configure** network components such as routers and switches.
- **Components:** **Network Management Station (NMS)**, **Managed device**, **Management Information Base (MIB)**, and **SNMP agent** running on the device (managed device = agent + MIB).
- Management data is defined as variables identified by **Object Identifiers (OIDs)**, which have a **hierarchical structure**.
- Uses **UDP**: fast, but **no guaranteed delivery**.

```text
NMS  ⇄  SNMP Agent  +  MIB   (Managed device)
```

---

## Q5. What are the requirements of a network operator?

1. **Ease of use**
2. **Distinction between configuration and state data** (fetch separately)
3. **Configure the network as a whole**
4. **Dump and restore configuration**
5. **Configuration validation**
6. **Configuration database schema**

---

## Q6. What is NETCONF? Explain its features.

- **NETCONF (Network Configuration Protocol):** **session-based** network management protocol to **retrieve state/configuration data** and **manipulate configuration data** on network devices.
- Works over **SSH**; uses **XML-encoded RPC**.
- Provides operations to **retrieve and edit** configuration data.
- On session establishment, client and server exchange **hello messages**.
- **Connection-oriented**; connection is preserved across protocol operations.
- **Layers** (client/server): Content → Operations → RPC/Notification (messages) → Transport.

---

## Q7. What is YANG? Explain its operations, node types and a YANG module example.

**YANG:** **data modeling language** for configuration and state data manipulated by NETCONF. A YANG module defines the **data exchanged between NETCONF client and server** (fields and format). A module is a **hierarchical tree** of nodes; leaf nodes use `leaf` / `leaf-list`.

**NETCONF operations (remember any 5)**
- `connect`: connect to a NETCONF server
- `get`: retrieve running configuration + state info
- `get-config`: retrieve all/part of a configuration datastore
- `edit-config`: edit configuration
- `copy-config`, `delete-config`, `lock`, `unlock`, `get-schema`

**Node types**
1. **Leaf node:** simple, independent, **no children**.
2. **Leaf-list node:** a sequence of leaf nodes.
3. **Container node:** groups related nodes into a **sub-tree**; has only child nodes, **no value**.
4. **List node:** sequence of entries (like records), each uniquely identified by **key leaves**; may have multiple keys and any number of child nodes of any type.

**Example module**
```yang
module sample-example {
  namespace "http://example.com/sample-example";
  prefix "se";
  container device {
    leaf name    { type string; }
    leaf enabled { type boolean; default true; }
  }
}
```
Container `device` has leaf `name` (string) and leaf `enabled` (boolean, default true).

---

## Q8. Explain with a neat diagram how IoT systems can be managed using NETCONF-YANG.

**Components and roles**
- **Management system:** operator sends NETCONF messages to configure IoT devices; receives **state info and notifications** as NETCONF messages.
- **Management API:** read/write configuration data, read state data, retrieve configs, invoke RPCs programmatically (like an operator).
- **Transaction manager:** executes all transactions and ensures **ACID** properties:
  - **Atomicity:** transaction is either fully executed or not executed.
  - **Consistency:** moves device configuration from one valid state to another.
  - **Isolation:** concurrent transactions give the same result as serial execution.
  - **Durability:** once committed, a transaction persists.
- **Rollback manager:** generates transactions needed to roll configuration back to its original state.
- **Data model manager:** tracks all YANG data models, their managed objects, and the applications providing data for each part of the model.
- **Configuration validator:** checks that the configuration resulting from a transaction would be **valid**.
- **Configuration database:** holds both **configuration and operational data**.
- **Configuration API:** lets IoT device applications read configuration data from the datastore and write operational data.
- **Data provider API:** provides operational data and reports statistics.

```text
Management system ⇄ (NETCONF) ⇄ Management API
                        │
              Transaction manager ── Rollback manager
                        │              Data model manager
              Config validator          Config database
                        │
          Config API / Data provider API ⇄ IoT device applications
```



---------------------------------------------------------------------


# IoT Module 3 – Important Questions (YouTube Video Summary)

> Q&A format. Caption fixes: "JavaScript object rotation" = **JavaScript Object Notation**, "tples" = **tuples**, "minidom" = Python's XML library, "FP/f4" = file object `fp`/`f`.

---

## Q1. Explain the steps of IoT design methodology with a home automation example.

**Context:** Home automation controls a light: **auto mode** (turns on when the room gets dark) or **manual mode** (switch on/off remotely via a web app).

### Step 1: Purpose & Requirements
- **Purpose:** control lights in a home remotely using a web application.
- **Behavior:** auto mode (measure light level, switch ON when dark) and manual mode (remote ON/OFF).
- **System management:** remote monitoring and control.
- **Data analysis:** local analysis of data.

### Step 2: Process Specification
Use cases derived from the requirements: **automatic use case** and **manual use case** (light ON/OFF in each).

### Step 3: Domain Model Specification
Main concepts, entities, attributes and relationships.
- **Physical entities:** room, light (sensed by sensors, acted on by actuators).
- **Virtual entities:** digital representation of each physical entity (one for the room to monitor, one for the appliance to control).
- **Device:** medium between physical and virtual entities (sensors/actuators).
- **Resources:** software components, **on-device** (OS on single-board computer) or **network** (cloud database).
- **Services:** (1) set mode auto/manual, (2) set light ON/OFF, (3) controller service.

### Step 4: Information Model Specification
Adds more information to the virtual entities from the domain model.

### Step 5: Service Specifications
Defines service types, inputs/outputs, endpoints, scheduler, preconditions and effects.
Example: **mode service**, RESTful API; **PUT** sets mode auto/manual, **GET** retrieves current mode, stored in a status database.

### Step 6: IoT Level Specification
Choose the IoT deployment level for the system.

### Step 7: Functional View Specification
Functions grouped into **functional groups (FGs)**:
- **Device FG:** single-board computer, light sensor, relay switch
- **Communication FG:** protocols and services (change mode, get status)
- **Management FG:** configure and manage the system
- **Security FG:** security mechanisms
- **Application FG:** user interface app (e.g. "IoT Home" mobile app)

### Step 8: Operational View Specification
| Item | Home automation choice |
|---|---|
| Devices | Raspberry Pi, LDR (sensor), relay switch (actuator) |
| Communication API | REST |
| Link / Network / Transport / Application | 802.11 / IPv4 or IPv6 / TCP / HTTP |
| Services | Controller service (Python), Mode & State services (Django REST framework) |
| Application | Web app, application server, database server |
| Security | Authentication & authorization via web app database |
| Management | Django app, MySQL DB, Raspberry Pi device management |

### Step 9: Device & Component Integration
Integrate the **Raspberry Pi, LDR sensor, relay actuator**, etc.

### Step 10: Application Development
Develop the IoT app with controls: **Auto On / Auto Off, Light On / Light Off**. Describe what happens in auto vs manual mode.

---

## Q2. Explain the working of strings in Python.

A **string** is an ordered sequence of characters.

```python
s = "Hello World"
print(type(s))        # <class 'str'>
t = "!"
r = s + t             # concatenation
print(r)              # Hello World!
```

---

## Q3. Explain lists, tuples and dictionaries.

- **List:** compound data type grouping values (like an array); **mutable**; `[]`, 0-based index.
- **Tuple:** same as a list but **immutable**; `()`.
- **Dictionary:** **key-value** pairs; `{}`; `len()` gives number of pairs.

```python
fruits = ['apple', 'orange', 'banana', 'mango']
print(fruits[0])       # apple
print(fruits[1:4])     # ['orange','banana','mango']

t = ('apple', 'orange')            # tuple, cannot be changed

student = {'name': 'Mary', 'id': 8776, 'major': 'CS'}
print(student['id'])               # 8776
print(len(student))                # 3
```

---

## Q4. Explain `if`, `for`, `range`, `break` and `continue`.

**if / elif / else:** checks conditions in order; the first true branch runs, otherwise `else`.
```python
a = 25 ** 5
if a > 10000000: print("more than 10M")
elif a > 100000: print("more than 100k")   # printed
else: print("less")
```

**for:** loops over items of a sequence (characters of a string, list items, dictionary keys).
```python
for c in "hello": print(c)
for f in fruits: print(f)
for k in student: print(k, student[k])
```

**range():** generates numbers. `range(10)` → 0..9; `range(10, 110, 10)` → 10, 20, ..., 100 (end value excluded).

**break:** exits the loop immediately.
```python
y = 1
for x in range(4, 256, 4):
    y = y * x
    if y > 512: break
    print(y)
```

**continue:** skips the rest of the current iteration and moves to the next.
```python
for item in fruits:
    if item == 'banana': continue
    print(item)          # apple, orange, mango
```
Difference: `break` ends the whole loop; `continue` skips only that iteration.

---

## Q5. What are functions? Explain with an example.

A **function** is a block of code that takes **parameters**, does some computation, and **returns** a result to the caller.

```python
def avg_grade(students):
    s = 0
    for k in students:
        s += students[k]
    return s / len(students)

students = {1: 2.5, 2: 3.5, 3: 4.2, 4: 4.1, 5: 3.8}
avg = avg_grade(students)
print("Average grade:", avg)
```

---

## Q6. What are modules?

- A Python file containing a set of functions; organises code and improves **readability and management**.
- Reuse by `import module_name`.

```python
# student.py
def print_record(students):
    for k in students: print(k, students[k])

# main program
import student
student.print_record(students)
```

---

## Q7. What are packages?

- A **hierarchical file structure** of modules and sub-packages.
- Groups modules related to one application; a directory becomes a package (contains `__init__.py`).
- Example: top-level package `image` → sub-package `color` → modules.

---

## Q8. Explain file reading and writing with an example.

Open file with a **mode**: `r` (read), `w` (write), `a` (append), `r+` (read/write), `rb`/`wb` (binary).

```python
# Read
fp = open("file.txt", "r")
content = fp.read()
print(content)
fp.close()

# Write
fp = open("file.txt", "w")
fp.write("Hello IoT")
fp.close()
```
Always **close** the file so other programs can access it.

---

## Q9. Explain classes and objects with an example.

- **Class:** user-defined prototype for objects, made of a **name, attributes, and methods**.
- **Object (instance):** created from a class; the **constructor** `__init__` runs on creation, the **destructor** `__del__` on deletion.

```python
class Student:
    count = 0                         # class variable
    def __init__(self, name, id):
        self.name = name
        self.id = id
        Student.count += 1
        self.grades = {}
    def __del__(self):
        pass
    def get_count(self): return Student.count
    def add_grade(self, course, grade): self.grades[course] = grade
    def print_grade(self): print(self.grades)

s = Student("Bob", 1)
s.add_grade("Math", 4.2)
s.print_grade()
```

---

## Q10. Explain JSON and XML formats in Python.

**JSON (JavaScript Object Notation)**
- Easy-to-read, easy-to-parse **data-interchange format**; alternative to XML.
- Built on **name-value (key-value) pairs**.
```python
import json
data = json.loads('{"id": 1, "text": "hello"}')
print(json.dumps(data))
```

**XML (Extensible Markup Language)**
- Format for **structured document interchange**; data stored between **opening and closing tags** (e.g. `<zone>4</zone>`).
- Tags can be anything; no fixed rules. Python's **minidom** library gives a minimal Document Object Model (DOM) implementation for parsing/reading/writing.
```xml
<?xml version="1.0"?>
<catalog>
  <plant>
    <common>Bloodroot</common>
    <zone>4</zone>
    <light>Mostly Shady</light>
    <price>$2.44</price>
    <availability>031599</availability>
  </plant>
</catalog>
```

---

**Exam tip from the video:** the app screenshot in Step 10 isn't important; just describe the control modes and what happens in auto vs manual.


-------------------------------------------------------------------------


# IoT Module 4 – Important Questions (YouTube Video Summary)

> Q&A format. Caption fixes: "Zively" = **Xively**, "SQL3" = **sqlite3**, "MC3008" = **MCP3008**, "my stamp / my app state" = DB table for app state.

---

## Q1. What is an IoT device? What are its building blocks?

**IoT device:** any object with a **unique identifier** that can send/receive data over a network. It connects to the Internet to share info about itself or its surroundings, and allows **remote actions** based on triggers.

**Examples**
- Home automation device (monitor/control appliances remotely)
- Industrial machine sending operation/health data
- Car sending location to a cloud service
- Wearable measuring health data, steps, etc.

**Building blocks**
1. **Sensing:** sensors for temperature, humidity, light intensity, etc.
2. **Actuation:** performs an action based on what was sensed.
3. **Communication:** sends collected data to other devices/cloud storage and receives data.
4. **Analysis & processing:** makes sense of the collected data.

---

## Q2. List the most used Raspberry Pi commands (remember any 5).

| Command | Use |
|---|---|
| `cd <path>` | Change directory |
| `cat file.txt` | Show file contents |
| `ls` | List files and folders in current path |
| `locate file.txt` | Search for a file, shows its path |
| `lsusb` | List connected USB devices |

---

## Q3. Explain the data-transfer interfaces in Raspberry Pi.

1. **Serial:** two pins, **RX** (receive) and **TX** (transmit).
2. **SPI (Serial Peripheral Interface):** synchronous serial port; **one master**, one or more peripherals. Pins:
   - **MISO:** Master In Slave Out
   - **MOSI:** Master Out Slave In
   - **SCK:** serial clock from master for synchronisation
   - **CE0, CE1:** chip enable/disable for devices
3. **I2C:** connects hardware modules using just **two pins**: **SDA** (data) and **SCL** (clock).

> Note: the video's MISO/MOSI explanations were swapped in speech. Standard: MOSI = master sends data to slave; MISO = slave sends data to master.

---

## Q4. Python program for blinking an LED.

Steps: import GPIO and time → set mode BCM → set pin 18 as output → loop: HIGH, sleep 1 s, LOW, sleep 1 s (infinite).

```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
GPIO.setup(18, GPIO.OUT)

while True:
    GPIO.output(18, True)
    time.sleep(1)
    GPIO.output(18, False)
    time.sleep(1)
```

---

## Q5. Python program to send an email on a switch press.

Steps: import `smtplib`, `time`, `RPi.GPIO`, `sys.exit` → set BCM, switch pin as **input** → define `send_email()` (build headers/message, connect to SMTP server, login, send, handle errors, `server.quit()`) → infinite loop: if switch pressed, send email, `sleep(0.1)`; on KeyboardInterrupt, exit.

```python
import smtplib, time
import RPi.GPIO as GPIO
from sys import exit

GPIO.setmode(GPIO.BCM)
GPIO.setup(18, GPIO.IN)

def send_email(frm, to, cc, subject, msg, login, pwd, server):
    message = f"From: {frm}\nTo: {to}\nCc: {cc}\nSubject: {subject}\n\n{msg}"
    try:
        s = smtplib.SMTP(server)
        s.starttls()
        s.login(login, pwd)
        s.sendmail(frm, [to, cc], message)
        s.quit()
    except Exception as e:
        print("Error:", e)

try:
    while True:
        if GPIO.input(18):
            send_email("a@x.com", "b@x.com", "", "Alert", "Switch pressed",
                       "a@x.com", "password", "smtp.gmail.com:587")
        time.sleep(0.1)
except KeyboardInterrupt:
    exit()
```

---

## Q6. Python program to switch an LED based on LDR reading.

- Pins: **LDR pin = 18**, **light (LED) pin = 25**, **threshold = 1000**.
- `read_ldr()`: set light pin as output (low), discharge, then set LDR pin as input and **count** loop iterations until pin goes high. A higher count = darker.
- If reading **< threshold** → switch ON light; else → switch OFF. Repeat with `time.sleep(1)`.

```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
threshold, ldr_pin, light_pin = 1000, 18, 25
GPIO.setup(light_pin, GPIO.OUT)

def read_ldr():
    reading = 0
    GPIO.setup(ldr_pin, GPIO.OUT)
    GPIO.output(ldr_pin, False)
    time.sleep(0.1)
    GPIO.setup(ldr_pin, GPIO.IN)
    while GPIO.input(ldr_pin) == False:
        reading += 1
    return reading

def light_on():  GPIO.output(light_pin, True)
def light_off(): GPIO.output(light_pin, False)

while True:
    if read_ldr() < threshold: light_on()
    else:                      light_off()
    time.sleep(1)
```

---

## Q7. Analyze the role of Raspberry Pi in IoT-based home automation.

- Raspberry Pi hosts the **controller native service**, the part that decides when lights turn ON/OFF based on inputs and schedule.
- **Setup:** BCM mode, light pin 25, open SPI bus (`spi.open(0,0)`), **MCP3008** ADC channel 0 for the LDR, light-level threshold 200, SQLite DB for state.
- **Functions**
  - `read_ldr()` / convert to **lux**: read ADC data over SPI from MCP3008.
  - `get_current_state()` / `set_current_state()`: read/update **mode** and **state** in the DB.
  - `switch_light_on()` (pin True) / `switch_light_off()` (pin False).
  - `auto_mode()`: LDR **< threshold** → light ON, else OFF.
  - `manual_mode()`: follow the state set by the user.
  - `run_controller()`: if mode = auto → run auto; if manual → run manual.
- Main loop: **while True** → run controller → `sleep(5)`.

---

## Q8. Analyze the role of Raspberry Pi in an intrusion detection system.

- Pi runs the **controller**; every **second** it reads the door and PIR sensors, and if there's intrusion it **alerts the owner**.
- **Setup:** BCM mode, input pins for **door sensor** and **PIR sensor**.
- **Functions**
  - `read_door_sensor()`: returns 1 (open) or 0 (closed).
  - `read_pir()`: returns 1 (motion) or 0 (none).
  - Set/log **door state** and **PIR state** with timestamps (store in DB).
  - `run_controller()`: read both sensors, update states, trigger alert/action if open/motion.
- Runs in an **infinite loop** (1 s interval), so detection is continuous.

---

## Q9. Python program to detect soil moisture level.

- A **soil moisture sensor** reports a level; compare with a **threshold (10)**: below = dry, above = wet.
- **Setup:** BCM mode, **SPI bus** (MCP3008 channel for the sensor), trigger pin, **Xively feed ID + API key** for authentication.
- **Functions**
  - `read_sensor()`: read moisture via SPI/ADC.
  - `get_or_create_datastream()`: use the existing Xively data stream, else create a new one.
  - `controller()`: read moisture; if **< threshold** → trigger (e.g. start irrigation); update the Xively feed with the current value and timestamp; print error if the update fails.
- Location (**latitude, longitude**) is specified for the sensor; the controller runs in a loop, continuously updating the feed and triggering action when moisture is low.

---

**Exam tip from the video:** don't memorise every line of code, just the steps and main lines, then write them in your own words.



_______________________________________________________

# IoT Module 5 – Important Questions (YouTube Video Summary)

> Q&A format. Auto-caption errors fixed: "Uzi" = **Oozie**, "yan" = **YARN**, "Zly cloud" = **Xively cloud**, "W/band" = **WAMP**, "NF-based" = **Naive Bayes**.

---

## Q1. Explain the Apache Hadoop MapReduce programming model.

- **Apache Hadoop:** open-source framework for distributed **batch processing** of big data. Data is split into batches and processed in parallel.
- **MapReduce:** core programming model of Hadoop. Two phases: **Map** and **Reduce**.
- Input and output of both phases are **key-value pairs**.

```text
Input (k,v) → Map → intermediate (k,v) → Reduce → Output (k,v)
```

---

## Q2. Explain the components of a Hadoop cluster with a diagram.

A cluster = **Master node + Backup node + many Slave nodes**.

| Node | Runs |
|---|---|
| Master | **NameNode** (data/metadata) + **JobTracker** (processing) |
| Backup | **Secondary NameNode** |
| Slaves | **DataNode** + **TaskTracker** |

- **NameNode:** keeps the directory tree of all files and tracks where file data lives. It is a **single point of failure**: if it goes down, the file system goes offline.
- **Secondary NameNode:** on a separate machine, creates **checkpoints** of the namespace (backup).
- **JobTracker:** distributes MapReduce tasks to specific nodes.
- **TaskTracker:** accepts Map, Reduce and Shuffle tasks from the JobTracker.
- **DataNode:** stores data in HDFS (replicated across nodes), connects to NameNode on startup, responds to requests.

Diagram: Client → (NameNode + JobTracker) → Backup node → Slave nodes (DataNode + TaskTracker).

---

## Q3. Explain the MapReduce job execution workflow with a diagram.

1. **Client submits** the job (via job client) to the **JobTracker**.
2. JobTracker splits it into tasks, decides where to run them, and tracks progress.
3. Input data is already in **HDFS**, divided into blocks.
4. JobTracker schedules tasks **close to where the data lives** (data locality).
5. **TaskTrackers** run map or reduce tasks and report back to the JobTracker.
6. Final output is written to **HDFS**; client reads it from there.

---

## Q4. How is Hadoop MapReduce used for batch data analysis? Write the Map and Reduce Python snippets.

- Batch analysis = aggregate data (**mean, max, min**) over time scales.
- **Data collector** pulls sensor data from the cloud DB and creates a raw file (readings + timestamps) for Hadoop.
- Example: **forest fire detection**. Readings: temperature, humidity, light, CO2 per location/time.
- Flow: REST web service → Data collector → Map tasks → Reduce tasks → Output.

**Mapper:** read lines from stdin, strip whitespace, split fields, emit key = minute (time stamp), value = readings.

```python
import sys
for line in sys.stdin:
    line = line.strip()
    f = line.split(",")
    # f = [timestamp, temp, humidity, light, co2]
    minute = f[0][:16]            # aggregate by minute
    print(minute, "\t", ",".join(f[1:]))
```

**Reducer:** read mapper output, group by key, convert to ints, compute mean, print per key.

```python
import sys
cur_key, vals = None, []
for line in sys.stdin:
    key, v = line.strip().split("\t")
    if key != cur_key and cur_key is not None:
        print(cur_key, sum(vals)/len(vals)); vals = []
    cur_key = key
    vals.append(int(v.split(",")[0]))
if cur_key: print(cur_key, sum(vals)/len(vals))
```

---

## Q5. What is Hadoop YARN? Explain its key components.

- **YARN** = next-generation Hadoop. The processing engine is **separated from resource management**, so YARN acts like an **operating system for Hadoop**.
- Supports many engines: MapReduce (batch), Tez (interactive queries), Storm (stream).
- **Hadoop 1.0:** only MapReduce + HDFS. **Hadoop 2.0:** YARN + HDFS2, multiple engines.

**Key components**
- **ResourceManager (RM):** global resource allocation; two services: **Scheduler** and **Applications Manager**.
- **ApplicationMaster (AM):** one per application, manages its life cycle.
- **NodeManager (NM):** manages processes/containers on its machine.
- **Container:** bundle of resources (memory, CPU, network) allocated by RM.

---

## Q6. Explain the YARN MapReduce workflow with a diagram.

1. Client submits application to **ResourceManager**.
2. RM starts an **ApplicationMaster**.
3. AM requests resources; **NodeManagers** allocate **containers**.
4. Map/Reduce tasks run inside containers.
5. AM tracks progress; on completion it **notifies RM**.
6. Output is stored in **HDFS**.

---

## Q7. What is Apache Oozie? Explain an example Oozie workflow for IoT data analysis.

- **Oozie** = **workflow scheduler** for Hadoop jobs. Workflows are collections of actions arranged as a **DAG** (directed acyclic graph) with control dependencies.
- **Example:** machine diagnostics data (timestamp + status/error code, e.g. 106, 115). Goal: **count each error code**.
  - **Map:** parse status code from each line, emit `(error_code, 1)`.
  - **Reduce:** group by key, sum, emit `(error_code, count)`.
- Oozie schedules when the workflow runs.

```python
# Reducer idea
if key == current_key: count += 1
else: print(current_key, count); current_key, count = key, 1
```

---

## Q8. What is Apache Spark? Explain the components of a Spark cluster.

- **Spark:** open-source cluster computing framework for data analytics; **in-memory**, promised faster than Hadoop.
- Tools: Spark Streaming, Spark SQL, **MLlib** (machine learning), **GraphX** (graphs), Shark. APIs: **Scala, Java, Python**. Supports real-time, batch and interactive queries.

**Components**
- **Driver program (SparkContext):** runs on client; starts the app, plans tasks, distributes work, collects results.
- **Cluster manager:** resource allocator; decides how many resources Spark can use and assigns workers.
- **Worker nodes:** do the actual work; run **executors** which run tasks and cache data (RDD) in memory.

**Flow:** Driver → Cluster manager → Worker nodes (executors) → results back to Driver.

---

## Q9. Write a Spark program for word count.

```python
from pyspark import SparkContext
from operator import add

sc = SparkContext(appName="WordCount")
lines = sc.textFile("input.txt")
counts = (lines.flatMap(lambda l: l.split(" "))
               .map(lambda w: (w, 1))
               .reduceByKey(add))
for word, c in counts.collect():
    print(word, c)
```

Map separates words; reduce groups identical words and adds counts.

---

## Q10. Write a Spark program for clustering and classifying data.

**Clustering (K-Means):** import libraries, set number of clusters, parse each line into a vector, train K-Means, print cluster centers.

```python
from pyspark.mllib.clustering import KMeans
from numpy import array

data = sc.textFile("data.txt").map(lambda l: array([float(x) for x in l.split(",")]))
model = KMeans.train(data, k=2)
print(model.clusterCenters)
```

**Classification:** same idea, but use a **Naive Bayes** classifier: train on labelled data, then **predict** the class of new data.

---

## Q11. What is Apache Storm? Explain its components.

- **Storm:** framework for **distributed, fault-tolerant, real-time** computation; processes continuous **data streams**.
- **Cluster components**
  - **Nimbus:** like Hadoop's JobTracker; distributes code, launches workers, monitors.
  - **ZooKeeper:** coordinates the cluster.
  - **Supervisor:** gets work from Nimbus and assigns it to **workers**, which do the work.
- **Topology:** **Spout** (source of stream) + **Bolt** (processing).

---

## Q12. Explain the REST-based approach for forest fire detection using Apache Storm.

**Flow:**
1. **Local side (devices + controller):** sensors measure humidity, temperature, smoke.
2. Devices → **REST resource** → **controller service** → sent to **Xively cloud** via REST.
3. Cloud stores data in a database.
4. **Storm topology:**
   - **Spout** reads live sensor data from the cloud and emits it into a Storm stream.
   - **Bolt** takes the stream and uses a **decision-tree classifier** (first split on humidity, the most important attribute) to predict **fire / no fire**.

**One-line summary:** sense → controller → REST → cloud DB → spout → bolt (decision tree) → fire prediction.

---

## Q13. Write a short note on the Structural Health Monitoring (SHM) case study.

- Network of sensors measures **vibration** in buildings/bridges to detect weak or damaged structures.
- **3-axis accelerometer + Raspberry Pi** collects vibration data; sent to cloud via **WebSockets (WAMP)**.
- **Why STFT, not DFT:** DFT converts time domain → frequency domain but doesn't show **how frequency changes over time**. Vibration changes continuously, so use **Short-Time Fourier Transform (STFT)**: split signal into small time windows and apply Fourier transform to each, giving local frequency content over time.

**Architecture**
| Part | Role |
|---|---|
| **Native controller service** (Raspberry Pi + sensors) | Reads X, Y, Z accelerometer data, runs **WAMP publisher**, publishes to a topic on the **WAMP broker** |
| **Centralized controller** | **WAMP subscriber** receives data, stores in **MongoDB**, pushes to **ZeroMQ** queue |
| **Storm spout** | Reads from ZeroMQ, converts to stream tuples |
| **Storm bolt** | Computes **STFT** per vibration window, detects abnormal variations = early signs of damage |

Exam tip from the video: don't memorize the code, understand the steps and write the main lines.



