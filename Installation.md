## Blender installation

### Linux
On Linux, Blender can be installed via package manager. In Ubuntu, `sudo apt-get install Blender` does the trick. However, you may want to check the default version of Blender for your linux version, as these can sometimes be quite outdated. Phobos has been developed for Blender versions >= 2.69 and works best with >= 2.71. As some functionality might not work properly on earlier versions, it might be necessary that you get the latest Blender version yourself, either as a tarball from [Blender's website](http://www.blender.org) or from a custom package repository with the latest Blender build if available.

Please notice that you have to have *glibc* installed on your system to run Blender properly.

### Windows & Mac
Installing Blender on windows is as simple as downloading the installer from [Blender's website](http://www.blender.org) and run it. Alternatively, you can download a zip file.

## Phobos installation

### YAML
Phobos uses the YAML language for some of its output formats. As Blender uses Python 3, this means that if you want it to use the most current package version, you need to install [python3](https://www.python.org) and the python module [yaml](http://www.yaml.org) on your machine. Most of the major distributions offer packages for yaml (on Ubuntu: `python3-yaml`). You can also use [pip](https://pypi.python.org/pypi/pip) to install `yaml`. However, we distribute the yaml package with Phobos (under its own license) **TODO still true?**.

### Getting Phobos

To get Phobos, you can clone its [git repository](https://github.com/rock-simulation/phobos) by running:

`git clone https://github.com/rock-simulation/phobos.git`

Alternatively, you can download the sources as a zip file from GitHub.

### Installation via installscript (Linux & Mac)
Phobos provides an install script to add Phobos to Blender, which is especially handy for developers who need to update the add-on for testing changes. Simply run the shell script *install_phobos.sh* in Phobos's folder and follow the instructions.

Please note: The install script will ask you to enter the version of Blender you'd like to use Phobos with. This is important as you might have several versions installed on your system (e.g. for backwards-compatibility) and they use different folders for add-ons. As your answers are saved in a file called `installconfig.txt`, installing Phobos to a different Blender version requires changing or deleting this file.

### Installation via zip file (any platform)
Blender allows to directly install add-ons from zip files, however the zip file you can download from GitHub has all its contents in a subfolder called 'phobos' while Blender expects no such subfolder. You can therefore download the zip, extract it and zip everything within the extracted 'phobos' folder and use this new file for installation. We may provide a zip file with a stable version for download in the future. **TODO make this come true**

To install the add-on in Blender, open *File->User Preferences->Addons* and hit *Install from zip file*.

### Activating Phobos in Blender

To activate Phobos in Blender, go to *Files -> User Preferences -> Addons* and search for 'Phobos' (it should be in the 'Development' category). Then tick its checkbox to activate Phobos and save your user settings in the lower left corner - if you don't next time Blender starts, Phobos won't be loaded. If Blender displays any errors at this point, you might want to check if you got the above steps right.

![Phobos activation](img/installation/userPrefs.png)

*Find Phobos in Blender's user preferences*

If everything worked fine you can now find the Phobos toolbar as a tab in the left toolbar panel if you're running Blender >= 2.71, otherwise the Blender GUI elements will be added to the toolbar itself. If you don't see the panel, hit **T**.

![Phobos toolbar](img/installation/toolbar.png)

*The Phobos tab in the toolbar of Blender*

**TODO this should be placed in Troubleshooting section and linked here**
### Troubleshooting

#### If you started the install script before yaml was installed...
Go to `~/.config/blender/BLENDERVERSION/scripts/addons/phobos/` and delete the file `yamlpath.conf`. Then you can re-run the install script and everything should work.
