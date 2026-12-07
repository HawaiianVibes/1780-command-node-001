mesh-dev/README.md

# Mesh / Dev Work

Separate track for mesh networking. Goal: get a working mesh understood on the bench before it goes into the Pelican case.

## Current Hardware Inventory
- **ASUS X541N (2017)** — Primary bench node / development machine
- **Dell Inspiron 1545 (~2009)** — Extra mesh node or offline content box
- **Samsung N310 (~2009)** — Extra mesh node or test platform
- **LG Q7+** — Handheld mesh client (once paired with a LoRa board)
- **2× Arduino Uno + proto shields + power modules + sensors** — Temperature monitoring and simple experiments inside the case
- Raspberry Pis — dropped for now; plan to buy 2 later

## Current Status
ASUS is being charged. Plan is to install Linux if needed and connect via Ethernet from the main computer for easy file transfer and SSH.

## Next Steps
1. Get ASUS booted and on the network
2. Add 1–2 LoRa boards for real mesh testing
3. Test multi-node behavior with the existing laptops
4. Document what works and what doesn’t