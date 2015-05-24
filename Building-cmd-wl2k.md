# Building cmd/wl2k from source

## Ubuntu Desktop (14.04.2 LTS)

These are the instructions to set up the build environment, build and install
cmd/wl2k.

It should be very (if not identical) on Debian Jessie.

Fire up a local terminal...

#### Install Go 1.4 (and tools for fetching packages)
```bash
sudo apt-get install -y golang git mercurial subversion
```

#### Setup GOPATH
```bash
mkdir ~/go
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc
```

#### Install external dependencies
```bash
sudo apt-get install libhamlib-dev libax25-dev libreadline-dev
```

#### Fetch source (and dependencies)
```bash
go get -d github.com/la5nta/wl2k-go/cmd/wl2k
```

#### Fetch and patch LZHUF
```bash
cd $GOPATH/src/github.com/la5nta/wl2k-go/lzhuf; make; cd -
```

#### OPTIONAL: Run the tests
```bash
go test github.com/la5nta/wl2k-go/...
```

#### Build and install cmd/wl2k
```bash
go install -v -tags libax25 github.com/la5nta/wl2k-go/cmd/wl2k
```

#### Initial run (to generate configuration file and mailbox directory)
```bash
wl2k
```

#### Edit configuration file. Set at least mycall and locator.
```bash
gedit ~/.wl2k/config.json
```

Mine looks like this:
```json
{
  "mycall": "LA5NTA",
  "auxiliary_addresses": ["LE1OF"],
  "locator": "JP20qe",
  "connect_defaults": ["ax25:LA1B-10", "winmor:LA3F@5350", "telnet"],
  "listen": ["telnet", "ax25", "winmor"],
  "hamlib_rigs": {
    "ft897": {
      "rig_model": 123,
      "tty_path": "/dev/rfcomm0",
      "baudrate": 4800
    }
  },
  "ax25": {
    "port": "tmd710",
    "beacon": {
      "every": 3600,
      "message": "Winlink P2P",
      "destination": "IDENT"
    }
  },
  "winmor": {
    "addr": "localhost:8500",
    "inbound_bandwidth": 500,
    "rig": "ft897",
    "ptt_ctrl": false
  },
  "telnet": {
    "listen_addr": ":8774",
    "password": ""
  },
  "schedule": {
    "*/30 * * * *": "connect ax25:LA1B-10"
  }
}
```

#### Run your first email exchange using "telnet" as the connection method
```bash
wl2k -connect telnet
```
