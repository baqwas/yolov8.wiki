# Introduction
The main purpose of this exercise is to ensure that the YOLOv8 package and all prerequisites have been installed on the computer where the exercises will be conducted. For Linux users, the traditional first step is to ensure that all installed packages are current. The common command for this operation is:

`sudo apt update && sudo apt upgrade`

Observe the prompts and follow the instructions accordingly. If you have been keeping your system current, then this step will be routine. If you have not updated/upgraded your computer in recent memory, then pay extra attention to the output from the two commands that are run in succession.

# Integrated Development Environment
In order to be productive while developing Python scripts, the consensus is that one should use an Integrated Development Environment (IDE). Some of the more popular IDEs for Python development work are:
- PyCharm (Community Edition is FREE)
- KDevelop (FREE OPEN SOURCE SOFTWARE)
- VS Code (FOSS)

It is easy to get too passionate about one's choice of IDE but the recommendation is that one should have a short list of criteria for the selection of an IDE.

# Prerequisite Packages
The two packages that must be installed are:
- opencv
- ultralytics

## Virtual Environment
It is _de rigeur_ that one use a virtual environment when embarking on a project that has strong Python dependencies. A virtual environment permits the use of specific versions of packages to overcome the challenges of version mismatch. Again, there are several options for virtual environments but the two popular ones are:
- venv
- conda (or _mini_ conda especially for SBC)

### PyCharm Community Edition
[PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=linux&code=PCC) seamlessly supports:
- [venv](https://docs.python.org/3/library/venv.html)
- GitHub (if it interests you)

PyCharm Community edition is available for 64-bit computers only and it requires graphical display support. It manages the installation of packages through intuitive resolution of errors during development. It would be best to install the [JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/) if PyCharm is the preferred IDE. The Toolbox will simplify update and offer options to install products some of which are FOSS compliant. Presently, there is an issue with running the Toolbox on arm64/aarch64 hardware. It will install but terminates execution immediately upon launch on Raspberry Pi computers where one would have to rely on PyCharm Community Edition being installed individually.




 