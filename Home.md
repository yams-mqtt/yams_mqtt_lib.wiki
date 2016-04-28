# Welcome to the **yams_mqtt_lib** wiki!
## How I've set my dev environment!
### [Fish] (https://fishshell.com/)
I like the fish shell. I have installed and made it my default shell as follows.
```bash
# Shell
# add repository and update
$ sudo apt-add-repository ppa:fish-shell/release-2
$ sudo apt-get update
# install fish
$ sudo apt-get install fish
# make fish as your default shell
$ chsh -s /usr/bin/fish
# Note: Logout and re-login in order to get the effect of changed default shell.
```
### [Rebar3] (http://www.rebar3.org)
[Documentation] (http://www.rebar3.org/docs/getting-started) on rebar3, shows how to install rebar3. 

```bash
# Shell
$ git clone https://github.com/rebar/rebar3.git
$ cd rebar3
$ ./bootstrap
$ ./rebar3 local install
===> Extracting rebar3 libs to $HOME/.cache/rebar3/lib...
===> Writing rebar3 run script $HOME/.cache/rebar3/bin/rebar3...
===> Add to $PATH for use: export PATH=$HOME/.cache/rebar3/bin:$PATH
```

Once, installed as mentioned in the blog, path to the *rebar3* binary is required to be exported in the $PATH variable. This would be tricky on [Fish Shell] (https://fishshell.com/docs/current/tutorial.html). It can be set as mentioned [here] (https://fishshell.com/docs/current/tutorial.html#tut_path). Following the tutorial, I have configured it on my machine, with following commands.

```bash
# Shell
# Open file named config.fish with following command
$ cd ~/.config/fish
$ emacs config.fish
```

```emacs
  ;;emacs
  ;;Enter followng line in the file and then save it.
  set -gx PATH $HOME/.cache/rebar3/bin $PATH
  ;;Save file
  Cc + Cs
```
```bash
# restart terminal.
```

#### Creating a new application library with **rebar3**, and push it on **github**

```bash
# Shell
# Create new application library
$ rebar3 new lib yams_mqtt_lib
# Change to the project directory
$ cd yams_mqtt_lib
# Create/Initialize git repository
$ git init
```
#### My Git Workflow
Please refer [this page] (https://github.com/yams-mqtt/yams_mqtt_lib/wiki/My-Git-Workflow), which shows how I have setup my git workflow.

### [Travis CI] (https://travis-ci.org/) - How to set it with the GitHub!
1. Select Repository
1. Go to Settings
1. Select Workhook and Services
1. Select TravisCI and follow the instructions.
    - As part of the instruction, I was required to create a user and provide OAuth 
    - Also, I was required to create a file named .travisci.yaml, in the root folder of the project.
1. Ultimately, an [account page] (https://travis-ci.org/profile/yams-mqtt) is created.
1. Follow [Embedding Status Images] (https://docs.travis-ci.com/user/status-images/) to embed TravisCI status image on your README.md of the project.
1. Following are the contents of .travis.yaml file. 

```yaml
language: erlang
notifications:
  email: yet.another.mqtt.server@gmail.com
otp_release:
  - 18.3
script:
  - rebar compile
  - rebar skip_deps=true eunit
  - dialyzer --build_plt --apps erts kernel stdlib mnesia
  - dialyzer -r src/ --src
```

### (Buzzwords) To be stuffed in the Dev Env...
1. Dialyzer
1. Typer
1. EUnit - Erlang Unit Testing
1. Proper/Quick Check/Triq - for property based testing
1. Wrangler - for code refactoring
1. Erlang Doc - for documentation
1. EDTS - Erlang Development Tool Suite on emacs)
1. Elvis - Erlang Style Reviewer
1. Percept2 - Erlang Profiler
1. Tsung/MZBench - load testing tool
1. Cover
1. [CutEr] (https://www.youtube.com/watch?v=XVOV0KQAf-8&utm_source=dlvr.it&utm_medium=twitter)
1. TravisCI

## (Again, some buzzy) Frameworks/Libraries, I intend to use
1. Ranch - Acceptor pool
1. Cowboy/WebMachine - HTTP/REST interface
1. Riak Core - framework for developing distributed applications
1. Riak Pipe - framework for Erlang process composition in parallel (kind of UNIX pipes) (built on top of Riak Core)
1. Riak PG/GProc/Syn - Erlang process registry
1. Plumtree - Epidemic Broadcast Trees
1. Fuse/Circuit Breaker - circuit breaker
1. Fuse LB - simple load balancer 
1. JSX - Erlang JSON
1. Lager - for logging
