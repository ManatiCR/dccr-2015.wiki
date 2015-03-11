We will be adhering to the [Drupal Coding Standards](https://drupal.org/coding-standards) throughout this project. Please review them to make sure we keep everything orderly throughout the project.

Please aim to encapsulate thin vertical slices of functionality with your features and modules. The aim is that targeted functionality is added or taken away by enabling a module.

Please ensure that all custom modules are places within the sites/all/modules/custom folder, and start with "dccr_".

There is a custom module named "dccr". This is the deploy module. Put here any hook_update_N that you couldn't place in any other module.

* [Features](https://github.com/ManatiCR/dccr-2015/wiki/Features)