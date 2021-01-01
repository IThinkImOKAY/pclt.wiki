Welcome to the PCLT wiki.

- Check out the [PCLT PyPI page](https://pypi.org/project/pclt/)

- Take a look at the [PCLT source code](https://github.com/ilikepyt/pclt)

# Installing PCLT

    pip3 install pclt

# Upgrading PCLT

    pip3 install --upgrade pclt

# Usage

There are three options that are available after installing PCLT:

- "download" for downloading files

- "pprint" for pretty-printing files

- "removefile" for removing files

## Downloading Files

    download -u <link> -n <file name>

Example:

    download -u https://i.imgur.com/nOmxB6z.jpg -n image.png

## Pretty-printing Files

    pprint -f <file>

Example:

    pprint -f example.json

You can also forward the result to a file:

    pprint -f example.json > test.json

# Removing Files

    removefile -f <file>

Example:

    removefile -f main.py