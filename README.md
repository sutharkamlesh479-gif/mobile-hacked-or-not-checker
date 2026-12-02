# 🛡️ Mobile Hacked or Not Checker

<p align="center">
  <strong>ADB-Based Android Security Inspection</strong><br/>
  Inspect selected device indicators. Understand the findings. Stay informed.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Interface-CLI-24292F?style=for-the-badge&logo=windows-terminal&logoColor=white" alt="Command line"/>
  <img src="https://img.shields.io/badge/Access-ADB-4285F4?style=for-the-badge&logo=android&logoColor=white" alt="ADB"/>
  <img src="https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge" alt="Experimental"/>
</p>

**Mobile Hacked or Not Checker** is a Python-based Android inspection utility that communicates with a connected phone through Android Debug Bridge (ADB). It checks selected root, app, ADB, network, system, certificate, and log indicators that may deserve further review.

> [!IMPORTANT]
> This is an experimental indicator-based checker, **not a forensic tool or a guarantee that a phone is safe or compromised**. Findings can be false positives or false negatives. A result such as “NO INDICATORS FOUND” does not prove that a device is malware-free.

---

## ✨ What it checks

| Inspection area | Purpose |
|---|---|
| 📱 Device information | Reads selected device details, Android version, security patch, and SELinux status |
| 🔓 Root indicators | Checks selected root-related binaries, apps, and build indicators |
| 🕵️ Known app indicators | Compares installed package names with a list of selected spyware/stalkerware identifiers |
| ⚠️ Suspicious app names | Flags app-name patterns for manual review |
| 🔌 ADB exposure | Checks selected ADB-related ports and configuration indicators |
| 🌐 Network indicators | Looks for selected network/DNS anomalies |
| 🧩 System indicators | Reviews selected Android system and developer-setting signals |
| 📜 Logs and certificates | Checks selected log and certificate indicators |

The scanner combines multiple signals into a terminal report with findings and severity labels. A name, permission, port, or log entry by itself is not proof of malicious activity.

## 🧠 How it works

```mermaid
flowchart TD
    A["📱 Android phone"] --> B["🔌 USB connection"]
    B --> C["ADB authorization"]
    C --> D["🐍 Python scanner"]
    D --> E["📋 Collect selected device information"]
    E --> F["🔍 Inspect security indicators"]
    F --> G["🧮 Summarize findings"]
    G --> H["🖥️ Terminal report"]
    H --> I["🧭 Manual review & next steps"]

    classDef device fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef scan fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef report fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B,C device
    class D,E,F,G scan
    class H,I report
```

## 🏗️ Inspection architecture

```mermaid
flowchart LR
    subgraph PHONE["📱 ANDROID DEVICE"]
      P1["Installed packages"]
      P2["System properties"]
      P3["ADB / network signals"]
      P4["Logs & certificates"]
    end

    subgraph ENGINE["🐍 PYTHON SCANNER"]
      E1["ADB communication"]
      E2["Indicator checks"]
      E3["Finding summary"]
    end

    subgraph OUTPUT["📊 TERMINAL OUTPUT"]
      O1["Device overview"]
      O2["Detected indicators"]
      O3["Severity & overall status"]
    end

    PHONE --> E1
    E1 --> E2
    E2 --> E3
    E3 --> OUTPUT
```

## ⚙️ Requirements

- Python 3
- Android Debug Bridge (ADB), available on your computer's PATH
- Android phone and a USB data cable
- USB debugging enabled on the phone
- Authorization approved on the phone when the ADB prompt appears

## 🚀 Getting started

### 1. Prepare ADB

Install Android Platform Tools for your operating system and make sure the `adb` command works in your terminal.

### 2. Enable USB debugging

On your Android phone:

1. Open **Settings → About phone**.
2. Enable **Developer options** using the build-number option (the exact path varies by manufacturer).
3. Open **Developer options** and enable **USB debugging**.
4. Connect the phone to your computer and approve the computer's debugging prompt.

Only authorize a computer you trust. Turn USB debugging off again when you have finished inspecting the device.

### 3. Verify the connection

Open a terminal and run:

```bash
adb devices
```

Your phone should appear with the status `device`. If it shows `unauthorized`, unlock the phone and review the authorization prompt.

### 4. Run the checker

Clone the repository:

```bash
git clone https://github.com/sutharkamlesh479-gif/mobile-hacked-or-not-checker.git
cd mobile-hacked-or-not-checker
```

Run the scanner:

```bash
python mobile-hacked-checker.python
```

Useful command options:

```bash
python mobile-hacked-checker.python --list
python mobile-hacked-checker.python --quick
python mobile-hacked-checker.python --deep
python mobile-hacked-checker.python --device DEVICE_ID
```

Use `--device` with the device identifier shown by `adb devices`.

## 📊 Understanding the result

The terminal report summarizes device details and the indicators found by the scanner.

- **Indicator found:** investigate the specific evidence; do not assume the device is compromised from one signal.
- **No indicators found:** only means this scanner did not find its selected indicators during that run.
- **Severity labels:** are prioritization hints generated by this project's rules, not a verified forensic confidence score.

Legitimate apps and Android features can trigger suspicious-name, permission, root, network, or log checks. Android versions and ADB permissions can also limit what the scanner can observe.

## 🔐 Safety, privacy & responsible use

- Inspect only devices you own or have explicit permission to assess.
- Read the source code before running it.
- This project is intended for defensive inspection and learning.
- The scanner is designed as an inspection utility; it does not claim to remove malware or repair a compromised phone.
- Do not publish raw scan output without checking it for serial numbers, account names, IP addresses, package details, and other private information.
- Never use a scan result alone to accuse someone of installing spyware or monitoring a device.

For additional guidance, see [SECURITY.md](SECURITY.md).

## 🧪 Development & testing

Run the Python syntax check:

```bash
python -m py_compile mobile-hacked-checker.python
```

The GitHub Actions workflow checks Python syntax. Passing CI does **not** establish detection accuracy, Android-version compatibility, or successful testing on a physical device.

Contributions and carefully sourced detection improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📚 Project files

| File | Description |
|---|---|
| `mobile-hacked-checker.python` | Main ADB-based Android inspection script |
| `tests/` | Automated tests |
| `.github/workflows/python-checks.yml` | Python syntax-check workflow |
| `SECURITY.md` | Security policy and safe-use guidance |
| `CONTRIBUTING.md` | Contribution guidelines |
| `CHANGELOG.md` | Project change history |

## 🗺️ Project roadmap

- [x] ADB device connection and device listing
- [x] Selected root and app-indicator checks
- [x] Selected ADB, network, system, log, and certificate checks
- [x] Terminal scan summary
- [ ] Broader real-device compatibility testing
- [ ] Improve detection rules using credible, verifiable sources
- [ ] Expand automated tests for inspection logic

Roadmap items are plans, not claims that the work is already complete.

## 👨‍💻 Author

**Kamlesh Suthar**

*Built for learning, defensive security, and responsible experimentation.*

---

<p align="center">
  <sub>⚠️ An indicator is a reason to investigate—not a verdict.</sub>
</p>
