## LLVM (3.5)
### OSX
```
brew tap homebrew/versions
brew install llvm35
```

### Ubuntu
```
deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.5 main
deb-src http://llvm.org/apt/precise/ llvm-toolchain-precise-3.5 main
deb http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu precise main

wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|sudo apt-key add -

sudo apt-get install clang-3.5 llvm-3.5 llvm-3.5-dev
```

# virtualenv

Setup virtualenvwrapper.
```shell
$ pip install virtualenvwrapper
...
$ export WORKON_HOME=~/.envs
$ mkdir -p $WORKON_HOME
$ source /usr/local/bin/virtualenvwrapper.sh
```

Also add the following to your shell startup file. (like .bashrc or .zshrc)
```shell
export WORKON_HOME=~/.envs
source /usr/local/bin/virtualenvwrapper.sh
```

# Install
```shell
$ git clone git@github.com:ucb-sejits/sejits_caffe.git
$ cd sejits_caffe
$ mkvirtualenv sejits_caffe
$ pip install nose
$ workon sejits_caffe  # have to do this to get nosetests in your path
$ export LLVM_CONFIG=llvm-config-3.5  # If your llvm-config for LLVM 3.5 has a special name
$ pip install -r requirements.txt
$ nosetests
.....
----------------------------------------------------------------------
Ran 5 tests in 14.763s

OK
```

To develop, remember to
```shell
$ workon sejits_caffe
```

when finished
```shell
$ deactivate
```