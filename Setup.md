### Web App

Loosely follow this guide: https://devcenter.heroku.com/articles/python

1. Install Python 2.7 and Virtualenv. See this [guide](http://docs.python-guide.org/en/latest/starting/install/osx/) for guidance.

2. Install the [Heroku Toolbelt](https://toolbelt.heroku.com/) on your local workstation.

3. Fork this repo and check it out on your local machine.

4. Create a file named `.env` in the root of the repo and give it the following content.
```
MONGO_URI=mongodb://hrt_web_app:cfa@ds045897.mongolab.com:45897/hrt
```

5. In the top level directory, create a Virtualenv (v0.7):
```
$ virtualenv venv --distribute
New python executable in venv/bin/python
Installing distribute...............done.
Installing pip...............done.
```

6. Activate the new environment
```
$ source venv/bin/activate
```

7. Run the app!
```
$ foreman start
09:17:46     web.1  | started with pid 80875
09:17:46     web.1  |  * Running on http://0.0.0.0:5000/
```