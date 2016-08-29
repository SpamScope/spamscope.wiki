## System packages
This is a guide for a complete installation of SpamScope.

The first step is install all requirements and tools that SpamScope use to analyze every mail.

For **Debian** system:

```
apt-get -yqq update
apt-get -yqq install cmake libffi-dev libfuzzy-dev libxml2-dev libxslt1-dev libyaml-dev p7zip-full python-dev python-pip unrar-free unzip zlib1g-dev
```

SpamScope automatically extracts attachments from mail and unzip (unrar, ...) the archives, so it use `unrar-free, unzip, p7zip-full`.

## Leiningen
SpamScope use [streamparse](https://github.com/Parsely/streamparse) project, that use [Leiningen](http://leiningen.org/) to use [Clojure](http://clojure.org/).

With Clojure you can define Apache Storm topologies.

```
wget https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein -O /opt/lein
chmod 755 /opt/lein
ln -s /opt/lein /usr/local/bin/lein
lein version
```

Clone repository

```
git clone https://github.com/SpamScope/spamscope.git
```

Install requirements in file `requirements.txt` with `python-pip`:

```
pip install -r requirements.txt
```

There is another requirement: [Faup](https://github.com/stricaud/faup). Install `faup` tool and then python library with:

```
python setup.py install
```