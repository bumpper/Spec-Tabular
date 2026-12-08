# Spec-Tabular

**A self-contained, browser-based system information report and task manager.**

Spec-Tabular is a single-file web app that reports what a browser can actually observe about the machine it is running on - operating system, browser and engine, hardware, display, storage, network, battery, and permission states - and presents it in a live instrument-panel interface. It adds live telemetry, a set of benchmarks, a terminal-style command shell, and a printable system report.

**Live app:** <https://radius.center/spec-tabular/spec-tabular.html>

## Highlights

- **No install, no build, no dependencies.** One HTML file with vanilla CSS and JavaScript. Open it from `file://` or host it on any static web server.
- **Measured, not invented.** Every value comes from a browser API on your machine. Anything a web page cannot access is shown as unavailable instead of being guessed.
- **Honest scope.** This is not a native Task Manager. Browsers cannot enumerate or control operating-system processes, so Spec-Tabular reports only the browser tasks and resources it can genuinely observe.
- **Live instrumentation.** Frame rate, JavaScript heap, origin storage, network transfer, CPU pressure, battery state, and more, sampled continuously while the page runs.
- **Real benchmarks.** CPU, memory, GPU, storage, download, upload, and ping tests you trigger yourself, with results kept in the panel.
- **Privacy by default.** No analytics, no telemetry, no ads. Nothing leaves the page unless you explicitly start a network test.

## Views

| View | What it shows |
| --- | --- |
| **Summary** | Detected operating system and browser, live measurement bay, CPU overview, and the top observable tasks. |
| **Performance** | Main-thread responsiveness, JavaScript heap, origin storage, observed network transfer, GPU identity, frame rate, and CPU pressure. |
| **Processes** | The browser tasks this page can observe and control - the rest of the OS is not enumerable from a web page. |
| **System Info** | A tabulated inventory of the operating system, browser, hardware, display, storage, media, network, battery, and security context. |
| **Startup Apps** | What this document loaded: navigation timing phases and page resources ranked by impact. OS startup programs are not exposed to the web. |
| **Users** | The one local browser session: locale, time zone, display, power state, connection, and privacy posture. |
| **Services** | Browser-exposed platform capabilities and permission states - the closest web equivalent to system services. |
| **Power & Frequency** | Battery state, CPU pressure, and display timing. Wattage, clock speed, and temperature sensors are not available to browsers. |
| **Connections** | Network state, the page's own requests, and optional external checks you trigger yourself. |
| **Benchmarks** | Local and network measurements; see below. |
| **Installed Apps** | Installed web apps, service workers, caches, databases, plugins, and media devices visible to this origin. |
| **Disk Space** | This origin's storage quota and usage. Physical disk capacity is not exposed to web pages. |
| **Terminal** | A terminal-style shell over the same instrumentation - see below. |

## Benchmarks

| Test | What it measures |
| --- | --- |
| CPU - single thread | A fixed single-threaded workload, timed. |
| CPU - multi thread | The same workload spread across all logical processors. |
| Memory | Allocation and copy throughput in JavaScript. |
| GPU | A WebGL drawing workload. |
| Storage | Origin storage read/write throughput. |
| Network - download | An optional 10 MB download from Cloudflare's public speed-test endpoint. |
| Network - upload | An optional 2 MB upload to Cloudflare's public speed-test endpoint. |
| Ping - local | Round-trip message latency to a worker inside this page. |
| Ping - remote | Median HTTP round trip to Cloudflare's speed-test endpoint (not ICMP). |

"Run local suite" runs the CPU, memory, GPU, storage, and in-page ping tests without making any external requests. Network tests only run when you press their buttons.

## Terminal

The Terminal tab opens a shell that matches your operating system's prompt style and queries the same measurements as the rest of the app. Browsers cannot execute OS programs, so commands only inspect this page's own data. Type `help` to list them:

```
os, browser, cpu, mem, gpu, display, storage, net, ip, battery,
tasks, spawn, stopall, bench <id>, theme <name>, date, echo, clear
```

The `ip` command performs a public-IP lookup, and `bench net`, `bench upload`, `bench pingremote` make external requests - both only when you run them.

## Themes and report

- Six themes: Light, Dark, Green, Amber, Blue, and Mono phosphor. The choice is remembered in this browser.
- The **Report** button opens a formatted system report you can print or save, with the full inventory, timings, and live readings.

## Privacy

- No cookies, analytics, or third-party scripts are loaded.
- Theme preference is stored in `localStorage`; nothing else is persisted.
- External requests happen only when you start them: the network benchmarks and the Terminal `ip` command contact public endpoints (Cloudflare's speed-test service and public IP lookup).
- Everything else is measured locally in your browser.

## Running locally

No build step is required.

```bash
git clone https://github.com/bumpper/Spec-Tabular.git
cd Spec-Tabular
```

Then either open `spec-tabular.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8080
# http://localhost:8080/spec-tabular.html
```

Some storage and service-worker features need an `http(s)` origin; everything else works from `file://`.

## Browser support

Spec-Tabular uses whatever the current browser exposes and marks the rest unavailable:

- **Chromium-based browsers** (Chrome, Edge, Brave, Opera) expose the most: User-Agent Client Hints, WebGPU, the File System Access API, and richer network and battery detail.
- **Firefox and Safari** expose a smaller surface, so more rows read "unavailable" - by design, not by failure.

## Repository contents

| File | Purpose |
| --- | --- |
| `spec-tabular.html` | The application - HTML, CSS, and JavaScript in one file. |
| `index.html` | Redirect to the app. |
| `DEMO.html` | Full-window wrapper that embeds the live app. |
| `specs.html`, `specs.xlsx` | Archived specification spreadsheet (Excel HTML export). |
| `favicon.png`, `favicon.ico` | Icons. |
| `LICENSE` | MIT license. |

## License

MIT (c) 2024 Radius1k. See [LICENSE](LICENSE).
