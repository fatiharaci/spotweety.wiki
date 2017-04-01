from twython import Twython

APP_KEY = 'xs7C6V3V85dQ...'
APP_SECRET='3XEvw8qPwyZa....'

twitter = Twython(APP_KEY, APP_SECRET, oauth_version=2)
ACCESS_TOKEN = twitter.obtain_access_token()

ACCESS_TOKEN

twitter = Twython(APP_KEY, access_token=ACCESS_TOKEN)

twitter.search(q='fatih')