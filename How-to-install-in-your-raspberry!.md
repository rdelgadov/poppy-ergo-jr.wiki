Welcome to the poppy-ergo-jr-gripper wiki!

The next tutorial is the necessary steps to install this package.

The first step is install opencv version >= 3.x.x with contrib modules, the current package in the conda repository is not working (for 4 differents ergo jr, 2 built in France and 2 in Chile), so you have to install from rpi channel of conda doing:

``` conda install -c rpi opencv ```

That install the last version of opencv with contrib modules, if it contains aruco module, it will be the correct.

After that, if it code is not merged in the main repository you will have to clone this repo in any place of the poppy memory. Then you have to go to `~/miniconda/lib/python2.7/site-packages`, rename the folder `poppy_ergo_jr` and finally do a symlink with `ln -s path_where_you_clone_this_repo/software/poppy_ergo_jr/ poppy_ergo_jr`. 

That is all with this repository now you have to do the same step with my repository of pypot because it use aruco opencv so go again to `~/miniconda/lib/python2.7/site-packages`, rename the folder `pypot` and finally do a symlink with `ln -s path_where_you_clone_pypot_repo/pypot pypot`. 

And we finish! now reboot the raspberry using `sudo shutdown -r now`, wait to start the web service and try the new primitives!.



