# iMac18,3 (27-inch Retina 5K, 2017) Audio Setup

On the **iMac18,3**, the Cirrus Logic CS8409/CS42L83 codec may initialize with a generic subsystem ID (`0x10138409`) instead of Apple's `0x106b1000`, leaving internal speakers silent or lacking hardware mixer controls.

## 1. Install the HDA Firmware Patch

Copy the firmware file to `/usr/lib/firmware/` and instruct `snd_hda_intel` to load it at boot:

```bash
sudo cp firmware/hda-imac183.fw /usr/lib/firmware/hda-imac183.fw
echo "options snd_hda_intel patch=hda-imac183.fw" | sudo tee /etc/modprobe.d/cs8409-patch.conf
```

## 2. Build and Install the Kernel Module

Run the standard DKMS installation script:

```bash
sudo ./install.cirrus.driver.sh
```

Reboot the machine so the new firmware and kernel module are loaded together.

## 3. Optional: Prevent Amplifier Sleep Clicks (PipeWire / WirePlumber)

If your distribution suspends idle audio sinks and causes brief pops when resuming playback, disable suspend timeout for the Intel HDA node:

```bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
cat << 'CONF' > ~/.config/wireplumber/wireplumber.conf.d/51-disable-suspend.conf
monitor.alsa.rules = [
  {
    matches = [
      {
        node.name = "~alsa_output.pci-0000_00_1f.3.*"
      }
    ]
    actions = {
      update-props = {
        session.suspend-timeout-seconds = 0
      }
    }
  }
]
CONF
systemctl --user restart wireplumber
```
