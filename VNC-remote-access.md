# VNC Remote Access

VNC allows you to view and control your Batocera CRT Script system from another computer on your local network. It is particularly useful when configuring EmulationStation, adjusting settings or working with the desktop from a PC monitor.

## 1. Start the VNC Server

By default, the Batocera CRT Script installs a VNC server that can be started from the terminal using the following command:

```bash
vnc
```

### Example

```text
[root@BATOCERA /userdata/system]# vnc
```

You can run this command locally or through an SSH session connected to your Batocera machine. For help accessing the terminal remotely, see [SSH/Xterm and Common Commands](https://wiki.batocera.org/access_the_batocera_via_ssh).

Make sure the server has started before opening your VNC viewer. If the command remains running in the terminal, leave that session open while using VNC.

## 2. Recommended VNC Clients

Install a VNC viewer on the computer from which you want to control Batocera. You do not need to install a second VNC server on that computer.

- [TigerVNC](https://github.com/TigerVNC/tigervnc/releases)
- [TightVNC](https://www.tightvnc.com/download.php)
- [UltraVNC](https://uvnc.com/downloads/ultravnc.html)
- [RealVNC Viewer](https://www.realvnc.com/en/connect/download/) (macOS)

The connection examples below use TigerVNC, TightVNC, and RealVNC Viewer on macOS.

## 3. Connect to Batocera

Both computers must be on the same local network, or on networks that can communicate with one another. Wired Ethernet and Wi-Fi can both be used.

### Connection Address

The default hostname of a Batocera installation is `batocera`. On networks that support local hostname discovery (mDNS), use:

```text
batocera.local:5900
```

This address works with the TigerVNC and TightVNC viewers shown below.

If you have changed the hostname of your Batocera machine, replace `batocera` with your own hostname. For example, if your hostname is `arcade`, use `arcade.local:5900`.

VNC normally uses TCP port **5900** for display **0**. Different viewers may use different address formats:

| Address | Meaning |
| --- | --- |
| `batocera.local` | Default VNC port (5900) |
| `batocera.local:0` | VNC display 0 |
| `batocera.local::5900` | Explicit TCP port 5900 in TigerVNC and TightVNC |
| `batocera.local:5900` | Working address format in the Windows viewers shown below |
| `192.168.1.100::5900` | Example using the local IP address and explicit port |

The double-colon notation is useful for viewers that distinguish a display number from a TCP port. If your viewer has separate host and port fields, enter `batocera.local` as the host and `5900` as the port.

The plain hostname `BATOCERA` may also work on some networks. If it does not resolve, use `batocera.local` or the actual IP address instead.

### TigerVNC

1. Open TigerVNC Viewer on your computer.
2. Enter `batocera.local:5900` in the **VNC server** field.
3. Click **Connect**.
4. If authentication is requested, use the credentials configured for your VNC server.

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TigerVNC_connect.JPG" width="452" alt="TigerVNC Viewer connection dialog using batocera.local:5900"/>

Once connected, the Batocera screen is displayed in the viewer window:

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Tiger_VNC.JPG" width="771" alt="TigerVNC connected to Batocera EmulationStation with the CRT Script"/>

### TightVNC

1. Open TightVNC Viewer on your computer.
2. Enter `batocera.local:5900` in the **Remote Host** field.
3. Click **Connect**.
4. If authentication is requested, use the credentials configured for your VNC server.

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TightVNC_Connect.JPG" width="428" alt="TightVNC Viewer connection dialog using batocera.local:5900"/>

Once connected, the Batocera screen is displayed in the viewer window:

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TightVNC.JPG" width="774" alt="TightVNC connected to Batocera EmulationStation with the CRT Script"/>

### RealVNC Viewer (Mac)

RealVNC Viewer is a free app for macOS. You do not need an account, you do not have to pay for it, and the app keeps working after any trial period ends.

1. Download RealVNC Viewer from [realvnc.com](https://www.realvnc.com/en/connect/download/) and open the installer.
2. Open RealVNC Viewer.
3. Type `batocera.local:5900` in the address bar at the top, then press **Enter**. If that does not connect, try `batocera.local::5900`.
4. If authentication is requested, use the credentials configured for your VNC server.

Once connected, the Batocera screen is displayed in the viewer window.

### Connecting Using the IP Address

If `batocera.local` does not work, find the actual IP address of your Batocera machine in EmulationStation:

**MAIN MENU > NETWORK SETTINGS > IP ADDRESS**

You can also check your router's connected devices list or run `ip addr` from the Batocera terminal and look for the IPv4 address of the active network interface.

For example, if Batocera has the IP address `192.168.1.100`, enter:

```text
192.168.1.100::5900
```

Replace this example IP address with the one assigned to your own machine. Using the IP address bypasses hostname resolution problems.

## 4. Troubleshooting Connection Problems

| Problem | What to check |
| --- | --- |
| `BATOCERA` cannot be found | Try `batocera.local`, or use the IP address directly. |
| `batocera.local` cannot be found | Check the hostname and whether mDNS is available on your network. Try the IP address. |
| Connection refused | Check that `vnc` has been started and is listening on the expected port. |
| Connection times out | Check the network connection, local firewall rules and whether guest Wi-Fi or client isolation prevents devices from communicating. |
| Viewer reports an invalid address | Try `batocera.local:0` or `batocera.local::5900`. |
| Authentication error | Check the server's configured authentication settings and viewer compatibility. Do not disable security simply to bypass an error. |

### Checking TCP Port 5900 from Windows

Open PowerShell on the computer running the VNC viewer and enter:

```powershell
Test-NetConnection batocera.local -Port 5900
```

If hostname resolution fails, repeat the test with Batocera's actual IP address, for example:

```powershell
Test-NetConnection 192.168.1.100 -Port 5900
```

`TcpTestSucceeded : True` means the TCP connection can be established. It does not guarantee that VNC authentication or the graphical session will work.

### Do I Need to Forward a Port on My Router?

**No. Router port forwarding is not required for VNC access within your local network.**

Use VNC on a trusted local network. Do not expose TCP port 5900 directly to the Internet. VNC authentication and encryption depend on the server and client configuration. For access from outside your network, use a properly secured VPN or SSH tunnel instead.

## 5. Using VNC-Scaled (1920x1080)

You can also use the `vnc-scaled` command for a 1920x1080 output when configuring from your desktop PC. This will provide more screen space for configuration tasks.

```bash
vnc-scaled
```

The `vnc-scaled` command should only be used when the desktop/window manager session is active (accessed by pressing **F1** in EmulationStation). Do not use it while EmulationStation or a game is active. Connect using the VNC viewer as described above, checking the server's reported port if it differs from the normal VNC port.

### Important CRT Safety Note

Do not assume that a 1920x1080 desktop mode is compatible with your CRT. Before using `vnc-scaled`, isolate the CRT from any potentially unsupported video timing, for example by disconnecting the video signal with the equipment safely powered off. Switching to another AV input or turning off the CRT may be useful, but should not be relied upon as universal hardware protection.

Before reconnecting the CRT, ensure that the original CRT-compatible display mode has been restored and that the output timing is within the display's supported range.

For further information, see [Warning: Unsupported Scan Rates & CRT Hardware Safety](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).

## Further Reading

- [Batocera network troubleshooting](https://wiki.batocera.org/network_issues)
- [TigerVNC Viewer documentation](https://github.com/TigerVNC/tigervnc/blob/master/vncviewer/vncviewer.man)
- [TightVNC Viewer documentation](https://www.tightvnc.com/vncviewer.1.php)
