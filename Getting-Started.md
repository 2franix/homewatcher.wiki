# Linknx
First things first: you have to install eibd and Linknx if not yet done. The configuration of those pieces of software is out of the scope of this article. I assume that you already know what Linknx is, how it is configured and how it interacts with your physical KNX devices.

# Python
You also have to install a Python environment, **version 3** or any later version. **Neither Homewatcher nor Pyknx will work with Python 2.** If you plan to install Pyknx and Homewatcher on a GNU/Linux machine, it is very likely that your distribution packages Python 3. Refer to the package manager suitable to your distribution to know how to install them.

# Pip
Pip is a package manager for Python. It is the easiest way to install Pyknx and Homewatcher though you can install those two packages by other means. Again, on Linux boxes, it is very likely that either Pip is packaged with Python 3 or as a separate package. I recommend installing those packages if you have no preference.

# Pyknx and Homewatcher packages
Both Pyknx and Homewatcher are presented as Python packages (i.e a set of modules in a dedicated namespace) that are intended to be deployed within you Python environment. If you installed Pip in the previous step, you can install Pyknx and Homewatcher with
`pip install --pre pyknx`
`pip install --pre homewatcher`
> The --pre option is currently required to get the "pre-release" versions of Pyknx v2 and Homewatcher. Both of them are still in beta phase and Pip would install the version 1 of Pyknx without the --pre option > 





