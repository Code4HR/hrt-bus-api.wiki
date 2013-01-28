### Web App

_Let's try to ditch the Heroku tools and do this with just Python and Flask, which should be much easier._

Loosely follow this guide: https://devcenter.heroku.com/articles/python

1. Install Python 2.7 and Virtualenv. See this [guide](http://docs.python-guide.org/en/latest/starting/install/osx/) for guidance.

2. Install the [Heroku Toolbelt](https://toolbelt.heroku.com/) on your local workstation.

3. Install Flask
```
pip install Flask
```

3. Fork this repo and check it out on your local machine.

4. Create a file named `.env` in the root of the repo and give it the following content.
```
MONGO_URI=mongodb://hrt_web_app:cfa@ds045897.mongolab.com:45897/hrt
```

5. In the top level directory, create a Virtualenv (v0.7):
```
virtualenv venv --distribute
```

6. Activate the new environment
```
source venv/bin/activate
```

7. Run the app!
```
foreman start
```