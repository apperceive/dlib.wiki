Welcome to the dlib wiki!


##### Example 

``` 
$ cat test/node.class.test.drush
```

```php
#!/usr/bin/env drush
<?php

// test nodeClass get method to provide simple access Drupal node fields

error_reporting(E_ALL);

//include_once("/home/markus/node.class.inc");
//drush_include("/home/markus/projects/dlib/", "node.class");

// TODO: make this relative
drush_include("/home/markus/projects/dlib/src/includes", "node.class");


function out($l, $v) {
  $maxlen = 60;
  if (is_null($v))
    drush_print("$l: NULL");
  else if (is_array($v) || is_object($v))
    drush_print("$l: " . var_export($v, 1));
  else if (is_string($v) && (drupal_strlen($v) > $maxlen))
    drush_print("$l: " . substr($v, 0, $maxlen) . " ...");
  else
    drush_print("$l: $v");
} // out

function outputProject($nd) {

  out('title', $nd->get('title'));

  out('type', $nd->get('type'));

  out('status', $nd->get('status'));

  out('markywarky (INTENTIONAL BAD FIELDNAME)', $nd->get('markywarky'));

  out('field_project_status', $nd->get('field_project_status'));

  out('field_project_manager', $nd->get('field_project_manager'));

  out('field_messaging_obs_message', $nd->get('field_messaging_obs_message'));

  out('field_project_subject.field_project_subject_email', $nd->get('field_project_subject', -7, NULL, 'field_project_subject_email'));

  out('field_project_subject.field_project_subject_email[0]', $nd->get('field_project_subject', -2, 0, 'field_project_subject_email'));

  out('field_project_subject.field_project_subject_email[1] (INTENTIONAL BAD NDX)', $nd->get('field_project_subject', -3, 1, 'field_project_subject_email'));

  out('field_project_subject.field_project_subject_email[99] (INTENTIONAL BAD NDX, no retval)', $nd->get('field_project_subject', NULL, 99, 'field_project_subject_email'));

  out('field_project_observers.field_project_observer_email', $nd->get('field_project_observers', -3, NULL, 'field_project_observer_email'));

  out('field_project_observers.field_project_observer_email[0]', $nd->get('field_project_observers', -4, 0, 'field_project_observer_email'));

  out('field_project_observers.field_project_observer_email[3]', $nd->get('field_project_observers', -5, 3, 'field_project_observer_email'));

  out('field_project_observers.field_project_observer_email[100] (INTENTIONAL BAD index)', $nd->get('field_project_observers', -8, 100, 'field_project_observer_email'));

  out('field_project_observers.field_project_observer_emailXXX (INTENTIONAL BAD subfield)', $nd->get('field_project_observers', -6, 3, 'field_project_observer_XXXemail'));

  // this should return an array of observers, so let's dump it
  // note that this is still raw drupal LANGAUGE_NONE ... inside each array element
  // will need a function to take standard $nd->[LANGUAGE_NONE][0]... to array('subfieldname' => value)
  out('field_project_observers', $nd->get('field_project_observers', array("error","123")));

} // outputProject



$nd = new nodeClass(207);
outputProject($nd);


$nd = new nodeClass(208);
outputProject($nd);


$nd = new nodeClass(205);
outputProject($nd);
```


##### Output

``` 
$ drush @sln7dev scr test/node.class.test.drush
```

```php
title: Class15
type: sln_project_360
status: 1
markywarky (INTENTIONAL BAD FIELDNAME): NULL
field_project_status: Open
field_project_manager: 138
field_messaging_obs_message: Thank you for accepting %subject's invitation to provide inf ...
field_project_subject.field_project_subject_email: kallenjr@fau.edu
field_project_subject.field_project_subject_email[0]: kallenjr@fau.edu
field_project_subject.field_project_subject_email[1] (INTENTIONAL BAD NDX): -3
field_project_subject.field_project_subject_email[99] (INTENTIONAL BAD NDX, no retval): NULL
field_project_observers.field_project_observer_email: array (
  0 => 'ahacket5@fau.edu',
  1 => 'gevans@fau.edu',
  2 => 'njacks31@fau.edu',
  3 => 'jowens2012@fau.edu',
  4 => 'ndelevoe2013@fau.edu',
)
field_project_observers.field_project_observer_email[0]: ahacket5@fau.edu
field_project_observers.field_project_observer_email[3]: jowens2012@fau.edu
field_project_observers.field_project_observer_email[100] (INTENTIONAL BAD index): -8
field_project_observers.field_project_observer_emailXXX (INTENTIONAL BAD subfield): -6
field_project_observers: array (
  0 =>
  array (
    'id' => '559',
    'field_project_observer_name' => 'Andrew Hackett',
    'field_project_observer_email' => 'ahacket5@fau.edu',
    'field_project_observer_token' => '5626ed426e1a5',
  ),
  1 =>
  array (
    'id' => '560',
    'field_project_observer_name' => 'Gayle Evans',
    'field_project_observer_email' => 'gevans@fau.edu',
    'field_project_observer_token' => '5626ed426e21a',
  ),
  2 =>
  array (
    'id' => '561',
    'field_project_observer_name' => 'Nichelle Jackson',
    'field_project_observer_email' => 'njacks31@fau.edu',
    'field_project_observer_token' => '5626ed426e280',
  ),
  3 =>
  array (
    'id' => '562',
    'field_project_observer_name' => 'Jahia Owens',
    'field_project_observer_email' => 'jowens2012@fau.edu',
    'field_project_observer_token' => '5626ed426e2e2',
  ),
  4 =>
  array (
    'id' => '563',
    'field_project_observer_name' => 'Nathaniel Delevoe',
    'field_project_observer_email' => 'ndelevoe2013@fau.edu',
    'field_project_observer_token' => '5626ed426e358',
  ),
)
title: Class15
type: sln_project_360
status: 1
markywarky (INTENTIONAL BAD FIELDNAME): NULL
field_project_status: Closed
field_project_manager: 138
field_messaging_obs_message: Thank you for accepting %subject's invitation to provide inf ...
field_project_subject.field_project_subject_email: susanhfulks@gmail.com
field_project_subject.field_project_subject_email[0]: susanhfulks@gmail.com
field_project_subject.field_project_subject_email[1] (INTENTIONAL BAD NDX): -3
field_project_subject.field_project_subject_email[99] (INTENTIONAL BAD NDX, no retval): NULL
field_project_observers.field_project_observer_email: array (
  0 => 'dszabo@fau.edu',
  1 => 'mrengifo@fau.edu',
  2 => 'Drose13@fau.edu',
  3 => 'chickson@fau.edu',
  4 => 'mskorode@fau.edu',
  5 => 'zgreatho@fau.edu',
)
field_project_observers.field_project_observer_email[0]: dszabo@fau.edu
field_project_observers.field_project_observer_email[3]: chickson@fau.edu
field_project_observers.field_project_observer_email[100] (INTENTIONAL BAD index): -8
field_project_observers.field_project_observer_emailXXX (INTENTIONAL BAD subfield): -6
field_project_observers: array (
  0 =>
  array (
    'id' => '566',
    'field_project_observer_name' => 'Debra Szabo',
    'field_project_observer_email' => 'dszabo@fau.edu',
    'field_project_observer_token' => '562b7c4d8676b',
  ),
  1 =>
  array (
    'id' => '567',
    'field_project_observer_name' => 'Miguel Rengifo',
    'field_project_observer_email' => 'mrengifo@fau.edu',
    'field_project_observer_token' => '562b7c4d867d5',
  ),
  2 =>
  array (
    'id' => '568',
    'field_project_observer_name' => 'Danielle Rose',
    'field_project_observer_email' => 'Drose13@fau.edu',
    'field_project_observer_token' => '562b7c4d86839',
  ),
  3 =>
  array (
    'id' => '569',
    'field_project_observer_name' => 'Charlene Hickson',
    'field_project_observer_email' => 'chickson@fau.edu',
    'field_project_observer_token' => '562b7c4d8689d',
  ),
  4 =>
  array (
    'id' => '570',
    'field_project_observer_name' => 'Myroslava Skoroden',
    'field_project_observer_email' => 'mskorode@fau.edu',
    'field_project_observer_token' => '562b7c4d868ff',
  ),
  5 =>
  array (
    'id' => '571',
    'field_project_observer_name' => 'Zachary Greathouse',
    'field_project_observer_email' => 'zgreatho@fau.edu',
    'field_project_observer_token' => '562b7c4d86962',
  ),
)
title: Class15
type: sln_project_360
status: 1
markywarky (INTENTIONAL BAD FIELDNAME): NULL
field_project_status: Closed
field_project_manager: 138
field_messaging_obs_message: Thank you for accepting %subject's invitation to provide inf ...
field_project_subject.field_project_subject_email: jhidrowoh2014@fau.edu
field_project_subject.field_project_subject_email[0]: jhidrowoh2014@fau.edu
field_project_subject.field_project_subject_email[1] (INTENTIONAL BAD NDX): -3
field_project_subject.field_project_subject_email[99] (INTENTIONAL BAD NDX, no retval): NULL
field_project_observers.field_project_observer_email: array (
  0 => 'jfreela3@fau.edu',
  1 => 'draide2012@fau.edu',
  2 => 'iliana.rodriguez@lundingold.com',
  3 => 'gabyanda@hotmail.com',
  4 => 'michielle_z@hotmail.com',
  5 => 'kenya_ramirez13@hotmail.com',
  6 => 'alfonsorivera7@hotmail.com',
  7 => 'jazcar9@hotmail.com',
  8 => 'mgcardenas@live.com',
  9 => 'fcarrion@asecuador.com',
)
field_project_observers.field_project_observer_email[0]: jfreela3@fau.edu
field_project_observers.field_project_observer_email[3]: gabyanda@hotmail.com
field_project_observers.field_project_observer_email[100] (INTENTIONAL BAD index): -8
field_project_observers.field_project_observer_emailXXX (INTENTIONAL BAD subfield): -6
field_project_observers: array (
  0 =>
  array (
    'id' => '539',
    'field_project_observer_name' => 'Jennifer Freeland',
    'field_project_observer_email' => 'jfreela3@fau.edu',
    'field_project_observer_token' => '5625531fe1cb9',
  ),
  1 =>
  array (
    'id' => '540',
    'field_project_observer_name' => 'Dalel Bader',
    'field_project_observer_email' => 'draide2012@fau.edu',
    'field_project_observer_token' => '5625531fe1d21',
  ),
  2 =>
  array (
    'id' => '541',
    'field_project_observer_name' => 'Illiana Rodriquez',
    'field_project_observer_email' => 'iliana.rodriguez@lundingold.com',
    'field_project_observer_token' => '5625531fe1d81',
  ),
  3 =>
  array (
    'id' => '542',
    'field_project_observer_name' => 'Gabriela Anda',
    'field_project_observer_email' => 'gabyanda@hotmail.com',
    'field_project_observer_token' => '5625531fe1ddf',
  ),
  4 =>
  array (
    'id' => '543',
    'field_project_observer_name' => 'Micheielle Zurita',
    'field_project_observer_email' => 'michielle_z@hotmail.com',
    'field_project_observer_token' => '5625531fe1e56',
  ),
  5 =>
  array (
    'id' => '544',
    'field_project_observer_name' => 'Kenia Ramirez',
    'field_project_observer_email' => 'kenya_ramirez13@hotmail.com',
    'field_project_observer_token' => '5625531fe1ebc',
  ),
  6 =>
  array (
    'id' => '545',
    'field_project_observer_name' => 'Alfonso Rivera',
    'field_project_observer_email' => 'alfonsorivera7@hotmail.com',
    'field_project_observer_token' => '5625531fe1f1c',
  ),
  7 =>
  array (
    'id' => '546',
    'field_project_observer_name' => 'Jazmin Cardenas',
    'field_project_observer_email' => 'jazcar9@hotmail.com',
    'field_project_observer_token' => '5625531fe1f7c',
  ),
  8 =>
  array (
    'id' => '547',
    'field_project_observer_name' => 'Maria Gracia Cardenas',
    'field_project_observer_email' => 'mgcardenas@live.com',
    'field_project_observer_token' => '5625531fe1fdb',
  ),
  9 =>
  array (
    'id' => '548',
    'field_project_observer_name' => 'Francisco Carrion',
    'field_project_observer_email' => 'fcarrion@asecuador.com',
    'field_project_observer_token' => '5625576328295',
  ),
)
```