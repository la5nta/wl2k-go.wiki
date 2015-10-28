# Building from source
These are the instructions to set up the build environment, build and install cmd/wl2k (the client application) on various platforms.

#### Ubuntu Desktop (14.04.2 LTS) or Debian Jessie

##### Interactive install script
```bash
# Run this command _after_ you have reviewed the script url
bash <(wget -qO - "http://bit.ly/1LWVFrd")
```
##### Manual instructions

```bash
# Install Go and tools for fetching package sources
sudo apt-get install -y golang git subversion make patch

# Setup GOPATH
mkdir ~/go
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc

# Install external dependencies
sudo apt-get install -y libhamlib-dev libax25-dev

# Fetch source (and dependencies)
go get -v -d github.com/la5nta/wl2k-go/cmd/wl2k

# Fetch and patch LZHUF
cd $GOPATH/src/github.com/la5nta/wl2k-go/lzhuf; make; cd -

# OPTIONAL: Run the tests
go test github.com/la5nta/wl2k-go/...

# Build and install cmd/wl2k
go install -v -tags "libax25 libhamlib" github.com/la5nta/wl2k-go/cmd/wl2k
```

#### Debian Wheezy
Wheezy only provides Go 1.0 (which is too old), so you will have to install Go from upstream.

```bash
# Install tools for fetching package sources
sudo apt-get install -y git subversion make patch wget

# Download the latest Go binary release for Linux from https://golang.org/dl
# ie:
wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz

# Install it
sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz

# Update your PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# Verify the installation
go version

# Setup GOPATH
mkdir ~/go
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc

# Install external dependencies
sudo apt-get install -y libhamlib-dev libax25-dev

# Fetch source (and dependencies)
go get -v -d github.com/la5nta/wl2k-go/cmd/wl2k

# Fetch and patch LZHUF
cd $GOPATH/src/github.com/la5nta/wl2k-go/lzhuf; make; cd -

# OPTIONAL: Run the tests
go test github.com/la5nta/wl2k-go/...

# Build and install cmd/wl2k
go install -v -tags "libax25 libhamlib" github.com/la5nta/wl2k-go/cmd/wl2k
```

#### OS X Yosemite (10.10)

##### Preparations
- Install Xcode from App Store (include commandline tools, git, subversion if prompt)
- Install macports from http://macports.org/
- Install Go from http://golang.org/dl/ (the darwin build)

##### Fire up Terminal...
```bash
# Install hamlib
sudo port -v selfupdate
sudo port install hamlib

# Setup Go environment
mkdir ~/go
echo 'export GOPATH="$HOME/go"' >> ~/.profile
echo 'export PATH="$GOPATH/bin:$PATH"' >> ~/.profile
echo 'export CGO_CPPFLAGS="-I/opt/local/include"' >> ~/.profile
echo 'export CGO_LDFLAGS="-L/opt/local/lib"' >> ~/.profile
source ~/.profile

# Fetch source (and dependencies)
go get -v -d github.com/la5nta/wl2k-go/cmd/wl2k

# Fetch and patch LZHUF
cd $GOPATH/src/github.com/la5nta/wl2k-go/lzhuf; make; cd -

# OPTIONAL: Run the tests
go test github.com/la5nta/wl2k-go/...

# Build and install cmd/wl2k
go install -v -tags libhamlib github.com/la5nta/wl2k-go/cmd/wl2k
```

#### Windows

You'll need a bash environment with git, go, gcc, make and patch available. This is how I did it:

##### Preparations
- Install mingw (http://www.mingw.org/download/installer). (Include msys-base, mingw32-base and msys-make)
- Install Go (Follow [this tutorial](http://www.wadewegner.com/2014/12/easy-go-programming-setup-for-windows/) - you don't need Mercurial but git is required)

##### Open git bash
```bash
# Setup PATH to include MinGW (including msys)
export PATH="$PATH:/c/MinGW/bin:/c/MinGW/msys/1.0/bin"

# Fetch source (and dependencies)
go get -v -d github.com/la5nta/wl2k-go/cmd/wl2k

# Fetch and patch LZHUF
cd $GOPATH/src/github.com/la5nta/wl2k-go/lzhuf; make; cd -

# OPTIONAL: Run the tests
go test github.com/la5nta/wl2k-go/...

# Build and install cmd/wl2k
go install -v github.com/la5nta/wl2k-go/cmd/wl2k
```

Your newly compiled binary is installed to %GOPATH%/bin/wl2k.

# Quick start

See [https://github.com/LA5NTA/wl2k-go/wiki/Getting-started-with-cmd-wl2k](Getting started with cmd/wl2k) for more a more detailed guide.

```bash
# Initial run to generate configuration file and mailbox directory
wl2k

# Edit configuration file. Set at least mycall and locator.
nano ~/.wl2k/config.json

# List all commands
wl2k help

# Run your first email exchange
wl2k connect telnet

# Run interactive mode
wl2k interactive # HINT: type 'help'.

# Start the http server (on port 8080)
wl2k http # Go to http://localhost:8080/ in your browser.
```

## Example configuration file

See http://godoc.org/github.com/LA5NTA/wl2k-go/cmd/wl2k/cfg for detailed documentation.

```json
{
  "mycall": "LA5NTA",
  "secure_login_password": "my_not_so_secret_password",
  "auxiliary_addresses": ["LE1OF"],
  "locator": "JP20qe",
  "connect_aliases": {
    "offgrid": ["ax25:LA1B-10", "winmor:LA1B@5310", "winmor:LA3F@5350", "winmor:LA1J@5352"]
  },
  "hamlib_rigs": {
    "ft897": {
      "network": "tcp",
      "address": "localhost:4532"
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
  "serial-tnc": {
    "path": "/dev/ttyUSB0",
    "baudrate": 9600,
    "type": "Kenwood"
  },
  "winmor": {
    "addr": "la5nta.local.mesh:8500",
    "inbound_bandwidth": 500,
    "rig": "ft897",
    "ptt_ctrl": false
  },
  "ardop": {
    "addr": "localhost:8515",
    "arq_bandwidth": {"Forced":false, "Max":500},
    "beacon_interval": 0,
    "cwid_enabled": true,
    "rig": "ft897",
    "ptt_ctrl": false
  },
  "telnet": {
    "listen_addr": ":8774",
    "password": ""
  },
  "schedule": {
    "*/30 * * * *": "connect offgrid"
  }
}
```