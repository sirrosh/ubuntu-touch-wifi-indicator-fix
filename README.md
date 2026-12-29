# Ubuntu Touch Wi-Fi indicator workaround

Fixes the persistent cog/gear icon that replaces the Wi-Fi signal indicator after waking a Lenovo Tab M10 HD (TB-X306F, `amar_row_wifi`) running Ubuntu Touch 24.04 with Lomiri.

## Problem

After the first sleep/wake event, Wi-Fi reconnects and works normally, but the network indicator shows a cog instead of signal strength. The cog persists indefinitely until the indicator is restarted.

Observed behavior:

- Ordinary manual Wi-Fi disconnect/reconnect does not reproduce the bug.
- Keeping the Wi-Fi Direct interface `p2p-dev-wlan0` unmanaged did not prevent the cog.
- Restarting only `lomiri-indicator-network.service` immediately restored the icon.
- An automatic restart after Wi-Fi reconnection, with a five-second delay, prevented the cog from appearing in the owner's test.

The evidence suggests a Lomiri indicator state-handling problem during the network sleep/wake sequence, not a loss of connectivity. The exact upstream cause is unconfirmed.

## Quick manual workaround

Run this as the normal logged-in user (`phablet`), not with sudo:

```sh
systemctl --user restart lomiri-indicator-network.service
```

If this restores the Wi-Fi icon, the automated workaround below may help.

## Automatic workaround

The included NetworkManager dispatcher script reacts to the `wlan0 up` event, waits five seconds, and restarts the Lomiri indicator in the phablet user's systemd session. It does not restart NetworkManager, alter Wi-Fi power settings, or disable Wi-Fi Direct.

From a local copy of this repository, run on the tablet:

```sh
sudo install -o root -g root -m 755 \
  90-restart-lomiri-network-indicator \
  /etc/NetworkManager/dispatcher.d/90-restart-lomiri-network-indicator
```

If the destination is read-only, stop and consult the procedure for your specific Ubuntu Touch installation before changing the root filesystem. Back up any existing file at that path before replacing it. The script assumes the Wi-Fi interface is named `wlan0`, the logged-in user is `phablet`, and the Lomiri network indicator is managed by the above user service.

No NetworkManager restart or reboot is required to install the hook.

## Verify

Simulate a dispatcher event without disconnecting Wi-Fi:

```sh
sudo /etc/NetworkManager/dispatcher.d/90-restart-lomiri-network-indicator wlan0 up
echo "Dispatcher exit status: $?"
systemctl --user status lomiri-indicator-network.service --no-pager
journalctl -t lomiri-network-fix -n 10 --no-pager
```

Close and reopen the smart cover, allow Wi-Fi to reconnect, then check whether the correct Wi-Fi icon appears. Inspect the same logs.

For a `wlan0 up` event, look for the latest entry tagged `lomiri-network-fix`:

- `Restarted network indicator after wlan0 connection` appears only when the restart command returns zero. Check the icon separately to confirm that Lomiri displays the signal strength.
- If the delay, user lookup, or restart fails, the script logs the failed step and its exit status at error priority. It returns that same nonzero status to NetworkManager.

Other events exit silently with status zero.

## Remove

```sh
sudo rm /etc/NetworkManager/dispatcher.d/90-restart-lomiri-network-indicator
```

## Limitations

- This is a tested workaround, not a patch to Lomiri's source code.
- It runs on ordinary Wi-Fi reconnections as well as wake-related reconnections.
- It does not fix or establish successful hardware suspend.
- OTA updates and rollbacks may replace the root filesystem and remove the dispatcher script. Check whether it still exists and reinstall if needed.
- Other devices or Ubuntu Touch releases have not been tested.

The event filter, five-second delay, and restart command are unchanged from the version tested on the tablet.
