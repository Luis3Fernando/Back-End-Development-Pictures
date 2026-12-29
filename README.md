# Back-End Development: Pictures Service

Flask microservice that stores and serves pictures of the band's past events.

## Environment Setup

1. Create the repository from the template with **Use this template** (not Fork), name it **Back-End-Development-Pictures** and make it **Public**:
   https://github.com/ibm-developer-skills-network/luggb-Back-End-Development-Pictures

2. Clone the repository and run `bin/setup.sh`:

        git clone https://github.com/Luis3Fernando/Back-End-Development-Pictures.git
        cd Back-End-Development-Pictures
        bash ./bin/setup.sh

   A successful run ends with `Capstone Environment Setup Complete`.

3. Create and activate the virtual environment `backend-pictures-venv`:

        python3.9 -m venv ~/backend-pictures-venv
        source ~/backend-pictures-venv/bin/activate
        pip install -r requirements.txt

4. Check the version with `python --version`. Python 3.9.x is required.

## Run and test

        flask run --reload --debugger
        pytest -v

## Endpoints

- GET /health and GET /count
- GET /picture and POST /picture
- GET, PUT and DELETE /picture/{id}
