[![Build Status](https://github.com/scijava/minimaven/actions/workflows/build.yml/badge.svg)](https://github.com/scijava/minimaven/actions/workflows/build.yml)
[![Release](https://img.shields.io/maven-central/v/org.scijava/minimaven.svg)](https://central.sonatype.com/artifact/org.scijava/minimaven)

# MiniMaven

MiniMaven is a minimal build system interpreting Maven-style pom.xml files.
Its primary purpose is to support the SciJava scripting framework
("Java as a scripting language").

Its initial purpose was to serve as a drop-in replacement for Maven to build
Fiji, ImageJ2 and other very simple Java projects. MiniMaven was originally
maintained as part of [Fiji](https://fiji.sc/) as a successor to the Fiji Build
System, it migrated to [ImageJ2](https://imagej.net/software/imagej2) and
subsequently to the [SciJava](https://scijava.org/) family of projects.


For building real projects, use [Maven](https://scijava.org/build/maven/) itself.

## Why MiniMaven?

Maven is powerful, but resource-hungry: it needs many CPU cycles, and downloads
its own plugins and their dependencies in order to run. MiniMaven reads the same
project descriptions, but is small enough to embed in an application.

## Usage

The main class is `org.scijava.minimaven.MiniMaven`. [Fiji](https://fiji.sc/)
includes MiniMaven, so you can run it from a project directory using the Fiji
launcher:

```shell
fiji --main-class org.scijava.minimaven.MiniMaven <command>
```

Use the `help` command to list the supported commands.

By default, MiniMaven builds the project whose `pom.xml` is in the current
directory, recursing into modules if it is an aggregate project. To build one
module of an aggregate project, specify its artifactId:

```shell
fiji --main-class org.scijava.minimaven.MiniMaven -DartifactId=<artifactId> <command>
```

MiniMaven also heeds these system properties:

| Property                   | Purpose                                                                                    |
|----------------------------|--------------------------------------------------------------------------------------------|
| `minimaven.offline`        | If `true`, do not connect to remote Maven repositories.                                    |
| `minimaven.updateinterval` | Minutes to wait before looking for a newer `SNAPSHOT` (default: one day). `-U` sets it to 0. |
| `minimaven.verbose`        | If `true`, show more detailed log messages.                                                |
| `minimaven.debug`          | If `true`, show very detailed log messages, for debugging MiniMaven itself.                |
| `mainClass`                | The main class to execute with the `run` command, overriding the POM.                      |
