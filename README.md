# Foothold File Transfer Builder

### 🔗 [Open the live tool](https://mr-tomr.github.io/file-transfer-builder/)

Given attacker + foothold IPs and a serving port, builds the exact commands to move files to/from a foothold: HTTP
download (curl on Linux, `IEX`/`Invoke-WebRequest` on Windows), uploads back to your server (HTTP PUT / SMB / scp), and
SSH push/pull. The tool list is editable live and OS-tagged. Single static HTML file, no dependencies, no server.

## What it generates

1. **Serve** — the `python3 -m http.server <port> --bind <attacker-ip>` line
2. **Download** — per-tool pullers for the chosen target OS (`Invoke-WebRequest -OutFile` / `curl -o && chmod`), with AMSI/exec-policy fallbacks (`certutil`, `bitsadmin`, WebClient) on Windows and urllib/wget/bash-tcp on Linux
3. **Upload** — HTTP PUT one-shot, `smbclient put` to an impacket share, or `scp`
4. **SSH** — scp pull/push when port 22 is reachable

5. **Alternate transfer methods** — a LOLBAS/GTFOBins panel (download + upload) to fall back on when the primary is blocked, each its own copy block, with source links (not exhaustive).

Every block has a Copy button.

## Tools list

Editable live: add/rename/remove/OS-tag rows, or Reset to defaults. Default Windows set (GodPotato, SweetPotato,
mimikatz, winPEAS, nc, chisel, ligolo agent, SharpHound, Rubeus, Certify, PrintSpoofer, PsExec64, plink, accesschk,
PowerView) and Linux set (nc, chisel, ligolo agent, linpeas, socat, pspy, shell-upgrade). A tool only appears for the
matching target OS.

## Multi-host labelling

A **Foothold label** (auto from the IP if blank) names the session in the browser **tab title** and a **banner** on the output, shown per host so multiple footholds stay unambiguous. **Copy all** grabs the whole generated set for that host in one go.

## Notes

- The receiver for HTTP uploads must accept `PUT` — `python -m http.server` doesn't on its own; use SMB or a tiny PUT
  server. SMB: `impacket-smbserver share . -smb2support`.
- Paths use `\` for Windows and `/` for Linux; blank working dir = current dir.

## Hosting

GitHub Pages from `main` / root. License: MIT (see [LICENSE](LICENSE)).
