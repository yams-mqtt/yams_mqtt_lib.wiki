### [EDTS] (https://github.com/tjarvstrand/edts) : The Erlang Development Tool Suite

Installation of EDTS is straight forward. To note, I am using GNU Emacs 24.5.1. 

* Make sure [MELPA package repository] (https://melpa.org/) is available on your EMACS. Once available, we are going to install EDTS from the package repository. Adding package-repositories and installing packages is explained [here, in this youtube video on .emacs.]  (https://www.youtube.com/watch?v=Cf6tRBPbWKs) Please ensure, you add repository and install EDTS package as stated in the video.
* Once, EDTS is installed, add following lines in your .emacs file, so that EDTS is available on start-up.
```emacs
;; .emacs file
(add-hook 'after-init-hook 'my-after-init-hook)
(defun my-after-init-hook ()
  (require 'efts-start))
```
* Don't add .edts file in your source directory, to configure your projects, as stated [here.] (https://github.com/tjarvstrand/edts) We will work with default settings for now.
* Now, restart emacs and open an Erlang file. If everything goes fine and EDTS - you hit your good luck. I was not that lucky. For me, on start up EDTS would not start, for some reasons stated [here, in issue#145 of EDTS.] (https://github.com/tjarvstrand/edts/issues/145). As stated in the very first comment, this issue can be solved with following commands executed in shell.
```bash
# Shell
# Change directory
$ cd ~/.emacs.d/elpa/edts-<version>/
# Execute make command
$ make
```
* Now, restart emacs and open an Erlang file. For me, it worked as expected. EDTS started successfully and I was able to see, pleasing, auto-suggest and auto-complete features of EDTS.