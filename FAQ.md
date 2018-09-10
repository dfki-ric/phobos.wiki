## General

### How do I install Phobos?
Just follow the instructions on [installation](Installation) in this wiki.

### Where do I get started?

We recommend first reading up on [Blender](Blender-Basics) and then follow our
[walkthrough of the modelling process](Modelling-Walkthrough) with Phobos. You
can read up on topics in depth when you're confronted with them along the way.

### Reading tutorials is sometimes difficult to follow, don't you guys have video tutorials?

We have our video tutorials on this [page](Video-Tutorial).

### Why "Phobos"?
Phobos was originally developed as a tool accompanying the [MARS
simulation](https://github.com/rock-simulation/mars) software. While 'MARS'
itself is an acronym, Phobos was named after one of the moons of planet Mars,
shamelessly exploiting the ambiguity of the name.

## Installation

### Phobos throws an error at startup, what's going on?

First, check your Blender version and see if it matches the one in the current
[installation instructions](Installation). While you're at it, you might want
to check if all dependencies are installed. Next, check the branch you have
checked out. If you are on `master`, you might have encountered a new bug and
consider creating an [issue](Contributing#Issues). If you are on the latest
`release-X` branch, you might need to `git pull` to get the latest fixes. If
everything is up to date, you might have encountered a bug that only occurs on
your system configuration. Again, consider creating an issue.

## Installation

### I can't start Phobos because there is a bug. What did I do wrong?

To run the current stable Phobos version it is important, that you check out
the master branch of Phobos. The develop branch is regularly updated as we
continue to integrate new features and fix bugs. If there are major fixes, we
will update the respective release branch to have a stable version of Phobos
running at every time.

Therefore, please check, whether you have checked out the right git branch. If
the bug still shows up, consider reporting an
[issue](#i-have-found-a-bug-or-an-issue-what-can-i-do).

### What can I do when I started the install script before yaml was installed?

Try using `make clean` to remove the installation configuration and rerun the
setup.

## Model Formats

### Why can't I import SMURF?

Currently, the only way to create SMURF models except for writing them by hand
is Phobos. Thus, there should always be a Blender (.blend) file available from
which a SMURF model was exported and there hasn't been a need yet for importing
SMURF. If a collaborator gives you a SMURF model but you need to change
essential features, you should really request changes in the original Blender
model or get the .blend-file to modify it yourself. Note that Blender files are
binary, thus there is no such thing as merging in tools such as git.

### Is SDF supported?

Yes, we support basic import and export of SDF models. Note though, that we
recommend creating the robot with Phobos and then exporting it to SDF, as the
import does not yet support every single feature of SDF.

### Why didn't you guys simply use SDF instead of creating a new format, SMURF?

SDF ist mostly used in Gazebo, while a number of tools and libraries out there
use URDF for their kinematics definition. We wanted a format that contains URDF
but is easily extensible and well-readable for humans, which YAML is much more
than XML. From these considerations, SMURF was born. As it is highly generic, it
allows every model developer to add new (or exotic) model information on the fly,
without the need to update a whole format specification for a solution, that might
be so exotic, that it will be needed once at all.

## ROS & Gazebo

### Can I use Phobos to edit existing URDF files?

In principle, yes. Phobos allows to import URDF files, modify the derived robot
model and export URDF again. This workflow is however not faithful to the
original URDF, meaning that the URDF file that is exported will look very
different from the imported one and some information such as custom Gazebo tags
will be lost. Phobos was designed as an upstream tool that exports model data,
but that imports URDF only as a means to base new models on existing templates.

We have started to implement features mitigating this issue, but we currently
recommend using Phobos only if you intend to keep the .blend files describing
your robot and make all modifications there.

### Can I create models for use with Gazebo?

Yes, you can! We have a basic export for SDF files which also allows you to
export the model to the Gazebo folder directly, if configured properly. Phobos
also writes the `model.config` file for you.

> This works for SDF models only. SDF worlds are not supported yet.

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
please contact us in form of an issue (see question below). That way, we can
update the Wiki as well as answer your question.

### I have found a bug or an issue. What can I do?

First of all: congratulations! You found a bug, which slipped through our
fingers. Joking aside, the best way to inform us about the problem would be the
issue section of GitHub. Find out how to best submit an issue on the
[contribution
page](https://github.com/dfki-ric/phobos/blob/master/CONTRIBUTING.md). Explain
as thoroughly as possible what you did to create the issue and provide
information on your operating system and Blender version. As soon as we see
your new thread we will have a look at the issue (which might require more
information from you) and hopefully everything works out successfully.
