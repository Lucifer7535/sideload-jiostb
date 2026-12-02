# Jio STB ADB Setup Guide (Windows 10 & 11)

A beginner-friendly, clutter-free walkthrough for enabling **network ADB debugging** and sideloading custom launchers and apps onto supported Jio Set-Top Boxes (STBs), using a Windows PC and your home Wi-Fi router.

This repository is a fork. All credit for the original research, tooling, and instructions belongs to the upstream project: [ilikechocopies/sideload-jiostb](https://github.com/ilikechocopies/sideload-jiostb).

The only change here is an expanded `README.md`, with more detailed steps and clearer explanations of the issues I ran into while following the original guide. I hope it helps you too.

> [!TIP]
> **Need help?**
> * **Reddit:** Reach out directly to me at [u/lucifer7535](https://www.reddit.com/user/lucifer7535)
> * **Instagram:** [@pranaypawar7535](https://instagram.com/pranaypawar7535)

> [!NOTE]
> **Supported hardware and firmware:**
> * **JMSC200Av2** and **JMSB200A** across firmware builds `22.1.09`, `24.1.39`, `25.1.9`, and older.
> * **JHS series (JHSC200 v1 / JioOS 2.0 / JHSD200)** on firmware builds `stb-jhcs200-11.3.46` and `stb-jhcsd200-11.3.46`.
>
> Both box families use the exact same `./stage1.sh` workflow. The only difference is in **Step 8**, where you launch the proxy listener that matches your model.

> [!TIP]
> **Don't panic if something goes wrong:**
> * **Box acting up?** Factory reset your Jio STB to restore the default settings, then start over.
> * **Wi-Fi not connecting properly?** Open the network settings, choose **Forget Network**, re-enter your password, and reconnect.

> [!IMPORTANT]
> **Package installer limitation (read this first):**
> Jio disabled the stock Android package installer UI on the box. Because of this, you cannot simply click an APK file on the TV to install it. **Every time you want to install an app, you must install it over ADB** from your PC:
>
> ```bash
> adb install "filename.apk"
> ```

---

## ✨ What Happens After Running the Script?

Once you execute Stage 1, the script performs several quality-of-life modifications on your Jio STB:

* 🔓 **ADB enabled:** Network ADB is activated (the authorization expires in 2037), so you can manage and sideload apps from your PC.
* 🚀 **Monet Launcher activated:** Replaces the cluttered stock interface with a clean, customizable TV launcher. The stock launcher is suspended to prevent it from reverting after a reboot.
* ⚡ **Shevery (Shizuku-compatible API) installed:** A standalone manager that lets supported apps access privileged system APIs over ADB.
* 🛑 **Automatic firmware updates blocked:** OTA auto-updates are disabled (`com.jio.*` on JMSC/JMSB and `com.iwedia.*` on JHS), so your setup is not overwritten.
* 🚫 **Startup boot ads disabled:** The commercial promo and intro ads shown when the STB powers on are suppressed.

---

## ⚡ Quick Navigation

* [Prerequisites](#-prerequisites)
* [Step-by-Step Guide](#-step-by-step-guide)
  * [1. Network Pairing](#step-1-network-pairing)
  * [2. Get the Host IP](#step-2-get-the-host-ip)
  * [3. Configure the STB DNS via the USB Trick](#step-3-configure-the-stb-dns-via-the-usb-trick)
  * [4. Run Docker](#step-4-run-docker)
  * [5. Set Up Technitium DNS](#step-5-set-up-technitium-dns)
  * [6. Deploy the TLS Containers](#step-6-deploy-the-tls-containers)
  * [7. Isolate the Network & Temporarily Disable the Firewall](#step-7-isolate-the-network--temporarily-disable-windows-firewall)
  * [8. Launch the Proxy Listener (Model Specific)](#step-8-launch-the-proxy-listener)
  * [9. Initialize Git Bash & Run a Health Check](#step-9-initialize-git-bash--health-check)
  * [10. Execute Stage 1](#step-10-execute-stage-1)
  * [11. Verify the ADB Connection](#step-11-verify-the-adb-connection)
  * [12. Teardown & Reset](#step-12-teardown--reset)
* [How to Install Apps via ADB](#-how-to-install-apps-via-adb)
* [Mic Fix for Sideloaded Apps (MicBridge)](#-mic-fix-for-sideloaded-apps-micbridge)
* [Ad Blocking Without Breaking Time Sync](#-ad-blocking-without-breaking-time-sync)
* [Advanced CLI Options](#-advanced-cli-options)
* [Credits & Acknowledgments](#-credits--acknowledgments)

---

## 🛠 Prerequisites

Install these utilities on your Windows system before starting:

| Tool | Purpose | Download |
| ----- | ----- | ----- |
| **Docker Desktop** | Hosts the local GenieACS backend services | [Official download](https://docs.docker.com/desktop/setup/install/windows-install/) |
| **Python 3** | Runs the proxy and diagnostic scripts (leave **Add python.exe to PATH** checked during install) | [python.org](https://www.python.org/downloads/) |
| **Technitium DNS** | Overrides local domain resolution so the STB reaches your PC | [technitium.com](https://technitium.com/dns/) |
| **Git for Windows** | Provides the Git Bash terminal environment | [gitforwindows.org](https://gitforwindows.org/) |

> [!NOTE]
> The Android platform-tools ADB binaries are already bundled inside this folder, so you do not need to install the Android SDK separately.

> [!IMPORTANT]
> **Keep your internet connection up until Step 7.** Docker needs internet access to pull the GenieACS and TLS container images, and Technitium must be configured before you cut the router off from the WAN.

---

## 🚀 Step-by-Step Guide

### Step 1: Network Pairing

* Connect your Windows PC to your primary home Wi-Fi.
* Connect your Jio STB to the same router, either over standard Wi-Fi or Ethernet.
* **Do not use Guest Wi-Fi.** Guest networks isolate connected devices, so the STB will not be able to reach your PC.

### Step 2: Get the Host IP

Open Command Prompt (`Win + R` → `cmd`) and run:

```cmd
ipconfig
```

Find the **Wireless LAN adapter Wi-Fi** section (or **Ethernet**, if you are wired), and copy the **IPv4 Address** — for example, `192.168.29.13`. You will need this address in Steps 3, 5, and 9.

### Step 3: Configure the STB DNS via the USB Trick

> [!NOTE]
> An empty USB pendrive is required only to access the hidden stock Android settings menu. Any spare drive will do.

1. Plug the USB thumb drive into the Jio STB.
2. Turn on the STB → launch **My Music** → **Settings** → select **Eject USB**.
3. Tap **Internal Storage** → open **Apps** → select the stock **Settings** app (the gear icon).
4. Navigate to **Network** → select your Wi-Fi network → open **Advanced IP Settings**.
5. Change **IP Settings** from **DHCP** to **Static**.
6. Set an **IP Address** in the same subnet as your router. If your PC's address is `192.168.29.13`, choose an unused address in the same range — for example `192.168.29.128` (anything free on your network works).
7. Leave **Gateway**, **Subnet Mask**, and **DNS 2** unchanged.
8. Set **DNS 1** to your Windows PC's IPv4 address from Step 2.
9. Save the settings and confirm that the STB reconnects to Wi-Fi.

> [!WARNING]
> If the **Gateway** or **IP Address** fields clear themselves when you switch to Static, switch back to DHCP, note the default values, switch to Static again, and re-enter them manually before saving.

#### Alternate Method: No USB Drive Available

1. Open **Settings** on the Jio STB.
2. Select **General** → **About** → **Details**.
3. Press the `OK` button on the remote 10 times.
4. Go back twice and open **System Settings**.
5. **Android Settings** now appears as the last entry in the list. Open it.
6. Open the Wi-Fi settings → select your Wi-Fi network → **Advanced IP Settings**.
7. Change **IP Settings** from **DHCP** to **Static**.
8. Set an **IP Address** in the same subnet as your router (see Step 3, item 6), leaving **Gateway**, **Subnet Mask**, and **DNS 2** unchanged.
9. Set **DNS 1** to your Windows PC's IPv4 address from Step 2.
10. Save the settings and confirm that the STB reconnects to Wi-Fi.

### Step 4: Run Docker

Docker Desktop requires WSL 2 on Windows. If you have not enabled it yet, open **Windows PowerShell** as Administrator and run:

```powershell
wsl --install
```

Reboot when prompted, then launch **Docker Desktop** from the Start menu and wait until the engine status shows as running (the whale icon in the system tray stops animating). If Docker asks you to enable WSL 2 during setup, accept and reboot.

You can confirm the engine is up from Git Bash at any time with:

```bash
docker info
```

### Step 5: Set Up Technitium DNS

Technitium runs on your PC and answers DNS queries from the STB, pointing `acs.oss.jio.com` at your machine.

1. Open the Technitium console in your browser at [`http://localhost:5380`](http://localhost:5380). On first launch, create an admin password.
2. Go to **Zones** → click **Add Zone**:
   * **Zone Name:** `jio.com`
   * **Zone Type:** `Primary Zone`
3. Open the `jio.com` zone → click **Add Record**:
   * **Name:** `acs.oss`
   * **Type:** `A`
   * **IP Address:** *your Windows IPv4 address from Step 2*
4. Save the record and make sure the `jio.com` zone is **Enabled**.

The resulting record, `acs.oss.jio.com`, is the ACS endpoint the STB requests during boot. If it does not resolve to your PC, the STB will never contact your local GenieACS instance.

### Step 6: Deploy the TLS Containers

1. Open File Explorer and navigate to the `sideload-jiostb/tls` folder.
2. Click the address bar, type `cmd`, and press **Enter**.
3. In Command Prompt, run:

```cmd
docker compose up -d
```

4. Confirm the containers are running:

```cmd
docker compose ps
```

> [!NOTE]
> The first run pulls the container images and can take several minutes. This is the main reason Steps 4–6 must be completed before you unplug the fiber cable in Step 7.

### Step 7: Isolate the Network & Temporarily Disable Windows Firewall

1. **Unplug the incoming internet connection:**
   Unplug the **WAN / incoming fiber cable** from your router, but keep the router powered on. Both devices must be able to talk over the local network without active internet access, so the STB is forced to use your local DNS and ACS server instead of Jio's real ones.

2. **Temporarily disable Windows Defender Firewall:**
   > [!IMPORTANT]
   > Windows Firewall frequently blocks incoming connections from the STB on port **53** (DNS) and ports **8443/9443** (TLS proxy), which makes the process fail silently. Turn it off temporarily:
   >
   > 1. Press `Win + R`, type `firewall.cpl`, and press **Enter**.
   > 2. Click **Turn Windows Defender Firewall on or off** in the left menu.
   > 3. Select **Turn off Windows Defender Firewall (not recommended)** for both the *Private* and *Public* network profiles.
   > 4. Click **OK**. You will turn the firewall back on in Step 12.

### Step 8: Launch the Proxy Listener

The proxy front end terminates the TLS connection from the STB and forwards the traffic to GenieACS. Pick **Option A** or **Option B** depending on your model.

#### Option A: JMSC / JMSB Boxes (Default)

In the same Command Prompt window (inside the `tls` folder), run:

```cmd
python -m pip install pycryptodome
python pass_front.py
```

Leave this window running for the rest of the process. `pass_front.py` includes a precomputed token fallback, so it still works if `pycryptodome` is not installed.

#### Option B: JHS Boxes (JHSC200 / JioOS 2.0 / JHSD200)

JHS boxes enforce strict system CA certificate validation and reject the default certificate chain, so `pass_front.py` alone is not enough:

1. Open **Git Bash** in the main `sideload-jiostb` folder.
2. Run the automated eMudhra certificate minting script:

   ```bash
   ./jhs/run_acs.sh
   ```

   This recovers the leaked eMudhra intermediate key, mints a certificate trusted by the STB's system certificate store, and launches the proxy on ports 8443 and 9443. Leave this terminal open as well.

### Step 9: Initialize Git Bash & Health Check

1. Open the main `sideload-jiostb` folder.
2. Right-click an empty area → **Show more options** → **Open Git Bash here**.

*(Optional but highly recommended)* Prove your PC setup works before touching the TV:

```bash
python doctor.py --quick
python doctor.py --simulate
```

`--simulate` sends a synthetic Inform through the proxy and GenieACS, verifying that the entire chain is operational. A healthy run looks like this:

```text
$ python doctor.py --quick

Running Quick Chain Health Check...
[PASS] pass_front.py listening on port 8443
[PASS] GenieACS CWMP listening on port 7547
[PASS] GenieACS NBI reachable at http://127.0.0.1:7557
[PASS] DNS acs.oss.jio.com -> 192.168.29.13 (Matches host LAN IP)

$ python doctor.py --simulate

Simulating Full CWMP Chain (Synthetic Inform)...
[1/4] Sending synthetic Inform over TLS to https://127.0.0.1:8443/ ...
[PASS] Inform accepted by GenieACS! (Session cookie: session=9dbd11cb06205528)
[2/4] Sending empty POST with session cookie to close CWMP session...
[PASS] CWMP session completed cleanly (HTTP 204)
```

> [!WARNING]
> **If you see this error:** `[FAIL] DNS acs.oss.jio.com could not be resolved! Check Technitium DNS / hosts`
>
> Your PC is not using Technitium for DNS. Fix it on Windows 10 (the same setting exists on Windows 11):
>
> 1. Search Windows for **View network connections** and open it.
> 2. Right-click your Wi-Fi adapter and select **Properties**.
> 3. Double-click **Internet Protocol Version 4 (TCP/IPv4)**.
> 4. Select **Use the following DNS server addresses**.
> 5. Enter your PC's IP address from Step 2 as the **Preferred DNS server**.
> 6. Run `python doctor.py --quick` again — it should now pass.

> [!NOTE]
> **`[FAIL] Simulated device not found in GenieACS NBI (HTTP 405)`** can be ignored; proceed to the next step.

### Step 10: Execute Stage 1

Make sure Docker, Technitium, and the proxy listener from Step 8 are still running. The script re-checks the whole chain and can start `pass_front.py` on its own if nothing is listening, but **JHS owners must start `./jhs/run_acs.sh` first** — an auto-started proxy uses the default JMSC/JMSB certificate chain (`tls/acs_chain.pem`) and the JHS handshake will fail.

#### 10.1 List the devices GenieACS can see

```bash
./stage1.sh --list-devices
```

This runs the quick health check first, then lists every device in GenieACS. `ONLINE` means the device phoned home within the last **15 minutes**; anything older is shown as `STALE (Xm ago)`.

If exactly one device is online, the script selects it automatically:

```text
[2/6] Finding device in GenieACS...
  Auto-selected device: CCF55F-JHSD200-RFLSBBII2242025
```

If there are several (or none), you get a prompt:

```text
  1 online, 2 total:
    1) 000000-TEST-JioSTB-SIMULATED-9999  [STALE (25m ago)]
    2) CCF55F-JHSD200-RFLSBBII2242025     [ONLINE]
```

> [!NOTE]
> `doctor.py --simulate` deletes its simulated test device when it finishes, so a normal run shows **only your real STB**. A leftover `TEST-JioSTB-SIMULATED` entry just means an earlier cleanup failed.

At the prompt, enter the device **number**, a **serial number**, or `wait` (polls for a new Inform for up to 10 minutes). You can also skip the prompt entirely with `--device <FULL_ID>` or `--serial <SN>`.

#### 10.2 Run the full script (Recommended)

```bash
./stage1.sh --stb-ip 192.168.29.128
```

Use the static IP you assigned in Step 3. Without `--stb-ip` the script asks for it; you can also export `STB_IP=192.168.29.128` beforehand.

What each phase does:

1. `[1/6]` — checks curl, Python, ADB and the GenieACS NBI, then starts `pass_front.py` if ports 8443/9443 are not already listening (log: `tls/pass_front.log`, PID: `tls/pass_front.pid`).
2. `[2/6]` — discovers/selects the STB.
3. `[3/6]` — queues a full `refreshObject` so GenieACS knows every parameter.
4. `[4/6]` — queues `USBDebugging=true`, debug validity to 2037, and `FOTA.Disable` / `FOTA.DowngradeEnable` (downgrade validity to 2037).
5. `[5/6]` — connects to `STB_IP:5555` (retries every 5 seconds for about 5 minutes) and waits up to 120 seconds for the RSA prompt on the TV.
6. `[6/6]` — post-setup over ADB: Developer Options, OTA services disabled (`com.jio.*` and `com.iwedia.*`), staged updates cleared, Jio Ad Service uninstalled, bundled APKs installed in priority order, Monet set as home with the stock launcher suspended/disabled, and permissions granted to Shevery/Shizuku.

#### 10.3 Power-cycle at the right moment (critical)

TR-069 tasks only apply during a boot Inform, so the timing matters:

* **Single run:** as soon as `[5/6]` prints `Trying adb.exe connect …`, unplug the STB from the wall, wait 5 seconds, and plug it back in. The script keeps retrying for ~5 minutes, so the box normally finishes booting inside that window. Accept the RSA prompt on the TV when it appears. If the script times out, wait for the box to finish booting and re-run with `--skip-prereqs --stb-ip <IP>`.
* **Another Approach: Two-phase (If don't want to run full script):**

  ```bash
  ./stage1.sh --tasks-only
  # cold power-cycle the STB now, then wait for a full boot
  ./stage1.sh --skip-prereqs --stb-ip 192.168.29.128
  ```

  `--tasks-only` queues the TR-069 tasks and exits before the ADB stage. It is a supported fallback — `jhs/run_acs.sh` suggests exactly this flow.

Re-running is safe: `queue_task_once` skips tasks that are already queued. Use `./stage1.sh --tasks` to inspect the queue and `./stage1.sh --clear-tasks` to reset it.

> [!NOTE]
> A **stale** device is fine — the tasks queue up and apply on the next boot, which is why the cold power-cycle below is mandatory.

> [!IMPORTANT]
> **A cold power-cycle is mandatory (unplug the wall power):**
> The Jio STB only contacts the ACS server during **boot**. Its periodic background check-in takes hours, and remote wake is impossible because `NATDetected=True` closes incoming port 7547 on the STB.
>
> 1. Unplug the STB power adapter from the wall — do not just put it in standby with the remote.
> 2. Wait 5 seconds, then plug it back in.
> 3. Let it boot up completely.

> [!WARNING]
> **Leave TR-069 enabled unless you know why you need otherwise.** The script skips disabling `com.jio.tr069client` by default. The opt-in flag `--yes-disable-tr069` also blocks remote app triggers, but on some firmware it prevents ADB port 5555 from surviving future reboots. **Never use it on JHS boxes** — their boot process uses TR-069 to re-assert `USBDebugging`.

> [!NOTE]
> **Bundled APKs are installed automatically.** Stage 1 installs every `*.apk` in the repo root except AnExplorer/Stremio, in the order Monet → Shevery/Shizuku → everything else. Keep the folder clean, and use `adb install` (see below) for anything you add later.


#### 10.5 After a successful run

`pass_front.py` is left running on purpose so the STB can keep informing; stop it with `./stage1.sh --stop` when you are done (Ctrl+C during the script stops it immediately). Then continue to Step 11 to confirm ADB and accept the key prompt.

### Step 11: Verify the ADB Connection

> [!NOTE]
> **"Allow USB debugging?" dialog on the TV:**
> No prompt appears on your TV until the STB boots and applies the CWMP task. Once it connects, the screen displays an RSA key prompt.
> Check **Always allow from this computer** and select **OK**.
> If `adb connect` initially reports `failed to authenticate` or `unauthorized`, that is completely normal before you approve the prompt. Simply run `adb connect <STB_IP>:5555` again afterwards.

In Git Bash, connect to the static IP you assigned in Step 3 (for example `192.168.29.128`) and confirm the connection:

```bash
adb connect 192.168.29.128:5555
adb devices
```

Your device should now be listed with the status **`device`**. If the list is empty, run `adb kill-server` followed by `adb devices` to restart the ADB daemon, then try `adb connect` again.

### Step 12: Teardown & Reset

Once ADB is confirmed and your setup is complete:

1. Stop `pass_front.py` / `run_acs.sh` with `Ctrl + C` in its window, or run `./stage1.sh --stop`.
2. In Git Bash (from the `tls` folder), stop the Docker containers:

   ```bash
   docker compose down
   ```

3. Reconnect your router's incoming WAN/Internet cable.
4. **Turn Windows Defender Firewall back on:** press `Win + R` → `firewall.cpl` → **Turn Windows Defender Firewall on or off** → restore both profiles.
5. If you set a **Preferred DNS server** during Step 9, switch it back to **Obtain DNS server address automatically**.

---

## 📲 How to Install Apps via ADB

Because the built-in package installer UI is disabled on the STB, install any Android TV APK from your PC:

1. Connect your PC to the STB over ADB, if it is not already connected:

   ```bash
   adb connect <STB_IP_ADDRESS>:5555
   ```

2. Sideload your preferred application:

   ```bash
   adb install "C:\path\to\your_app.apk"
   ```

3. The app appears immediately inside **Monet Launcher**.

> [!TIP]
> If `adb install` fails with `INSTALL_FAILED_*`, add `-r` to replace an existing copy (`adb install -r "app.apk"`), and double-check that the APK is built for Android TV / your box's CPU architecture.

---

## 🎙 Mic Fix for Sideloaded Apps (MicBridge)

On the JHSD200 the remote's microphone only works in Jio/preset apps. In anything sideloaded (SmartTube, Nuvio, Kodi, Jellyfin, …) the mic opens the Jio voice overlay and the result is dropped. **MicBridge** fixes that without root.

![MicBridge demo: the mic key is pressed in SmartTube, the listening card replaces the Jio screen, and "Hello world" lands in the search box](micbridge/docs/demo.gif)

*Recorded on a JHSD200 with a real remote press: mic key → listening card (the stock Jio screen is covered) → searching → SmartTube results for “Hello world”.*

| SmartTube | Prime Video | Zee5 |
| :---: | :---: | :---: |
| ![SmartTube search results for "the boys"](micbridge/docs/screenshots/smarttube.png) | ![Prime Video search results for "the boys"](micbridge/docs/screenshots/prime-video.png) | ![Zee5 search results for "batman"](micbridge/docs/screenshots/zee5.png) |

> [!TIP]
> MicBridge now has its own repository with source, issues and release builds: **[github.com/Lucifer7535/micbridge](https://github.com/Lucifer7535/micbridge)**. The copy in [`micbridge/`](micbridge/) is kept in sync for convenience.

### Why it is broken

- The mic key reports `KEYCODE_VOICE_ASSIST` (231, scan code 217) and is hard-wired in the system keylayout. The firmware's `IWediaJioPodsHelper` intercepts it in `system_server` and hard-launches `com.android.app.jio.voiceassist`.
- That app is the only client the Jio speech service accepts: a second `SpeechRecognizer` gets `concurrent startListening received - ignoring this call`, and the Jio app can crash.
- Neither the keylayout nor the voice component can be changed on a production build (`pm disable-user` returns `SecurityException: Shell cannot change component state`), and accessibility services cannot consume the key event.

### How MicBridge works

1. The firmware launches the Jio voice overlay as usual and you speak normally.
2. MicBridge's accessibility service detects the overlay — from the window event, from its own poll after the mic key, or from Jio's text events — and reads the recognised text from `com.android.app.jio.voiceassist` (`voiceStatesView` and a few alternate ids), waiting until the text is stable or the result banner appears.
3. It closes the overlay with `GLOBAL_ACTION_BACK`.
4. It types the text into the app that was in the foreground: the focused text field, otherwise the first editable field, otherwise a Leanback search box (`StreamingTextView`/`SearchEditText` or an id like `lb_search_text_editor`). A plain `EditText` is submitted with the app's own search button, so in-app search screens work too.
5. Otherwise it clicks a search entry: a node whose label/id mentions "Search", or the collapsed icon-only left rail that apps such as Zee5 use. It then retries on the screen that opens and types there.
6. If the app exposes no text field and no search entry at all, it opens the app's own search results with a deep link: `youtube.com/results?search_query=…` for TizenTube/Cobalt YouTube builds, `app.primevideo.com/search?phrase=…` for Prime Video, a Google search for supported browsers. Field delivery is always tried first, so SmartTube and TV Bro keep their normal behaviour.

Routing is global: every app gets the mic **except** the Jio presets (JioTV+, Hotstar, Netflix, Zee5, SonyLIV, Sun NXT, …, all `com.jio.*` / `com.jiostb.*` / `com.jiotv.*`), Settings, SystemUI, `com.iwedia.*`, the current launcher and the voice app. The presets are left alone by default because their own mic button already works, but you can tick them on in the on-TV settings screen; the system apps can never be enabled. TizenTube and Prime Video are handled through their search deep links; Prime's profile picker is answered automatically (it presses OK on the highlighted profile, i.e. the last one used) and stays covered by the MicBridge card. Everything else is handled — **including apps the Jio launcher added to `Settings.Global remote_app_list`** (TVExplorer, Shevery, …).

### Open apps by voice

Version 1.6 also turns the mic into a command box. Say **"open SmartTube"**, "launch Kodi", "run Nuvio" or "go to Settings" and the app comes to the front, from any screen the mic key reaches. A query can be chained: `open YouTube and search lofi beats`. Names come from the apps actually installed on the box, so newly sideloaded APKs work straight away; spacing and speech-recognition slips ("smart tube", "netflik", "tisan tube" for TizenTube) are tolerated and an ambiguous name is not guessed.

A recognised command never falls through to a text field: when the spoken name matches no installed app (or several), the card says **App not installed** / **App name not recognised** and nothing is typed. Anything that is not a command still goes to the current app as a search.

Two switches in the MicBridge settings screen control this, both on by default:

- **Open apps by voice** — the command grammar itself.
- **Listen in every app** — also listen in apps that keep the stock mic (Jio presets, Settings, the launcher, …). On the launcher the card replaces the Jio voice screen and that screen is closed afterwards; in the other Jio/preset apps MicBridge listens silently and hands anything that is not a command back to the stock assistant. Turn it off to use commands only in routed apps.

### The listening card

For every routed app the stock Jio screen is replaced by a full-screen card:

- **Listening…** with an animated voice indicator and the live transcript as Jio recognises it.
- **Searching “…”** with the final query once the text stabilises.
- It fades as soon as the text is typed or the app's search is launched, so it never covers the results.

The card is an accessibility overlay: it cannot be focused or touched, so it never steals the mic key. It is raised at full opacity on the mic key press itself, before the Jio window opens, so the stock assistant does not show through; if no Jio window ever appears, the card removes itself after about two seconds. The bars are decorative — Jio owns the microphone while listening, so MicBridge cannot read the audio level. If your Jio build only exposes the final text, you see the animation until the query appears. Jio/preset apps keep the stock overlay.

A recognised voice command switches the card to **Opening <app>** for about a second and a half; with a search tail it becomes **Searching “…”** in the launched app.

### Pick apps on the TV

The settings app (in the launcher as **MicBridge**) is remote friendly: one full-width row per option, with **UP/DOWN** to move and **OK** to activate. Choose **All apps** (default) or **Only selected apps** (a pure allowlist seeded from the current selection). In allowlist mode a **Choose apps** row opens a dedicated picker where **UP/DOWN** scrolls the list, **OK** toggles the focused app and **BACK** returns to Settings. Changes apply on the next mic press — no restart, no adb. The **Voice commands** section holds the two voice-command switches.

The first time you open it, a setup card asks for the microphone and opens the firmware's settings for the one accessibility toggle. The button opens the Android TV settings app directly (`com.android.tv.settings`), because the Jio vendor settings app has no accessibility page; on this firmware **Accessibility** is under **Device Preferences**, and the card keeps that path visible while the switch is off. Afterwards it shows both statuses and can reopen either setting.

The same APK also registers a handler for `RecognizerIntent.ACTION_RECOGNIZE_SPEECH`, which this firmware is missing entirely. That is what makes in-app mic buttons (such as SmartTube's search orb) work too.

> [!NOTE]
> The Jio voice overlay still starts on every press. The firmware always starts it, and hiding it would require root. On routed apps MicBridge covers it with its own card from the key press itself; Jio/preset apps keep stock behaviour.

### Install

```bash
adb connect <STB_IP>:5555
adb install -r micbridge/micbridge.apk
```

`-r` replaces an existing copy. You can still add `-g` to grant the microphone up front, but it is not required: the first-run screen asks for it. Open **MicBridge** from the launcher after installing and follow the two setup rows.

### Enable the accessibility service manually

Normally the in-app setup card takes you here; these commands are for headless or scripted installs. Installing an APK kills the accessibility binding, so re-enable it after every `adb install`. Keep whatever stock services are already in the list (on this box `com.iwedia.ledmanager/...KeyEventMonitorService` and `com.klevico.monet/...LauncherAccessibilityService`) — replacing the list with only MicBridge will break the remote and launcher keys.

```bash
CUR=$(adb shell settings get secure enabled_accessibility_services | tr -d '\r')
case "$CUR" in
  *dev.dedsec.micbridge*) NEW="$CUR" ;;
  ""|null) NEW="dev.dedsec.micbridge/.MicA11yService" ;;
  *) NEW="$CUR:dev.dedsec.micbridge/.MicA11yService" ;;
esac
adb shell settings put secure accessibility_enabled 0
adb shell settings put secure enabled_accessibility_services "$NEW"
adb shell settings put secure accessibility_enabled 1
```

Check that it bound:

```bash
adb shell settings get secure enabled_accessibility_services
adb logcat -s MicBridge
# I MicBridge: service connected; flags=114 home=com.klevico.monet
# I MicBridge: rules: mode=all enabled=0 disabled=0; allow= block= search=
```

### Test

Press the mic key in SmartTube or Nuvio and speak. You can also inject a query without speaking:

```bash
adb shell am broadcast -a dev.dedsec.micbridge.TEST --es target com.nuvio.tv --es query "hello"
```

Expected: the app opens its search screen if needed and the text appears in the field. For a multi-word query, wrap the whole remote command, because `adb shell` re-splits its arguments:

```bash
adb shell "am broadcast -a dev.dedsec.micbridge.TEST --es target com.zee5.aosp --es query 'the boys'"
```

To see the card without speaking (and without the Jio overlay), add `--ez demo true`:

```bash
adb shell "am broadcast -a dev.dedsec.micbridge.TEST --es target org.smarttube.stable --es query 'hello' --ez demo true"
```

It plays the listening → searching → fade sequence and types nothing.

The same log is written to `/sdcard/Android/data/dev.dedsec.micbridge/files/micbridge.log`.

Also confirm that a Jio/preset app still behaves exactly as before, and that the launcher/Settings do nothing extra.

### Build from source

`micbridge/build.sh` builds the APK directly with the SDK build-tools (no Gradle). It needs JDK 17, build-tools `30.0.3` and platform `android-30`:

```bash
export JAVA_HOME=/path/to/jdk-17
export SDK=/path/to/android-sdk      # must contain build-tools/30.0.3 and platforms/android-30
cd micbridge
./build.sh                            # -> micbridge.apk, signed with micbridge.keystore
```

### Routing rules and overrides

The lists live in `micbridge/app/src/main/java/dev/dedsec/micbridge/Rules.java`: `CORE_EXACT`/`CORE_PREFIX` are never routed, `PRESET_EXACT`/`PRESET_PREFIX` are off by default and can be enabled in the settings app. This is deliberately **not** everything in `Settings.Global remote_app_list`: version 1.0 blocked that whole list, which silently disabled the mic for user-installed apps pinned to the Jio launcher (TVExplorer, Shevery, …).

These `Settings.Global` keys are live overrides on top of the TV settings screen — useful for scripts or when the UI is unreachable. `micbridge_allow` wins, then `micbridge_block`, then the stored selection:

```bash
adb shell settings put global micbridge_allow "com.jio.yt,com.example.*"   # trailing * = prefix
adb shell settings delete global micbridge_allow                          # clear
```

`micbridge_allow` is read live; it always wins over the stored selection and the preset rules.

To force a package back to the stock behaviour, or add a search URL for an app that has no text field, without rebuilding:

```bash
adb shell settings put global micbridge_block "com.example.app,com.other.*"
adb shell settings put global micbridge_search "com.example.app=https://example.com/search?q=%s"
adb shell settings delete global micbridge_block
adb shell settings delete global micbridge_search
```

`micbridge_search` entries are separated by `;` or newlines; `%s` receives the URL-encoded query and is only used after field delivery fails.

### Rollback

```bash
CUR=$(adb shell settings get secure enabled_accessibility_services | tr -d '\r')
NEW=$(printf '%s' "$CUR" | sed 's#:dev.dedsec.micbridge/.MicA11yService##; s#dev.dedsec.micbridge/.MicA11yService:##; s#^dev.dedsec.micbridge/.MicA11yService$##')
adb shell settings put secure enabled_accessibility_services "$NEW"
adb uninstall dev.dedsec.micbridge
```

Uninstalling leaves the stock mic path untouched, so Jio apps keep working.

---

## 🚫 Ad Blocking Without Breaking Time Sync

Run this **after Step 12 (Teardown)**, once the STB is back on your normal router/DHCP. During the setup the box must keep using your PC's Technitium DNS (Steps 3–9).

### Why ad blocking can break the clock

The box does not keep reliable time across a full power cut; after a cold boot it depends on NTP. A filtering resolver (AdGuard, Pi-hole, …) can refuse or rewrite the NTP hostname the box asks for. When that happens `auto_time` never syncs, the clock sits near the epoch, and everything that validates certificates or DRM fails — Netflix/Hotstar refuse to play and logins fail with TLS errors.

The fix is to keep the ad-blocking resolver but give NTP a **raw IP**, so no DNS lookup is involved.

### Configure

```bash
adb connect <STB_IP>:5555

# AdGuard DNS over TLS (encrypted, ad blocking)
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier dns.adguard.com

# NTP by raw IP: no DNS, so the filter cannot block it
adb shell settings put global ntp_server 162.159.200.1

# Keep automatic time and time zone
adb shell settings put global auto_time 1
adb shell settings put global auto_time_zone 1
```

`162.159.200.1` is Cloudflare's anycast NTP address. `dns.adguard-dns.com` is the newer name for `dns.adguard.com` and resolves to the same servers.

Private DNS applies at the OS level, so it does not conflict with the DNS server your router hands out, and it does not touch the Technitium setup used during Stage 1.

### Verify

```bash
adb shell settings get global private_dns_mode       # hostname
adb shell settings get global private_dns_specifier  # dns.adguard.com
adb shell settings get global ntp_server             # 162.159.200.1
adb shell date
```

Then cold-boot: unplug the box, wait ~5 seconds, plug it back in, wait for the home screen and run `adb shell date` again. It should show the correct local time with no manual step, and in-app/launcher ads should be gone.

### Rollback

```bash
adb shell settings put global private_dns_mode off
```

The raw-IP `ntp_server` is harmless to leave in place; to restore the firmware default, use `adb shell settings delete global ntp_server`.

---

## 🧰 Advanced CLI Options

| Command | Purpose |
|---|---|
| `./stage1.sh --doctor` | Run the full diagnostic checklist for ports, NBI, and DNS |
| `./stage1.sh --simulate` | Test a synthetic CWMP session through the TLS front end and GenieACS |
| `./stage1.sh --watch` | Real-time watcher polling for the STB Inform and port 5555 |
| `./stage1.sh --tasks` | Inspect all pending TR-069 tasks queued for your STB |
| `./stage1.sh --clear-tasks` | Clear duplicate or stale tasks from the GenieACS queue |
| `./stage1.sh --stop` | Stop the background `pass_front.py` process |
| `./stage1.sh --yes-disable-tr069` | Explicitly permit disabling `com.jio.tr069client` in the script's Stage 6 |
| `./jhs/run_acs.sh` | Mint an eMudhra-forged TLS certificate and start the proxy for JHS boxes |
| `./jhs/jhs_stage1.sh --status` | Display the persisted Iwedia ADB properties and launcher state on JHS |
| `./jhs/jhs_stage1.sh --post-setup` | Sideload Monet/Shevery and disable the Iwedia OTA services on JHS |
| `./jhs/jhs_stage1.sh --clu-probe` | Queue a native root command execution probe via `tr069native` |
| `./jhs/jhs_stage1.sh --clu-read` | Read back the executed command output from the `tr069native` root probe |

---

## ⚠️ Important Disclaimers

* **Scope:** Stage 1 performs modifications such as enabling ADB, queueing downgrade flags, installing Monet Launcher and Shevery, disabling TR-069 settings, and disabling startup ads.
* **Root/Bootloader:** This guide deliberately excludes `unlock.sh` and `pull_boot.sh`. Do not run the Stage 2 utilities unless you know exactly what you are doing.
* **Liability:** Use this only on hardware you own or have explicit authorization to test.

---

## 🌟 Credits & Acknowledgments

* **Sideload Jio STB Repo**
  https://github.com/ilikechocopies/sideload-jiostb

* **Documentation, Windows 11 Streamlining & Maintenance:**
  Maintained by **Vishal Beniwal** (Instagram: [**@soloxsurfer**](https://instagram.com/soloxsurfer) / Reddit: [**u/ilikechocopies**](https://www.reddit.com/user/ilikechocopies))

* **Original Vulnerability Research & Tooling:**
  Massive respect to **Bihaan Sen**, **ak_0o7**, and **Otus9051** for the reverse-engineering and the original [Housekeeping-PoC](https://github.com/JFC-Group/Housekeeping-PoC/) repository. Please star and support their project!

* **JHS Series & eMudhra Chain Research:**
  Huge thanks to **Pavit Chhabra** ([@mesosan16](https://twitter.com/mesosan16) on Twitter) for helping add JHS series support.
