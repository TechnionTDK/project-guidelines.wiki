# Working with Python Projects
Here is one possible workflow that we find effective.
- Install the [latest Python](https://www.python.org/downloads/).
- Create a directory for your project.
- Create a virtual environment within the project, [see here](https://docs.python.org/3/tutorial/venv.html).
  - Activate your environment
  - Install the packages you need using pip.
  - Create file requirements.text with the dependencies (update the file when new packages are installed).
- When you are ready, upload your project to pypi.org! [see here](https://packaging.python.org/tutorials/packaging-projects/).
  - Note: for upgrades you may need to add --skip-existing to twine as explained [here](https://stackoverflow.com/questions/52016336/how-to-upload-new-versions-of-project-to-pypi-with-twine).

Notes:
- All commands above are executed using the command line (on Windows we use Git bash, which is part of Git for Windows).
- To develop using an IDE (e.g., PyCharm), open the project directory from the IDE while setting the virtual environment you have created.