# Back-End-Development-Pictures Lab

Flask microservice that stores and serves pictures of the band's past events.

## Environment Setup

1.  Create the repository from the template with **Use this template**: https://github.com/ibm-developer-skills-network/luggb-Back-End-Development-Pictures
2.  Name it `Back-End-Development-Pictures` and make it **Public**
3.  Clone git repo: `git clone https://github.com/Luis3Fernando/Back-End-Development-Pictures.git`
4.  Get into the directory by `cd Back-End-Development-Pictures`
5.  Run the setup script `bash ./bin/setup.sh`. A successful run ends with:

    ```
    ****************************************
     Capstone Environment Setup Complete
    ****************************************
    ```

6.  Create the virtual environment `python3.9 -m venv ~/backend-pictures-venv`
7.  Activate it `source ~/backend-pictures-venv/bin/activate`
8.  Verify it with `which python` and `python --version` (Python 3.9.x):

9.  Install requirements `pip install -r requirements.txt`

## Run and test the service

1.  Run the server `flask run --reload --debugger`
2.  Test it: `curl -X GET -i -w '\n' localhost:5000/health`
3.  Run the tests `pytest -v`

## Endpoints

1.  `GET /health` and `GET /count`
2.  `GET /picture` and `POST /picture`
3.  `GET`, `PUT` and `DELETE /picture/<id>`
