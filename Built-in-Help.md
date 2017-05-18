Ameliabot implements a scheme to print documentation of a given plugin for users. It is necessary
to comment the plugin modules with a docstring. The format is as follow.

~~~python
"""
Overview
========
This plugin uses wolfram alpha to compute mathematical expressions.

Commands
========

Command: @calc expression
Description: Computes the expression using wolfram alpha.

Example
=======

<\tau> @calc integrate x^2
<\amelia>  integral x^2  dx = x^3/3+constant
"""
~~~

Once the plugin is documented then it would be listed with the command.

~~~
@plugins
~~~

and the docstring would be shown to the user who issued the command with.

~~~
@doc plugin_name
~~~

**Note:** 
Plugins that are made of packages should have the docstring inside the package's __init__.py file.
