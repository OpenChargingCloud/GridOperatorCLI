# Installing GridOperatorCLI as a systemd service

Step by step, from a clone to a grid operator that systemd starts at boot, restarts after a crash and stops
cleanly - and, if you like, with its ports held by systemd. What the node does under systemd - no prompt, `Type=notify`, the journal, its files in the state
directory - is [WWCP_Node's](https://github.com/OpenChargingCloud/WWCP_Node#running-under-systemd); this page is
what the grid operator adds to it.

Below, the service is called `gridoperatorcli`: the unit `/etc/systemd/system/gridoperatorcli.service`, the
program in `/opt/gridoperatorcli`, its state in `/var/lib/gridoperatorcli`, its log files in
`/var/log/gridoperatorcli`. `--systemd-unit` takes these names from the program's.


## 1. What you need

- **On the machine that builds it**: the .NET 11 SDK, git, and Node.js with npm - the web interface is built by
  npm and embedded into the program.
- **On the machine that runs it**: Linux with systemd, and nothing else; the build below is self-contained and
  brings its own .NET runtime.
- **Your SSH key**: the public half of the key you will administer it with. Under systemd there is no prompt at
  the console; the command line is served over SSH alone.


## 2. Build it

```bash
git clone --recurse-submodules https://github.com/OpenChargingCloud/GridOperatorCLI.git
cd GridOperatorCLI
dotnet publish GridOperatorCLI --configuration Release --runtime linux-x64 --self-contained --output publish
```

For an ARM machine, `--runtime linux-arm64`. Then put it where the unit looks for it:

```bash
sudo install -d /opt/gridoperatorcli
sudo cp -r publish/. /opt/gridoperatorcli/
sudo chmod +x /opt/gridoperatorcli/cloud.charging.open.GridOperator
```

Built on Windows and copied over, the program has lost its executable bit on the way: the `chmod` gives it back.


## 3. Your SSH key

```bash
sudo install -d /etc/gridoperatorcli
sudo cp ~/.ssh/id_ed25519.pub /etc/gridoperatorcli/you.pub
```

With `--authorize-ssh-key` below, `root` signs in with this key, and no key is made up whose private half would
have to be fetched from the state directory.


## 4. Say who the grid operator is - before its first start

At its first start the grid operator makes its signing key and its identity key and takes its identity from the
`gridOperator` section of `configuration.json`. Without one it names itself after its identity key, `DE*` and
three letters of it, and keeps that name. So the file has to be there before the first start.

The unit runs the grid operator as a user systemd makes for it (`DynamicUser=yes`), and for such a service the
state directory lives below `/var/lib/private`; `/var/lib/gridoperatorcli` is a link to it, made at the first
start. Put the file there:

```bash
sudo install -d -m 0700 /var/lib/private
sudo install -d -m 0700 /var/lib/private/gridoperatorcli
sudo tee /var/lib/private/gridoperatorcli/configuration.json > /dev/null <<'EOF'
{
  "gridOperator":   { "@id": "DE*SWJ", "name": "Netze Beispielstadt" },
  "roamingNetwork": { "url": "http://127.0.0.1:2356/poi/RNs/QA" }
}
EOF
```

At the start systemd hands the directory and everything in it over to the service's user.


## 5. Write the unit

```bash
/opt/gridoperatorcli/cloud.charging.open.GridOperator --systemd-unit --any --authorize-ssh-key root=/etc/gridoperatorcli/you.pub | sudo tee /etc/systemd/system/gridoperatorcli.service
```

`--systemd-unit` writes the unit instead of starting the grid operator, and the unit starts it with the rest of
the command line - here `--any`, so that the local controllers reach its OpenADR 3 VTN beyond the loopback, and
the key. Every other switch of `--help` may go there as well, e.g. `--port <number>`; a port below 1024 gives the
unit the one capability it needs to bind it.

The unit starts it as `Type=notify`, restarts a crash after five seconds, and does not restart exit codes 1 and 2:
a configuration or a command line it refused, or a port somebody else holds - starting again changes none of them.
It runs behind `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes` and more, with no
capability at all. To have systemd watch it, uncomment `WatchdogSec=30s` in the unit.


## 6. Or let systemd hold the ports

Optional, and better: systemd binds the ports, and hands the sockets over when it starts the grid operator (socket
activation). `--systemd-socket` writes that unit - with the same switches as in step 5:

```bash
/opt/gridoperatorcli/cloud.charging.open.GridOperator --systemd-socket --any --authorize-ssh-key root=/etc/gridoperatorcli/you.pub | sudo tee /etc/systemd/system/gridoperatorcli.socket
```

It holds the web interface, 2358, and SSH, 22358 - on every address with `--any`, on 127.0.0.1 without it - and
names the WebSocket port of OpenADR, 2363, in a line that is commented out: that port is switched off unless
`configuration.json` switches it on (`"webSocketServer": { "enabled": true }`). Where it does, take the line in:

```bash
sudo sed -i 's/^#ListenStream=2363/ListenStream=2363/' /etc/systemd/system/gridoperatorcli.socket
```

The grid operator takes each socket by its port, and the journal says which it took (`The web interface accepts
on the socket systemd handed over: ...`); a socket no listener takes is warned of. A port that
`configuration.json` or a switch sets otherwise needs its own `ListenStream=` line. The ports stay bound while the
grid operator restarts or is updated: a local controller or a browser that connects meanwhile waits rather than
being refused, and the first one starts it where it is not running.


## 7. Start it

With the socket unit:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gridoperatorcli.socket gridoperatorcli.service
```

Without it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gridoperatorcli.service
```

Then:

```bash
systemctl status gridoperatorcli
journalctl -u gridoperatorcli -f
```

`systemctl status` shows `active (running)` once the grid operator listens, not before. Its banner in the journal
says who it is - its `@id`, "made now" at the first start - and where its web interface, its OpenADR 3 VTN and
its SSH server are. Then sign in:

```bash
ssh -p 22358 root@127.0.0.1
```

From there, as at the prompt: `gridOperator`, `gridConnectionPoints`, `localControllers`, `limits`, `publish`.

`root` gets a password at the first start as well - for the web interface, and for SSH where no key was brought -,
kept out of the journal in `/var/lib/gridoperatorcli/first-start.txt` (0600): read it once, then delete it.

```bash
sudo cat /var/lib/gridoperatorcli/first-start.txt
sudo rm /var/lib/gridoperatorcli/first-start.txt
```


## 8. HTTPS

`--any` puts the sign-in on the network - the password, the API keys, the session cookie and the client secrets of
the local controllers. Either a proxy in front of it speaks HTTPS and is named as trusted, or the grid operator
speaks it itself; both are said in the `web` section of `configuration.json`, as the [README](../README.md) shows.

Behind nginx on the same machine:

```json
"web": { "trustedProxies": [ "127.0.0.1", "::1" ] }
```

Where it speaks HTTPS itself, mind that it runs as a user of its own: certbot's private keys below
`/etc/letsencrypt` are readable by root alone. Import the identity into its certificate store instead
(`--import-certificate tlsServerIdentity=<file>`, `"certificate": "store"`), or put the proxy in front.


## 9. Keep a copy

```bash
sudo tar -czf gridoperatorcli-state.tar.gz -C /var/lib/private gridoperatorcli
```

Above all `gridOperator/`: the grid operator's private keys. Without them it can no longer sign as itself, and a
new pair is a new grid operator for everybody it published itself to. Keep the copy where nobody else can read it.
`openADR/` holds the local controllers that may sign in and the limits sent to them.


## 10. Update it

```bash
git pull
git submodule update --init --recursive
dotnet publish GridOperatorCLI --configuration Release --runtime linux-x64 --self-contained --output publish
sudo systemctl stop gridoperatorcli
sudo rm -rf /opt/gridoperatorcli
sudo install -d /opt/gridoperatorcli
sudo cp -r publish/. /opt/gridoperatorcli/
sudo chmod +x /opt/gridoperatorcli/cloud.charging.open.GridOperator
sudo systemctl start gridoperatorcli
```

Everything it keeps stays in the state directory; with the socket unit its ports stay bound meanwhile. Write the
units anew (steps 5 and 6) after an update only where its command line changes, or where a newer node writes
different units; then `sudo systemctl daemon-reload` before the start.

Some of what it reads it reads again without a restart:

```bash
sudo systemctl reload gridoperatorcli
```

The log file is opened anew (for logrotate), the certificate store is read again and every port shows the
certificate it is to show now - after `--import-certificate`, say -, and the connections of the local controllers
are read again. Not `configuration.json`: its ports and addresses are held by the sockets that listen, so a change
there wants `sudo systemctl restart gridoperatorcli`. The journal says what was read again, and what could not be.


## 11. Remove it

```bash
sudo systemctl disable --now gridoperatorcli.service gridoperatorcli.socket
sudo rm -f /etc/systemd/system/gridoperatorcli.service /etc/systemd/system/gridoperatorcli.socket
sudo systemctl daemon-reload
sudo rm -rf /opt/gridoperatorcli
```

This leaves its state, its keys among it, in `/var/lib/private/gridoperatorcli` and its log files in
`/var/log/private/gridoperatorcli`; remove those only once you have a copy you will not need.
