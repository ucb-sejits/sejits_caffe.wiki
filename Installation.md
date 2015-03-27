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

## Non Python Dependencies
1. lmdb
2. protobuf

### OSX
```shell
brew install lmdb protobuf
```

## Setup
```shell
$ git clone git@github.com:ucb-sejits/sejits_caffe.git
$ cd sejits_caffe
$ mkvirtualenv sejits_caffe
$ pip install nose
$ workon sejits_caffe  # have to do this to get nosetests in your path
$ pip install -r requirements.txt
$ ./build_clBLAS.sh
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