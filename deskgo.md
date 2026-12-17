Product name : DeskGo
Brand : OpenPort

project presentation : https://gamma.app/docs/Bring-Your-Desktop-Anywhere-eqd1ty552f76hnx

Slide 1: Title / Hook

“Bring Your Desktop Anywhere”

Imagine using your desktop PC from anywhere in your house…

No more tangled wires, bulky cases, or moving heavy computers.

Meet [Your Product Name] — the modular thin-client that lets you carry your desktop experience in the palm of your hands.

Slide 2: The Problem

Why laptops aren’t enough

Desktop PCs have power, performance, and customizability.

Laptops are portable but expensive, limited in performance, and not repairable.

You can’t move your desktop to your bed, couch, or kitchen without a bulky setup.

Current solutions (remote desktop, streaming apps) suffer latency, poor graphics, or cost a lot.

Slide 3: The Solution

[Your Product Name] — Modular Thin-Client

Portable, lightweight, and modular — pick only the features you need.

Streams video and audio from your desktop with near-zero latency.

Sends your inputs back instantly — keyboard, mouse, touchpad.

Does not heat up / needs no heavy cooling — passive cooling is enough, making it completely silent.

Upgrade, repair, or customize each module — keyboard, screen, battery, mic, camera.

Works anywhere in the house, no desktop moving required.

Slide 4: How It Works

Desktop PC does the heavy lifting

Games, rendering, software, all run on your main PC.

Thin client receives display & audio

Hardware decode optimized for efficiency.

Thin client sends inputs back

Keyboard, mouse, touchpad, or optional mic.

Optional modules

Backlit keyboard, camera, speakers, custom touchpad.

Enjoy desktop power with laptop convenience.

Slide 5: Why It’s Unique

Open-source and transparent: Hardware, software, and costs fully disclosed.

Fully modular: Replace or upgrade parts without buying a new device.

High performance per dollar: Desktop-level FPS at a fraction of the laptop price.

Customizable: Three versions — general use, mid-range gaming, high-end gaming with RGB & mechanical keyboard.

Energy efficient: Low power consumption and no overheating.

Slide 6: Target Users

Gamers wanting desktop-level performance anywhere

Professionals needing portable high-res displays for editing or design

Students or remote workers who want desktop power without carrying a full PC

DIY enthusiasts and modular hardware lovers

Slide 7: Product Versions
Version	Display	Performance	Key Features	Price
General Use	75Hz IPS	Light gaming	Modular, low cost	$
Mid-Range Gaming	120Hz	Moderate gaming	Modular, some upgraded parts	$$
High-End Gaming	240Hz+	High-end gaming	Fully customizable chassis, mechanical keyboard, RGB	$$$

Modular features mean users only buy what they need.

Slide 8: Prototype & Roadmap

Phase 1: Software prototype using existing hardware (HP EliteDesk, PC monitor)

Phase 2: Real prototype with Orange Pi 5, testing latency, display, input forwarding

Phase 3: Full hardware with modular display, battery, keyboard, and optional modules

Phase 4: Open-source release & crowdfunding / initial production

Lean, iterative approach reduces cost and risk.

Slide 9: Why Investors / Backers Should Care

Open & transparent business model: Publish BOM and cost transparency.

High potential for adoption: Everyone loves portable desktop power.

Repairable & sustainable: No more disposable laptops.

Community-driven: Open-source attracts helpers, developers, and early adopters.

Slide 10: Call to Action

Pre-order or support the first prototype today

Join a revolution in modular desktop computing

Be part of the community that brings desktop power anywhere

Tagline:
“Desktop power. Anywhere you want it.”






Project Summary: Modular Thin-Client Hardware
1️⃣ Concept / Idea

You want to create a modular, lightweight “thin client” device that connects to a desktop PC and lets users use it anywhere in the house or remotely.

The device does not perform heavy computation itself — all processing (gaming, rendering, software, AI) is done by the desktop PC.

The thin client only receives video/audio from the PC and sends back user inputs (keyboard, mouse, touchpad, optional mic).

Goal: give desktop-level performance in a portable, modular form without overheating, heavy hardware, or high cost.

2️⃣ Core Features / Design Principles

Modularity: Users can optionally include/remove modules like keyboard, touchpad, microphone, camera, Wi-Fi, USB ports, speakers.

Upgradeable / Repairable: Inspired by Framework Laptop — users can swap parts if broken, reducing long-term cost.

Open Source / Transparent: Hardware schematics, BOM, assembly instructions, and software will be publicly available.

Three versions planned:

General purpose: light gaming, IPS 75Hz display, low cost.

Mid-range gaming: 120Hz display, some cheap modular parts but powerful enough GPU/SoC for gaming, medium cost.

High-end gaming: fully customizable chassis, mechanical keyboard, RGB lighting, high-refresh display (240Hz+), high cost.

Optional backlit keyboard for night/low-light operation.

3️⃣ Hardware Approach
Prototype vs Production

Prototype: use off-the-shelf dev boards (e.g., Orange Pi 5, RK3568, RK3588, or Raspberry Pi for software-only tests)

Production: custom PCB with only required components for cost, power, and size optimization

Core Components for Prototype
Component	Recommendation / Purpose
SoC	Rockchip RK3588S / Orange Pi 5 board for hardware decode (AV1)
RAM	4GB LPDDR4 (enough for decoding and OS)
Storage	32GB eMMC for OS + software
Display	Initially PC monitor for testing; later laptop eDP panel
Power	Wall adapter for now; later battery with BMS
Input	USB keyboard + mouse; later integrated touchpad
Network	Ethernet/Wi-Fi for client-server communication
Optional	Mic, camera, speakers, backlit keyboard, USB ports

Focus on minimal setup first, then gradually add optional modules.

4️⃣ Software Architecture

Desktop PC: runs software to capture screen, encode video (AV1 preferred, H.264/VP9 for early testing), and send to thin client; receives keyboard/mouse inputs.

Thin Client Hardware: decodes video, displays it, forwards user input to PC.

Goal: offload as much work to PC as possible, thin client only decodes video and handles input.

Linux minimal distro (Armbian or Buildroot) on dev board for testing; QEMU can be used for ARM emulation.

5️⃣ Development / Prototyping Strategy
Phase 1 (Early Software Prototype)

Use HP EliteDesk mini PC to simulate the thin client hardware:

Run client and server software on the same machine or separate VM

Test input forwarding, video streaming, network latency

Use PC monitor for display

Use H.264 initially, switch to AV1 when Orange Pi arrives

Phase 2 (Hardware Prototype)

Buy Orange Pi 5 4GB for realistic ARM hardware and hardware video decode

Connect to PC monitor first

Test streaming, inputs, latency

Phase 3 (Full Prototype)

Add optional modules (battery, eDP laptop panel, touchpad, backlit keyboard, speakers, mic, camera)

Test real-world latency, battery, and thermal performance

6️⃣ Manufacturing & Business Approach

Do not buy expensive manufacturing machines

Use EMS (Electronics Manufacturing Services) for PCB assembly, component sourcing, and small production runs

Funding strategy:

Early: use pre-orders or crowdfunding to finance first batch

Investors only after proven demand

Open, transparent pricing: publish BOM + cost + small profit (~5–10%)

Lean, iterative design: test software first, then hardware, then final assembly

7️⃣ Prototyping Boards Options
Board	Price	AV1 Decode	Notes
Orange Pi 5 4GB	~$130	Yes (hardware)	Best realistic prototype; matches production performance
RK3588 dev board	$200–$300	Yes	More expensive, optional
Raspberry Pi 4/5	$35–90	No AV1 hardware; software decode only	Good for software-only tests; cheap
8️⃣ Key Notes / Reminders

Backlit keyboard must be included for low-light usage

Use PC monitor first; laptop panel later

Buy hardware gradually; only add optional modules after concept proven

Dev board only for prototype; production uses custom PCB

ARM architecture preferred (low power, hardware decode, cost)

Software simulation can be done on HP EliteDesk using VM or QEMU

✅ Overall Concept in One Sentence

A modular, repairable, open-source thin-client hardware device that streams video/audio from a desktop PC, forwards input, and gives users portable, high-performance desktop experience at low cost, while allowing phased prototyping and gradual hardware integration.









