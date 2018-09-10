# Configuring Phobos

When you have [installed](Installation) Phobos and
[activated](Installation#Activating%20Phobos%20in%20Blender) it, you should configure it to best
serve your needs. For this, open the *User Preferences* once again (*File->User Preferences* or hit
**CTRL**+**Alt**+**U**), switch to the *Add-Ons* tab and navigate to *Phobos*, then expand its
preferences menu.

## Log Settings

Phobos comes with comprehensive logging functionality notifying of what is currently being
processed, warn about possible problems and pointing out errors in the model. You should thus make
it a habit of paying attention to the logging output.

### Log File
You can specify a log file to which Phobos will write its logs. This gets never deleted by Phobos
and can get quite bloated over time, so if you use a log file you should check its size from time to
time and clear it as needed.

### Terminal Output
Phobos can also write to terminal. In order to see this output you have to start Blender from
terminal. For system-installed Blender this should usually work via the ``blender`` command.


## Log Level

You can choose the level of log messages you want to view, ranging from ``ERROR`` to ``DEBUG``. If
you choose ``WARNING``, for instance, Phobos will only write out log messages of level ``WARNING``
**and above**, meaning that ``INFO`` and ``DEBUG`` will be suppressed. So if you are having a lot of
problems with a model, you may want to set this to ``DEBUG`` to see all the information that might
be useful.


## Folders

Phobos can be configured to work with a *model* and *config* folder to provide additional
functionality.

## Models

Phobos can catalogue models in a defined folders, simplifying functionality such as composing
scenes. This is still experimental as of April 2018. It will be used in Phobos 1.0.


## Config

This is still experimental as of April 2018. It will be used in Phobos 1.0.
