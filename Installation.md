## Versions and Branching

Development of Phobos takes place on the `master` branch. While we try to keep
it stable, please be aware that this is a *bleeding edge* version of Phobos,
which we do not recommend for production use. If you need the latest features
and want to use `master`, we kindly ask you to [submit
issues](https://github.com/dfki-ric/phobos/issues/new) if you encounter
problems. If you prefer a stable version, choose the latest `release` version,
which we continue to support with bug fixes.

![Git structure of Phobos](img/installation/phobos_gitstructure.png)
*The basic structure of the Phobos repository.*

## Dependencies

### Blender

As of release 1.0 of Phobos, we at least support 2.8.x to 2.9.x and 3.x is not tested to far.


## Phobos

### Getting Phobos

To get Phobos, clone its [git repository on GitHub](https://github.com/dfki-ric/phobos):

    $ git clone https://github.com/dfki-ric/phobos.git


After downloading (and eventually uncompressing the archive file) to a local
folder on your computer, you need to zip the Phobos subfolder to be able
to install Phobos into blender.

Just zip the phobos subfolder: zip -r phobos.zip phobos and install it via Blender: blender->edit->preferences->addons->install


### Activating Phobos in Blender

To activate Phobos in Blender, go to *Files -> User Preferences -> Addons* and
search for 'Phobos' (it should be in the 'Development' category). Then tick its
checkbox to activate Phobos and save your user settings in the lower left
corner (if you don't save, Phobos won't be loaded for the next Blender
startup). If Blender displays any errors at this point, you might want to check
if you got the above steps right.

![Phobos activation](img/installation/userPrefs.png)

*Find Phobos in Blender's user preferences*

This is also a good moment to configure Phobos properly. Follow the steps [here
](First-Steps), to setup the folders, logging etc.

If everything worked fine you can now find the Phobos toolbar on the right side of the
3D Views.

