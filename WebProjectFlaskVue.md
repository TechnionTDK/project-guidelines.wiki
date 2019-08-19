# Developing a Web Project using Vue.js and Flask
We followed this tutorial: https://testdriven.io/blog/developing-a-single-page-app-with-flask-and-vuejs/

Some important notes:
- To activate a python environment in Windows use: env/Scripts/activate.bat [ref](https://docs.python.org/3/tutorial/venv.html).
- We had many problems with npm as the package manager. Eventually we worked with yarn and it works like a charm. Had to installed yarn (with installer).
- Do not use 'vue create client' with Git Bash since it does not support interactive mode. Use 'cmd'.
- We got weird errors from the linter. We had to modify an entry in package.json to the following:
```
"extends": [
      "plugin:vue/essential",
      "eslint:recommended"
    ],
```
It is related to the babel config that we choose in the skeleton step.