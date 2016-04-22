## How to install Wrangler

#### Step# 1 : Installation
1. Go to [Wrangler repository on GitHub.] (https://github.com/RefactoringTools/wrangler)
2. Download it as Zip on your local machine.
3. Extract it. Let's assume that it is extracted in a directory named _wrangler-master_ in your home directory.
4. Follow as stated below.

```bash
# Change directory to the extracted folder
$ git cd ~/wrangler-master
# Configure
$ ./configure
# Make
$ make
# Install
$ sudo make install
# Once, wrangler is successfully installed, 
# notice the elisp installation path in the install log on the shell.
####* Installing Emacs Lisp Library
####install -m 775 -d /usr/local/lib/erlang/lib/wrangler-1.2.0/elisp
```

#### Step#2 Configuration
Once, you know the path of the elisp file add following lines in .emacs
```emacs
 ;; mention elisp for wrangler
(add-to-list 'load-path
          "/usr/local/lib/erlang/lib/wrangler-1.2.0/elisp")
	(require 'wrangler)
```

> Side Note : Before we proceed to further configuration, required for Wrangler, let's note that Wrangler, basically is an Erlang application, which you can start from an Erlang Shell as follows.

```erlang
%% Change directory where Wrangler application is installed.
1>cd("/usr/local/lib/erlang/lib/wrangler-1.2.0/ebin").
/usr/local/lib/erlang/lib/wrangler-1.2.0/ebin
ok
2>application:start(wrangler).
ok
3>application:stop(wrangler).
ok
```
To start Wrangler, from Emacs, the command is - Cc Cr. From a very high level view, what happens behind the scene, when we press Cc Cr in Emacs, is - after some initial setups, Erlang Shell is started, which in turn starts Wrangler application. But here is a little catch, in order to start Wrangler, the Erlang Shell requires to know the location of the compiled Wrangler application, which one can configure with the help of a .erlang file. 

> Side Note : The .erlang file, generally lives in the home directory of the user. It a collection of valid Erlang expressions and is used for environment setup, before the Erlang Shell/Application starts. Its sort of a .emacs file, but for Erlang.

```bash
# Create .erlang file in your home direcotry
$ emacs ~/.erlang
# Enter following Erlang Expression, which points to the path,
# where Wrangler application can be found.
code:add_path("/usr/local/lib/erlang/lib/wrangler-1.2.0/ebin").
# Save file.
```
Next, Wrangler requires an .erlang.cookie file in your $HOME directory, please create one if it does not exist. An easy way of doing this is to start Erlang once in distributed mode: e.g., `erl -sname foo. 

#### Step#3 : Start Wrangler in Emacs
1. Open Erlang source code in emacs.
2. Press Cc Cr, in order to start Wrangler. (Wrangler application will be started.)
3. If Wrangler menu does not get added in the main menu bar of Emacs, execute following command : Mx wrangler-menu-init

#### Step#4 : Customization
Before you start refactoring, you are required to customize Wrangler, in order to configure paths to the source directory. This you can do as follows.
    * Open Wrangler menu   
    * Select Customize Wrangler menu item
    * Configure Wrangler Search paths, by inserting paths to your source directories.
