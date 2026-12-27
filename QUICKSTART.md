# Quick start: three practical workflows

## 1. Per-app routing
Import a compatible network exit you are authorized to use, test it, select one application and assign the exit. Enable routing and verify the connection. Stop routing before changing network mode; apply the mode and start again. Avoid running competing proxy tools simultaneously when troubleshooting. [Full guide](https://www.mohenet.com/solutions/windows-app-routing/).

## 2. Browser workspaces
Create a separate Chrome or Edge environment, select a route, launch and check the actual network exit. Workspaces do not guarantee anonymity or account isolation. Follow the applicable service rules. [Full guide](https://www.mohenet.com/solutions/browser-workspaces/).

## 3. Wi-Fi routing
Check router model and OpenWrt firmware compatibility first. Connect the compatible router, configure a separate SSID and its network exit in MOHE, then follow the app prompts to enable it. Connect a phone to the new network and verify the actual route. Keep your existing administration network and recovery method available. Never share router credentials. [Full guide](https://www.mohenet.com/solutions/openwrt-wifi-routing/).

## Verify the actual route before relying on it

Seeing a connected indicator is not enough to establish that the intended app uses the intended network route. Use a permitted endpoint you control or trust and establish the baseline before changing any rule.

| Check | What to compare |
|---|---|
| Selected Windows app | Test the same app before and after applying its route; verify that the observed network exit matches the intended connection. |
| Unselected app | Check a separate unselected application against the configured default rule. This catches unintended whole-PC routing. |
| Chrome and Edge workspace | Test each independently launched workspace, rather than assuming its profile label determines its network exit. |
| OpenWrt Wi-Fi | Connect a compatible device to the new SSID, check connectivity and its actual exit, and verify that the existing administration network remains reachable. |

If observed results disagree with your configuration, stop the test and review the rule and compatibility requirements. Results depend on Windows, application behavior, router firmware and the network connections you supply. These are verification steps, not claims that every application or router has been tested or that leaks are impossible.

Official reference: [MOHE network management](https://www.mohenet.com/) · [technical information](https://www.mohenet.com/technical/) · [troubleshooting](https://www.mohenet.com/help/) · [download and release information](https://www.mohenet.com/download-info/).
