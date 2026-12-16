

**Reviewer:**Hirkur Birlingeshwar Babu
**Network Reviewed:** Personal / Family Home Wi-Fi Network (Permission confirmed prior to review)  
**Date of Review:** 16 December 2026  
**Guidance Referenced:** CISA Home Network Security Tips (`cisa.gov`)

---

## 1. Scope & Pre-Change Baseline Notes

- **Authorization:** Confirmed ownership and household permission before reviewing or modifying any router or device settings.
- **Pre-Change Backup:** Recorded existing Wi-Fi encryption mode, admin management settings, firmware version, guest network status, and connected client list prior to making changes so settings could be restored if needed.
- **Privacy Protection:** All Wi-Fi network names (SSIDs), Wi-Fi passphrases, router admin credentials, MAC addresses, and local IP addresses have been omitted or redacted from this report and attached evidence.

---

## 2. Connected Device Inventory

| Device Label | Device Type | Status (Before) | Action Taken / Network Placement |
|---|---|---|---|
| `Laptop-01` | Personal Laptop | Known | Verified OS auto-updates, firewall, and local/cloud backups |
| `Phone-01` | Personal Smartphone | Known | Verified OS/app auto-updates and screen lock |
| `Phone-02` | Family Smartphone | Known | Verified OS/app auto-updates |
| `SmartTV-01` | Smart TV / Media Device | Known (initially unnamed on client list) | Identified by device hostname; moved to isolated Guest Wi-Fi |
| `[Add/Remove Rows]` | `[Device Type]` | `[Known / Unrecognized]` | `[Identified / Removed / Blocked]` |

---

## 3. Before & After Security Checklist

| Item | Before | After | Evidence |
|---|---|---|---|
| **Connected device inventory** | Client list unreviewed; 1 unnamed device (`SmartTV-01`) | All connected devices identified and labeled; no unauthorized clients active | Redacted connected-devices screenshot (MAC/IP addresses hidden) |
| **Wi-Fi encryption** | `[e.g., WPA/WPA2 Mixed Mode]` | `WPA2-Personal (AES)` / `WPA3-Personal` | Redacted wireless security settings screenshot |
| **Wi-Fi passphrase & SSID** | `[e.g., Short/default Wi-Fi password & default router SSID]` | Custom non-identifying SSID and strong 16+ character passphrase (not shared publicly) | Redacted Wi-Fi settings screenshot (SSID & password hidden) |
| **Router admin password** | `[e.g., Default factory admin password]` | Changed to a strong, unique password stored in a password manager | Confirmation note (password never displayed) |
| **Remote administration** | `[e.g., Enabled / Unchecked]` | Disabled (local LAN access only) | Redacted router administration settings screenshot |
| **WPS & UPnP settings** | `[e.g., WPS / UPnP enabled by default]` | WPS and unnecessary UPnP disabled to reduce unauthorized access risk | Redacted advanced wireless/router settings screenshot |
| **Router firmware** | `[e.g., Outdated version vX.Y.Z]` | Checked manufacturer portal; updated to latest available firmware (`[vA.B.C]`) | Redacted firmware status screenshot |
| **Guest network** | Disabled / Not configured | Enabled separate Guest Wi-Fi for visitors and smart/IoT devices | Redacted guest network configuration screenshot |
| **Device OS & app updates** | `[e.g., Manual updates on laptop/phone]` | Automatic OS, browser, and app updates enabled across personal devices | Redacted system update settings screenshots |
| **Important file backups** | `[e.g., Irregular manual copies]` | Verified recent backup of important academic/personal files on separate storage | Redacted backup status screenshot (file names hidden) |

---

## 4. Biggest Risk Found

> **Summary:** The biggest security risk identified during this review was **[insert your actual top finding—for example: leaving the router's default administrator password unchanged / using legacy mixed-mode Wi-Fi encryption / keeping IoT devices on the primary home network without guest isolation]**. Because the router acts as the gateway for every connected device in the home, leaving administrative or wireless entry points weak exposes all household devices to unauthorized access.

---

## 5. Remaining Actions & Honest Limitations

1. **Legacy Smart Device Update Limitation:** `[e.g., SmartTV-01 / older IoT device]` no longer receives frequent manufacturer firmware updates. **Mitigation:** Keep it isolated on the Guest Wi-Fi network so it cannot reach personal laptops or phones, and disable unused smart features.
2. **Quarterly Network Audit:** Schedule a recurring check every 3 months to review the connected device list, verify router firmware updates, and confirm device backups are current.
3. **Household Password Hygiene:** Remind all household members not to share the primary Wi-Fi passphrase with visitors and to use the Guest Wi-Fi instead.

---

## 6. References

1. **Cybersecurity and Infrastructure Security Agency (CISA).** *Home Network Security* & *Module 5: Securing Your Home Wi-Fi.* https://www.cisa.gov
2. **InternCircle Cybersecurity Task Guide.** *Project 04: Home Network Security Checklist.*
```[cite: 10, 11, 12]

---

### Fast 15-Minute Execution Checklist
1. **Log into your router admin page** (check the sticker on the router for the local IP like `192.168.0.1` or `192.168.1.1`) and take quick "Before" screenshots for yourself[cite: 10, 11].
2. **Apply the safe changes** above (admin password, WPA2-AES/WPA3, disable remote management & WPS, check firmware, enable Guest Wi-Fi) and verify updates/backups on your phone and laptop[cite: 11].
3. **Take "After" screenshots**, crop/blur out your Wi-Fi name, passwords, MACs, and IPs, replace the bracketed `[...]` notes in the template with your real results, export to **PDF**, and upload to your GitHub/Drive link[cite: 11, 12].
