# Installation Instructions

1. Clone the repository or place the code folder (moodle-coop) to the server www folder (usually `/var/www` or `/var/www/html`). 

2. Create folder moodledata in a web data folder (not public, f.ex. /var/)

3. Create a DB named moodle

4. Change moodle config.php file in the root directory with the content below (and adding properly user, password, etc.)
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
5 - Now the site is avaliable in: http://localhost/moodle

(*) Points 6 and 7 are optional if you have a DB backup. Also the configuration part for the points 8 and 9, but you may need to do the code modifications.

6 - Create the category "Matières" or "Subjects" from the interface
http://localhost/moodle-coop/course/management.php

7 - On the DB, in the table moodle_course_category, find the row with this new category and change the ID to -1

8 - Activate the theme from your organization
http://localhost/moodle-coop/[theme]/index.php
And make the necessary code changes in moodle/[themename]/style/core.css and moodle/[themename]/layout/, f.ex, changing the paths to the logos

9 - Add the menu shortcuts: (only for 2.5 version)
http://localhost/moodle-coop/admin/settings.php?section=themesettings
Edit "Custom menu items", f.ex:
```
Accueil|/
Mon profil|/my
```

**The site is ready! :)** 

Now you can start to create subjects, courses, etc.