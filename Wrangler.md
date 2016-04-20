## How to install Wrangler

1. Go to Wrangler repository on GitHub
2. Download it as Zip on your local machine.
3. Extract it. For example, it is extracted in a directory named _wrangler-master_ in your home directory.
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
'''
5. Once, you know the path of the elisp file add following lines in .emacs
```emacs
 ;; mention elisp for wrangler
(add-to-list 'load-path
          "/usr/local/lib/erlang/lib/wrangler-1.2.0/elisp")
	(require 'wrangler)
```