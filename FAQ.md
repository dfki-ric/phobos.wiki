<!-- Fully checked on 26/02/2019 -->

## General

### How do I install Phobos?
Just follow the instructions on [installation](Installation) in this wiki.

### Where do I get started?

We recommend first reading up on [Blender](Blender-Basics) and then follow our
[walkthrough of the modelling process](Modeling-Walkthrough) with Phobos. You
can read up on topics in depth when you're confronted with them along the way.

### How do I cite Phobos?

Phobos was published in the Journal of Open Source Software. You can find the
publication [here](https://doi.org/10.21105/joss.01326). You might also want
to check out our citing information in the [README](https://github.com/dfki-ric/phobos#citing).

For convenience, here is the BiBTeX entry:

```
@article{phobos,
  title={Phobos: A tool for creating complex robot models},
  author={von Szadkowski, Kai and Reichel, Simon},
  journal={Journal of Open Source Software},
  volume={5},
  number={45},
  pages={1326},
  year={2020}
}
```

### Reading tutorials is sometimes difficult to follow, don't you guys have video tutorials?

We have our video tutorials on this [page](Video-Tutorial).

### Why "Phobos"?
Phobos was originally developed as a tool accompanying the [MARS
simulation](https://github.com/rock-simulation/mars) software. While 'MARS'
itself is an acronym, Phobos was named after one of the moons of planet Mars,
shamelessly exploiting the ambiguity of the name.

## Installation

### Phobos throws an error at startup, what's going on?

First, check your Blender version and see if it matches the one
in the current [installation instructions](Installation). While you're at it,
you might want to check if all dependencies are installed.

Next, check the branch you have checked out. If you are on `master`, you might
have encountered a new bug and consider creating an
[issue](https://github.com/dfki-ric/phobos/blob/master/CONTRIBUTING.md). If you
are on the latest `release-X` branch, you might need to `git pull` to get the
latest fixes. If everything is up to date, you might have encountered a bug
that only occurs on your system configuration. Again, consider creating an
issue.

See [here](#i-have-found-a-bug-or-an-issue-what-can-i-do) for more information
on what to do with a bug.

### What can I do when I started the install script before yaml was installed?

Try using `make clean` to remove the installation configuration and rerun the
setup.

If you are on Windows, you might need to delete the configuration files
manually. They should be found in `~/AppData/Roaming/Blender
Foundation/Blender/VERSION/scripts` with *VERSION* being the Blender version
you are using. Delete the phobos folder in there, or remove the Phobos addon
from within Blenders User Preferences (Addon Tab).

### Which branch should I check out?

To run the current stable Phobos version it is important, that you check out
the right release branch of Phobos. Our [version and branching
model](Installation#versions-and-branching) can give you a rough idea what the
branches are used for.

The `master` branch is regularly updated as we continue to integrate new features
and fix bugs. It contains not necessarily a stable version of Phobos.

The `release-X` branches (*X* being a running version number) contain stable
Phobos releases, that require also a specific Blender version to run. If there
are major fixes, we will update the respective release branch to have a stable
version of Phobos running at every time.

**We suggest you use the latest release branch.**

## Model Formats

### Why can't I import SMURF?

Currently, the only way to create **SMURF** models except for writing them by hand
is Phobos. Thus, there should always be a Blender (.blend) file available from
which a **SMURF** model was exported and there hasn't been a need yet for importing
**SMURF**. If a collaborator gives you a **SMURF** model but you need to change
essential features, you should really request changes in the original Blender
model or get the .blend-file to modify it yourself. Note that Blender files are
binary, thus there is no such thing as merging changes as in git.

### Is SDF supported?

Yes, we support basic import and export of **SDF** models. Note though, that we
recommend creating the robot with Phobos and then exporting it to **SDF**, as the
import does not yet support every single feature of **SDF**.

### Why didn't you guys simply use SDF instead of creating a new format, SMURF?

**SDF** is mostly used in [Gazebo](http://gazebosim.org/), while a number of
tools and libraries out there use **URDF** for their kinematics definition. We
wanted a format that contains **URDF** but is easily extensible and
well-readable for humans, which **YAML** is much more than **XML**. From these
considerations, **SMURF** was born. As it is highly generic, it allows every
model developer to add new (or exotic) model information on the fly, without
the need to update a whole format specification for a solution, that might be
so exotic, that it will be needed once at all.

## ROS & Gazebo

### Can I use Phobos to edit existing URDF files?

In principle, yes. Phobos allows to import **URDF** files, modify the derived
robot model and export **URDF** again. This workflow is however not faithful to
the original **URDF**, meaning that the **URDF** file that is exported will
look very different from the imported one and some information such as custom
[Gazebo](http://gazebosim.org/) tags will be lost. Phobos was designed as an
upstream tool that exports model data, but that imports **URDF** only as
a means to base new models on existing templates.

We have started to implement features mitigating this issue, but we currently
recommend using Phobos only if you intend to keep the .blend files describing
your robot and make all modifications there.

### Can I create models for use with Gazebo?

Yes, you can! We have a basic export for **SDF** files which also allows you to
export the model to the Gazebo folder directly, if configured properly. Phobos
also writes the `model.config` file for you.

> This works great for SDF models. SDF worlds are not fully supported yet.

## Phobos Development

### Why are some properties of a robot represented in Blender's own structures and some are added as custom properties?

We use existing Blender data structures and interfaces where possible and try
to only add what is missing. Mixing the two data representations in one model
and software may seem cumbersome, but it allows us to make use of some of
Blender's really useful features while not restraining ourselves in what we can
add on top.

### I need some information which is not listed in the Wiki. Where can I find it?

We tried our best to make the Wiki as complete as possible. If you stumble upon
some piece of information that is missing, or have any improvements in mind,
please contact us in form of an
[issue](https://github.com/dfki-ric/phobos/blob/master/CONTRIBUTING.md) (see
question below). That way, we can update the Wiki as well as answer your
question.

Another option might be to get in contact with us via e-mail. See the [start
page](https://github.com/dfki-ric/phobos) (Readme file) for the e-mail address
of the current Phobos maintainer.

### I have found a bug or an issue. What can I do?

First of all: congratulations! You found a bug, which slipped through our
fingers. Joking aside, the best way to inform us about the problem would be the
[issue](https://github.com/dfki-ric/phobos/issues) section of GitHub. Find out
how to best submit an issue on the [contribution
page](https://github.com/dfki-ric/phobos/blob/master/CONTRIBUTING.md). Explain
as thoroughly as possible what you did to create the issue and provide
information on your operating system and Blender version. As soon as we see
your new thread we will have a look at the issue (which might require more
information from you) and hopefully everything works out successfully.

> It is important for us that you regularly check back on your issue, as we
> might require additional information to fix it.
