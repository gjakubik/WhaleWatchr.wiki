I'm not sure if this is complete so lmk if it doesn't work but here are the steps you will need to boot up the server.

1. Clone the repo
2. activate a virtual environment. I am doing this in Python3.9.1 so anything around there is best but it (probably) doesn't have to be exact
3. Install the necessary packages with `pip install -r requirements.txt`
4. Run the server with `.\runserver.sh` ( a lil shortcut I made)

Some important notes:
This is only going to be useful if you run it on the db.cse.nd.edu machine since that is where the database is stored.
