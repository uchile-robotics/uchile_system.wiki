# Bender Robot WIKI
---

   Table of Contents:

[TOC]

---

## 0.- [Mettings](Meetings.md)

## 1.- Overview

### Robocups

* 2007 Atlanta
* 2008 China (16)
* 2009 Austria (19)
* 2010 Singapur (5)
* 2011 Turquia ()
* 2012 Mexico (6)
* 2013 Holanda (19)
* 2014 Brazil (7/10)
* 2015 China (12/17)

### Funding

* Fondecyt
* Fondef
* AMTC

## 2.- Installation

1. [Installing the repository](doc/setup/installation.md)
1. [Network Setup](doc/setup/network_setup.md)
1. [Bender across multiple machines](doc/setup/multiple_machines.md)

## 3.- Documentation

### This Wiki

   * [Wiki](doc/wiki/wiki.md): Edición de la wiki y herramientas.

### Guidelines
   
   Links importantes sobre programación en Bender:

   * [Naming Conventions](doc/guidelines/naming.md): Naming para archivos, código, sensores, frames, tópicos.
   * [Packages](doc/guidelines/packages.md): Uso típico de un package.
   * [State Machines](doc/guidelines/state_machines.md): Programación de Máquinas de estado con Smach.

   Además, se hay algunos links de interés sobre convenciones utilizadas en ROS, C++ y Python:

   * [ROS Developers Guide](http://wiki.ros.org/DevelopersGuide)
   * [ROS Python Guidelines](http://wiki.ros.org/PyStyleGuide)
   * [ROS C++ Style Guide](http://wiki.ros.org/CppStyleGuide)
   * [Google C++ Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)
   * [Code Documentation: rosdoc_lite](http://wiki.ros.org/rosdoc_lite)


### Packages

En cada uno de los siguientes recursos, se presenta la documentación de cada packages:

 - Instalación de dependencias
 - Descripción de los nodos
    + Publishers/Subscribers
    + Service servers/clients
    + Configuración
 - Uso del package y launchfiles

* [bender_arm_control](doc/packages/bender_arm_control.md)
* [bender_behaviors](doc/packages/bender_behaviors.md)
* [bender_face](doc/packages/bender_face.md)
* [bender_fieldbus](doc/packages/bender_fieldbus.md)
* [bender_gazebo](doc/packages/bender_gazebo.md)
* [bender_head](doc/packages/bender_head.md)
* [bender_joy](doc/packages/bender_joy.md)
* [bender_launch](doc/packages/bender_launch.md)
* [bender_macros](doc/packages/bender_macros.md)
* [bender_model](doc/packages/bender_model.md)
* [bender_msgs](doc/packages/bender_msgs.md)
* [bender_nav](doc/packages/bender_nav.md)
* [bender_nlp](doc/packages/bender_nlp.md)
* [bender_omni](doc/packages/bender_omni.md)
* [bender_report_generator](doc/packages/bender_report_generator.md)
* [bender_sensors](doc/packages/bender_sensors.md)
* [bender_speech](doc/packages/bender_speech.md)
* [bender_srvs](doc/packages/bender_srvs.md)
* [bender_stage](doc/packages/bender_stage.md)
* [bender_tf](doc/packages/bender_tf.md)
* [bender_utilities](doc/packages/bender_utilities.md)
* bender_perception
    - [bender_face_person](doc/packages/bender_face_person.md)
    - [bender_furniture](doc/packages/bender_furniture.md)
    - [bender_libs](doc/packages/bender_libs.md)
    - [bender_object](doc/packages/bender_object.md)
    - [bender_person](doc/packages/bender_person.md)
    - [bender_preprocessing](doc/packages/bender_preprocessing.md)
    - [bender_tracking](doc/packages/bender_tracking.md)

## 4.- [Tareas pendientes](Tareas.md)
## 5.- [Nuevos Proyectos](NuevosProyectos.md)
## 6.- [Newbie](Newbie.md)
## 7.- [Robocup](Robocup2015.md)
## 8.- [Otros códigos](OtrosCodigos.md)
