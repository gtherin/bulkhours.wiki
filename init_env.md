[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description
Initialize the environment of the user.


### Signature
```python
init_env(packages=None, email=None, subject=None, notebook_id=None, database=None, 
         openai_token=None, huggingface_token=None, packages=None, **kwargs)
```

### Parameters
* **email**: email of the student/teacher
* **subject**: subject of the course. Recommended to be unique for one entire subject
* **notebook_id**: id of the current notenook. Recommended to be unique per notebook
* **database**: database variable is used to configure the evaluation database
> * A simple string pointing to a file. With this solution, users should deal with separating informations between students and teachers
Examples:
```python
# This file will be loaded from the bulkhours package
database ="data/cache/course2.json"

# This file will be loaded from the server absolute path
database ="/content/mydatabase.json"
```
> * A string with an identifier token. This token gives you access to: a real-time database (with id check), api to openai, huggingface, etc.
 As this solution might generate reasonable costs, you should contact bulkhours@guydegnol.net to get a token.
```python
database = "bkloud@SUBJECT/teacher::eNq-XXXXXXXXXXXHXXXXX-L29tB"
database = "bkloud@SUBJECT/CLASSROOM_student::eNq-XXXXXXXXXXXHXXXXX-9tB"
```
> * A dict of config information. Only firestore config are functional for the moment. Examples:
```python
database = {
    "type": "service_account", 
    ..., 
    "universe_domain": "googleapis.com"
           }
```

* **openai_token**: to activate openai functionalities [chatgpt, dall-e]
* **huggingface_token**: to activate huggingface functionalities [chatgpt, dall-e]
* **packages**: packages to to be installed from pip or apt-get

[[Source code]](https://github.com/guydegnol/bulkhours/blob/09cbce81b80bf772053347399089c836e7f89377/bulkhours/core/logins.py)

### Examples
```python
    bulkhours.init_env(
        email="the.lordoflight@got.grrm",  # Email of the teacher
        subject="bulkhours_sessions",      # Recommended to be unique for one entire subject
        notebook_id="course_edition_nb",   # Recommended to be unique per notebook (id of the current notenook)
        database="data/cache/course2.json" # Database file
                      )
```
