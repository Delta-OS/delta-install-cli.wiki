Welcome to the delta-install-cli wiki!
This wiki is going to teach you the good way to use our install tool to install Delta OS GNU/Linux correctly or your custom of Delta OS with your choices !

So, primarily, `delta-install` is based on a JSON configuration file that you are fully permitted to custom as you want.
This is a config.json file template to use `delta-install`:
`{
  "device": "desktop",
  "arch": "amd64",
  "packages": ["git","neofetch"],
  "sources": "/etc/apt/sources.list",
  "hostname": "deltaos",
  "osrel": "/etc/os-release"
}
`
Let's explain the config file.
Device entry of the JSON file is written to know what is your device. It will be more useful in the next releases but for now, just learn that there are three possible values of this entry: `desktop`, `server` and `pi` (pi is used to install Delta OS GNU/Linux on a Raspberry-Pi). This entry determines what is the type of your machine and in what way you are going to use it. `desktop` is prefered for daily use, `server` for a server use or eventually a minimal installation.

Arch entry is the architecture of your machine. Actually, there are two different values for this entry: `amd64` for x86_64 CPUs and `arm64` for ARM64 CPUs like the Pi 4 CPU.