# Deployment

- git clone or download from [here](https://github.com/epu-ntua/anonymizer2)
- create a virtual environment
- Install requirements: `pip install requirements.txt`
- Create a superuser: `python manage.py createsuperuser`
- Start the development server: `python manage.py runserver` 
- Login to the interface with the account you created



# API

#### Endpoint URL
\<server url\>: anonymizer/api/\<secret key\>/\<parameters\>
- secret key: The secret access key generated for the user through the Anonymiser’s user interface.
- parameters: Parameters for the data to be returned, including limit, offset, filters on properties and count.