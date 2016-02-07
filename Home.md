# Project description

This Moodle platform was originally modified for a collaboration with l'École Superieure d'Informatique de Bobo-Dioulasso (Burkina Faso). 

The main changes/features are the following:

* UI simplification, by creating a personalized theme which priorizes cleanliness and easy site navigation. 
* UX improvement, by reducing more used functionallity steps and adding buttons and other easy ways to move through the site.
* "Template course" local module added. It simplifies the course creation by adding a more abstract layer above the courses. 

A template course is like a subject structure, only with the skeleton, description and main resources, but without evaluations, dates and any student realted to it. Then, it is possible to instance a course through a template course, just adding an initial and ending date. Then, it looks like a normal moodle course.

# Installation Instructions

1. Place the code folder (moodle-coop) to the server www folder (usually /var/www or /var/www/html). 
It can be downloaded or cloned from: https://github.com/helenagarcia90/moodle-coop

2. Create folder moodledata in a web data folder (not public, f.ex. /var/)

3. Create a DB named moodle

4. Change moodle config file with the right parametres. 
You should create config.php in the root directory with the content below (and adding properly user, password, etc.)
```
<?php  // Moodle configuration file
unset($CFG);
global $CFG;
$CFG = new stdClass();
$CFG->dbtype    = 'mysqli';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'localhost';
$CFG->dbname    = 'moodle';
$CFG->dbuser    = 'user';
$CFG->dbpass    = 'password';
$CFG->prefix    = 'mdl_';
$CFG->dboptions = array (
  'dbpersist' => 0,
  'dbsocket' => 0,
);
$CFG->wwwroot   = 'http://localhost/moodle-coop'; //assuming dbhost is localhost
$CFG->dataroot  = '/var/www/moodledata'; // is an example
$CFG->admin     = 'admin';
$CFG->directorypermissions = 0777;
require_once(dirname(__FILE__) . '/lib/setup.php');
// There is no php closing tag in this file,
// it is intentional because it prevents trailing whitespace problems!
```
5.Now the site is avaliable in: http://localhost/moodle

(*) 6,7 are optional if you have a DB backup. 8,9 you can need them to change things.

6.Create the category "Matières" or "Subjects" from the interface
http://localhost/moodle-coop/course/management.php

7.On the DB, in the table moodle_course_category, find the row with this new category and change the ID to -1

8.Activate the theme from your organization
http://localhost/moodle-coop/theme/index.php
And make the necessary code changes in moodle/themename/style/core.css and moodle/themename/layout/, f.ex, changing the paths to the logos

9.Add the menu shortcuts:
http://localhost/moodle-coop/admin/settings.php?section=themesettings
Edit "Custom menu items", f.ex:
Accueil|/
Mon profil|/my

The site is ready! :) You can start to create subjects, courses, etc.