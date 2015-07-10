# Machine setup

1. New machine with Pivotal Dev Image
1. Upgrade MacOS
1. Upgrade brew packages
    1. Run `brew doctor` and fix any problems that might occur
    1. `brew update`
    1. `brew install caskroom/cask/brew-cask`

## Software

1. [Slack](http://www.slack.com) from AppStore (preferences -> open at login)
1. FlyCut from AppStore (preferences -> open at login)
1. [ShiftIt](https://github.com/fikovnik/ShiftIt) (preferences -> open at login)
1. [Divvy](http://mizage.com/divvy) (preferences -> open at login)
1. [tmate](http://tmate.io/)
1. [boot2docker](http://boot2docker.io)
1. [Source tree](https://www.sourcetreeapp.com/)
1. sublime
    1. `brew cask install sublime-text`
    1. Add [package manager](https://packagecontrol.io/installation)
    1. Install gosublime package [see install section](https://github.com/DisposaBoy/GoSublime)
1. luan-vim
    1. `git clone http://github.com/luan/vimfiles.git ~/.vim`
    1. `~/.vim/install`
1. IntelliJ
    1. Download [IntelliJ](https://www.jetbrains.com/idea/download/)
    1. Follow [instructions](https://github.com/cloudfoundry-incubator/garden-linux/wiki/IntelliJ-IDEA-Setup-for-Go) to setup an IntelliJ project

## Setting up git

1. `gem install git-duet`
1. Add `~/.git-authors`

        authors:
          aa: Alex Alpha; alpha
          bb: Barbara Beta; babete
        email:
          domain: pivotal.io
        email_addresses:
          bb: beta@otheremail.com

1. Add git aliases in `~/.bash_it/lib/custom.bash`:

        alias duet='git duet --global'
        solo='git solo --global'

1. Replace the git ci alias in `~/.gitconfig` file for `ci = duet-commit`

## Setting up golang

1. `brew install go`
1. `mkdir $HOME/go`
1. Update `~/.bash_it/lib/custom.bash` with the following:

        export GOPATH=$HOME/go
        export GOROOT=/usr/local/opt/go/libexec
        export PATH=$PATH:$GOPATH/bin
        export PATH=$PATH:$GOROOT/bin

## workto/goto tools

Add `goto` and `workto` by placing following into `~/.bash_it/lib/custom.bash`:

```
function goto {
  local p
  local f

  for p in `echo $GOPATH | tr ':' '\n'`; do
    f=`find ${p}/src -type d -not -path '*/.*' | grep "${1}" | awk '{ print length, $0 }' | sort -n | cut -d" " -f2- | head -n 1`
    if [ -n "$f" ]; then
      cd $f
      return
    fi
  done

  workto "$@"
}

function workto {
  local p
  local f

  f=`find ~/workspace -type d -not -path '*/.*' | grep "${1}" | awk '{ print length, $0 }' | sort -n | cut -d" " -f2- | head -n 1`
  if [ -n "$f" ]; then
    cd $f
    return
  fi
}
```

## direnv

1. Install direnv:

        git clone https://github.com/zimbatm/direnv
        cd direnv
        make install

1. Add `eval "$(direnv hook bash)"` to `~/.bash_it/lib/custom.bash`

# Concourse setup

1. `cd ~/workspace`
1. `git clone https://github.com/concourse/concourse`
1. Go to garden concourse & click on the concourse tab and select the latest build. Find the version of concourse that has been deployed e.g.: `concourse-0.34.0.tgz`.
1. `cd concourse && git co v0.34.0`
1. `git submodule update --init --recursive`
1. `direnv allow`
1. `cd src/github.com/concourse/fly`
1. `go build`
1. `cp fly ~/go/bin`

# Repositories

## Garden Linux Setup

1. `git clone https://github.com/cloudfoundry-incubator/garden-linux $GOPATH/src/github.com/cloudfoundry-incubator/garden-linux`
1. `go get github.com/tools/godep`
1. `cd $GOPATH/src/github.com/cloudfoundry-incubator/garden-linux`
1. `godep restore`
1. `go install github.com/onsi/ginkgo/ginkgo`
1. Run the unit tests by `goto garden-linux && ginkgo -r`
1. Run the set the ATC env var as described in the scripts/remote-fly

## Garden Linux Release

1. `cd ~/workspace && git clone https://github.com/cloudfoundry-incubator/garden-linux-release`
1. `cd garden-linux-release && git submodule update --init --recursive`
1. `sudo chown -R pivotal:staff /usr/local/Library/Taps`
1. `brew cask uninstall vagrant`
1. `brew uninstall phinze/cask/brew-cask`
1. `brew install caskroom/cask/brew-cask`
1. `brew cask install vagrant`
1. `gem install bosh_cli --no-ri --no-rdoc -v 1.2652.0`
1. `vagrant plugin install vagrant-bosh`
1. `vagrant up`
1. `brew cask install vagrant-manager`
1. Follow API exercise to show garden is running.