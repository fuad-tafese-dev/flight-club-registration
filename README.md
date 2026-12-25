# Flight Club Registration

This is a small Python script I wrote for my flight deals project. It asks for a user's first name, last name, and email in the terminal, asks them to type the email again to confirm it, and then saves the details to a Google Sheet through the Sheety API. Those registered users are the people who would get flight deal alerts.

I practiced validating user input with a loop and sending a POST request with an authorization header. The bearer token is read from an environment variable, so it is not written in the code.

## How to run it

```
pip install requests
python main.py
```

You need your own Sheety endpoint for your Google Sheet, and a `SHEETY_BEARER_TOKEN` environment variable if your Sheety project uses bearer authentication.

Fuad Tafese — github.com/fuad-tafese-dev
