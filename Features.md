All features should be named "Drupal Camp __________", and with a system name of "dccr_feature_xxxxxxx".

We want to ensure that features do not become too huge to be able to maintain, but also encapsulate some functionality. That being said, on a project like this, there will be overlap--- just use your best judgement on where to put them.

Actually, for encapsulation we will put code into features but by adding an include once directive to the .module file for a {module_name}.module.inc file. That way the custom code can be encapsulated in the feature but still be scanable visually and not be overwritten by features.