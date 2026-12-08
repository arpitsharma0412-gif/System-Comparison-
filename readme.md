# SysCompare Website

## Run
1. Download and extract the ZIP.
2. Double-click `index.html` to open it in Chrome, Edge, Firefox, or another modern browser.
3. Enter System A and System B specifications, or click **Load sample data**. The **Operating system**, **Processor**, **GPU** and **Architecture** fields have dropdown lists (Windows, Linux, macOS and more; popular CPUs and GPUs; x86-64, ARM64 and other architectures). You can also type any value that isn't listed.
4. The comparison table states which system is better for OS, CPU, GPU, architecture and Python. CPU/GPU use approximate benchmark scores; OS is ranked by how current and supported the release is; 64-bit beats 32-bit; newer Python is better.
5. View the live comparison and click **Export CSV** to save a report.
6. Scroll to **Component pricing** for a rough estimated cost of each system's CPU, GPU, RAM, and storage, and click any **↗** link to open a real-time shopping search for that exact part.
7. Click **🌙 Dark mode** in the header to switch themes; your choice is remembered on this device.

No installation, Python, or server is required.

## Note
Web browsers do not permit ordinary websites to inspect detailed hardware specs such as CPU model, RAM, storage, or GPU automatically. This version uses manual/sample data and performs comparison locally in the browser.

## About the pricing feature
Prices are shown in **Indian Rupees (₹)**. The ₹ figures are **rough reference estimates**, not live prices — a plain offline HTML file can't pull real-time prices from retailer websites (no server, and most shopping sites block that kind of request from a browser page). CPU/GPU estimates are derived from each part's benchmark score and converted from typical global pricing (~₹83/US$1); RAM/storage are estimated per GB. Actual India retail prices are often higher because of GST and import duty, so treat these as ballpark figures only. For an actual current price, click the **↗** link next to any value — it opens a live "price in India" Google Shopping search for that exact part in a new tab.
