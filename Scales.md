# Scales

## Introduction

Scales provide the power to Snake, for this reason they have been designed for ease of creation.
This page explains each of the components work and describes how to create them.
The complete structure of a scale usually looks like the following:

> scale\_name<br>
> |\_ \_\_init\_\_.py<br>
> |\_ commands.py<br>
> |\_ interface.py<br>
> |\_ upload.py<br>
> |\_ scale\_name.conf<br>
> setup.py<br>

## General

The only mandatory part of a scale is `__init__.py` which is used to describe everything about the scale (although without any components the scale will be useless).

### \_\_init\_\_.py

The template for `__init__.py`, see below:

```python
from snake.scale import scale


NAME = "demo"
VERSION = "1.0"

AUTHOR = "demo gods"
AUTHOR_EMAIL = "demo@gods.com"

DESCRIPTION = "a demo scale"

LICENSE = ""

URL = ""


__scale__ = scale(
    name=NAME,
    description=DESCRIPTION,
    version=VERSION,
    author=AUTHOR,
    supports=[
    ],
)
```

NOTE: The supports field is used to restrict the scale to a certain file type.
For example, the volatility scale is only useful to memory files hence the scale could be restricted as follows:

```python
from snake.scale import scale, FileType
[snip]
__scale__ = scale(
[snip]
    supports=[
      FileType.MEMORY
    ]
)
```

### setup.py

While not mandatory it is also recommended to provide the setuptools file `setup.py` as well to enable installation through pip.
Such a template for `setup.py` is below:

> Generally the only parts in `setup.py` that need changing are those in \<BRACKETS\>.

```python
from setuptools import setup

import <SCALE_NAME> as scale

setup(
    name="snake-{}".format(scale.NAME),
    version=scale.VERSION,
    packages=[
        "snake_{}".format(scale.NAME)
    ],
    package_dir={
        "snake_{}".format(scale.NAME): scale.NAME
    },
    install_requires=[
        "snake",
        <ANY_ADDITIONAL_PYTHON_REQUIREMENTS>
    ],

    entry_points={
        "snake.scales": [
            "{0} = snake_{0}".format(scale.NAME),
        ]
    },

    include_package_data=True,

    zip_safe=False,

    author=scale.AUTHOR,
    author_email=scale.AUTHOR_EMAIL,
    description=scale.DESCRIPTION,
    license=scale.LICENSE,
    url=scale.URL
)
```

## Commands

This component is used for executing commands on samples stored in Snake.
All command output is JSON and stored within Snake's database.
To create a command component, the file `commands.py` must exist in the scale's directory and subclass the `Commands` class.
For Snake to know which functions in the subclass are commands, they must follow a set prototype and be decorated with the `commands` decorator.
Below is an example that will provide SHA512 hashing support:

```python
import hashlib

from snake import scale


class Commands(scale.Commands):
    def check(self):  # Check is run on scale load and anytime a command is to be executed
        pass  # No checks required, this is all python...

    @scale.command({
        'info': 'calculates the sha512 hash for the file'
    })
    def sha512_digest(self, args, file, opts):
        sha512_hash = hashlib.sha512()
        with open(file.file_path, "rb") as f:
            for chunk in iter(lambda: f.read(4096), b""):
                sha512_hash.update(chunk)
        sha512_digest = sha512_hash.hexdigest()
        return {'sha512_digest': sha512_digest}
```

### Prototype

The prototype for a command function is as follow:

```python
def func(self, args, file, opts)
```

args - the arguments passed by the user as described in the `args` field of the `command` decorator.

file - the `FileStorage` object which provides the information required to execute commands on the file, such as its path.

opts - the dictionary passed to the `commands` decorator.

### Decorators

#### autorun

The `autorun` decorator is used to tell snake that the command should be run automatically on an uploaded file.

```python
[snip]
    @autorun
    @scale.command({
        'info': 'calculates the sha512 hash for the file'
    })
    def sha512_digest(self, args, file, opts):
[snip]
```

#### command

The `command` decorator is used to mark a function as a command.

```python
[snip]
from snake import fields
[snip]
    @scale.command({
        'args': {
            'rule': fields.Str(required=False)
        },
        'info': 'description about the command',
        'mime': 'application/x-dosexec'
    })
[snip]

```

args - any additional arguments required by the command, these could be mandatory or optional.

info - a description for the command.

mime - restrict the command to certain MIME types (currently only used by `autorun` decorator).

## Interface

This component is used for enabling Snake to interface with 3rd party application's APIs.
All command output is JSON but unlike commands the output is not stored in Snake's database.
Hence queries are effectively live.
To create an interface component, the file `interface.py` must exist in the scale's directory and subclass the `Interface` class.
For Snake to know which functions in the subclass are interface commands, they must follow a set prototype and be decorated with either `push` or  `pull`.
Below is a benign example (see the scales repository for real examples):

```python
import requests

from snake import config
from snake import error
from snake import scale

DEMO_API = config.scale_configs['demo']['demo_api']
HEADERS = {
    "User-Agent": config.constants.USER_AGENT
}

class Interface(scale.Interface):
    def check(self):
        if DEMO_API is None or DEMO_API == '':
            raise error.InterfaceError("config variable 'demo_api' has not been set")

    @scale.pull({
        'info': 'a demo pull command'
    })
    def info(self, args, file, opts):
        try:
            j = requests.get(DEMO_API + '/' + file.sha256_digest + '/info', headers=HEADERS).json()
        except requests.exceptions.RequestException:
            raise error.InterfaceError("failed to connect to Cuckoo")
        return json
```

### Prototype

The prototype for an interface function is as follow:

```python
def func(self, args, file, opts)
```

args - the arguments passed by the user as described in the `args` field of the `pull` or `push` decorator.

file - the `FileStorage` object which provides the information required to execute commands on the file, such as its path.

opts - the dictionary passed to the `pull` or `push` decorator.

### Decorators

#### pull

The `pull` decorator is used to get information from an API.

```python
[snip]
from snake import fields
[snip]
    @scale.pull({
        'args': {
            'rule': fields.Str(required=False)
        },
        'info': 'description about the command',
        'mime': 'application/x-dosexec'
    })
[snip]

```

args - any additional arguments required by the command, these could be mandatory or optional.

info - a description for the command.

mime - restrict the command to certain MIME types (currently unused).

#### push

The `push` decorator is used to post information to an API.

```python
[snip]
from snake import fields
[snip]
    @scale.push({
        'args': {
            'rule': fields.Str(required=False)
        },
        'info': 'description about the command',
        'mime': 'application/x-dosexec'
    })
[snip]

```

args - any additional arguments required by the command, these could be mandatory or optional.

info - a description for the command.

mime - restrict the command to certain MIME types (currently unused).

## Upload

This component is used to provide Snake with the ability to perform custom uploads.
To create an upload component, the file `upload.py` must exist in the scale's directory and subclass the `Upload` class.
Below is an example taken from the URL scale:

```python
from os import path

from urllib import parse
import cgi
import requests

from snake import config
from snake import error
from snake import fields
from snake import scale

PROXIES = {}
if config.snake_config['http_proxy']:
    PROXIES['http'] = config.snake_config['http_proxy']
if config.snake_config['https_proxy']:
    PROXIES['https'] = config.snake_config['https_proxy']

HEADERS = {
    "Accept-Encoding": "gzip, deflate",
    "User-Agent": config.constants.USER_AGENT
}


class Upload(scale.Upload):
    def arguments(self):
        return {
            'url': fields.Str(required=True)
        }

    def info(self):
        return "fetches files from arbitrary URLs and uploads them to Snake"

    def upload(self, args, working_dir):
        url_parser = parse.urlparse(args['url'])
        if not url_parser.scheme:
            url_parser = url_parser('http://' + args['url'])
        req = requests.get(url_parser.geturl(),
                           headers=HEADERS,
                           proxies=PROXIES,
                           stream=True,
                           timeout=300)
        if not req.status_code == requests.codes.ok:  # pylint: disable=no-member
            raise error.UploadError('HTTP Error: %s - %s' % (req.status_code, req.reason))

        name = None
        if 'Content-Disposition' in req.headers:
            _, params = cgi.parse_header(req.headers['Content-Disposition'])
            if 'filename' in params:
                name = params['filename']
        if not name:
            name = args['url'].split('/')[-1]
        with open(path.join(working_dir, name), 'wb') as f:
            for chunk in req.iter_content(chunk_size=4096):
                if chunk:
                    f.write(chunk)
        return name
```

### Functions

Unlike the other components an upload component can only provide one upload function it does no use decorators.
Instead, functions are used.

```python
def arguments(self)  # Any additional arguments required by the upload function, these could be mandatory or optional.
```

```python
def info(self)  # A description for the upload function.
```

```python
def upload(self, args, working_dir)   # The function to acquire the file for snake.
```

args - the arguments passed by the user as described in the `args` field of the `pull` or `push` decorator.

working\_dir - the directory to place the acquired file in, the name of the file is returned by the upload function.

## Additional

### Configuration File

Some scales are more complex than others and require variables, this is where the configuration file comes in.
It must be named as follows `<SCALE_NAME.conf>`, written in YAML and reside in the scale's folder.
In a scale it is access like so:

```python
from snake import config


config.scale_configs['SCALE_NAME']['var']:
```

### Formatting

JSON is not always the best format for a command.
Both `Commands` and `Interface` support the ability to provide additional formats for commands.
The currently supported formats are: plaintext, and markdown.
Very little work is required to add support, the function must be placed in the subclass and look like the following: `<FUNCTION_NAME>_<FORMAT>`.
Below is an example for the `sha512_digest` function.

```python
[snip]
    @staticmethod
    def sha512_digest_plaintext(json):
        return json['sha512_digest']
[snip]
```
