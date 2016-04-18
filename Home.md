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
# emacs
#Enter followng line in the file and then save it.
set -gx PATH $HOME/.cache/rebar3/bin $PATH
# Save file
Cc + Cs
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
#### Pushing new repository to **github**
> **TODO** Write about adopted git workflow. This [Link] (https://git-scm.com/book/en/v1/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow) will be a good starting point, as I am following almost same workflow.

First, go to your **github** account and create a new repository. I have named it **yams_mqtt_lib**. Once created, follow steps mentioned below. change to the main directory of the **git** repository on your local machine, and 
```bash
# Shell
# Change directory to where your git repository is located.
$ cd yams_mqtt_lib 
# add untracked changes
$ git add .
# commit changes
$ git commit -m  "Created yams_mqtt_lib as a core lib to implement MQTT 3.1.1 specs."
# add new remote named origin located at the specified URL
$ git remote add origin https://github.com/KuldeepSinh/yams_mqtt_lib.git
# push your changes to remote (origin) from your local branch (master)
$ git push -u origin master
```

### [Travis CI] (https://travis-ci.org/) - How to set it with the GitHub!
1. Select Repository
2. Go to Settings
3. Select Workhook and Services
4. Select TravisCI and follow the instructions.
    - As part of the instruction, I was required to create a user and provide OAuth 
    - Also, I was required to create a file named .travisci.yaml, in the root folder of the project.
5. Ultimately, an [account page] (https://travis-ci.org/profile/yams-mqtt) is created.
6. Follow [Embedding Status Images] (https://docs.travis-ci.com/user/status-images/) to embed TravisCI status image on your README.md of the project.

### (Buzzwords) To be stuffed in the Dev Env...
1. Dialyzer
2. Typer
3. EUnit - Erlang Unit Testing
4. Proper/Quick Check/Triq - for property based testing
5. Tidier - for code refactoring (code compaction)
6. Wrangler - for code refactoring
7. Erlang Doc - for documentation
8. EDTS - Erlang Development Tool Suite on emacs)
9. Elvis - Erlang Style Reviewer
10. Percept2 - Erlang Profiler
11. Tsung/MZBench - load testing tool
12. Cover

## (Again, some buzzy) Frameworks/Libraries, I intend to use
1. Ranch - Acceptor pool
2. Cowboy/WebMachine - HTTP/REST interface
3. Riak Core - framework for developing distributed applications
4. Riak Pipe - framework for Erlang process composition in parallel (kind of UNIX pipes) (built on top of Riak Core)
5. Riak PG/GProc/Syn - Erlang process registry
6. Plumtree - Epidemic Broadcast Trees
7. Fuse/Circuit Breaker - circuit breaker
8. Fuse LB - simple load balancer 
9. JSX - Erlang JSON
10. Lager - for logging
