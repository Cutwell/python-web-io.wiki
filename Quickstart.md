# Quickstart
```
$ export FLASK_SECRET_KEY="someSecureSecretKey"
$ python_web_io .\example.py
```
* Create a `.envrc` file, setting `FLASK_SECRET_KEY` as per [`python_web_io/.envrc.example`](https://github.com/Cutwell/python-web-io/blob/main/python_web_io/.envrc.example).
* Try running the [`example.py`](https://github.com/Cutwell/python-web-io/blob/main/python_web_io/example.py) script using `python_web_io example.py`.

|Argument|||
|:---:|:---:|:---:|
|`"example.py"`|Optional|Specify the file path for the app Python script / entrypoint.|
|`--debug`|Optional|Run the Flask server with debug output enabled.|