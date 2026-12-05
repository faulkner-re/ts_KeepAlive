# ts_KeepAlive

A Linux shell script that pings online Tailscale peers to help keep tunnels active.

## Install

Install and connect [Tailscale](https://tailscale.com/download/linux), then clone this repository:

```sh
git clone https://github.com/faulkner-re/ts_KeepAlive.git
cd ts_KeepAlive
```

The script requires `awk`, `date`, and these executable paths: `/usr/bin/tailscale`, `/bin/ping`, and `/usr/bin/logger`. If your system uses different paths, update the constants at the top of the script.

## Usage

Run a sweep manually:

```sh
sh ts_keepAlive.sh
```

The script discovers peers from `tailscale status` and sends four pings to each eligible peer, up to 64 peers. Results are printed and sent to syslog with the tag `ts_keepalive`. It exits with a nonzero status if a ping fails.

To run it every 15 minutes, open `crontab -e` and add the following line, replacing the path with the absolute path to your checkout:

```cron
*/15 * * * * /bin/sh /home/youruser/ts_KeepAlive/ts_keepAlive.sh
```

Run the cron job as a user that can access Tailscale. Cron may email the script's output to that user, depending on your system configuration.

## Community

Join the [Discord](https://discord.gg/ge6necsyxR).
