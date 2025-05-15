Redacted from [[ROS] How To Import a Python Module From Another Package](https://roboticsbackend.com/ros-import-python-module-from-another-package/)

# [ROS] How To Import a Python Module From Another Package
In this tutorial I’ll show you how to import a Python module from another package. ROS allows you to do that, and as you’ll see it’s quite simple.

If you have a package which contains some common tools, helper functions, utils, or other stuff like that, you may want to be able to write the code once in this package, and then be able to import it in any other package you create.

At the end of this tutorial you’ll be able to:

Create a package which contains a Python module.
Install this Python module in your ROS environment.
In another package, import the previously created module and use it.
If you’re here, you might have already tried but were not successful, getting an error such as “ImportError: No module named another_package.module_to_import”.

Let’s fix that!

Note: this tutorial also works when you put all Python files in the same package, but in different folders. Ex: your node is in scripts/ and your Python module in src/package_name/, inside the same package. In this case you’ll also have issues when trying to import the module from your node.



### Table of Contents

[Setup a package with a Python module](https://roboticsbackend.com/ros-import-python-module-from-another-package/#Setup_a_package_with_a_Python_module)
[Write your Python module](https://roboticsbackend.com/ros-import-python-module-from-another-package/#Write_your_Python_module)
[Install the Python module in your ROS environment](https://roboticsbackend.com/ros-import-python-module-from-another-package/#Install_the_Python_module_in_your_ROS_environment)
[setup.py](https://roboticsbackend.com/ros-import-python-module-from-another-package/#setuppy)
[CMakeLists.txt](https://roboticsbackend.com/ros-import-python-module-from-another-package/#CMakeListstxt)
[package.xml](https://roboticsbackend.com/ros-import-python-module-from-another-package/#packagexml)
[Install the Python module](https://roboticsbackend.com/ros-import-python-module-from-another-package/#Install_the_Python_module)
[Use your module in another ROS package](https://roboticsbackend.com/ros-import-python-module-from-another-package/#Use_your_module_in_another_ROS_package)

