andrewrothstein.prometheus-alertmanager
=========
[![Build Status](https://travis-ci.org/andrewrothstein/ansible-prometheus-alertmanager.svg?branch=master)](https://travis-ci.org/andrewrothstein/ansible-prometheus-alertmanager)

Installs the [Prometheus Alert Manager](https://github.com/prometheus/alertmanager).

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.prometheus_alertmanager
  src: https://github.com/andrewrothstein/ansible-prometheus_alertmanager.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-prometheus_alertmanager/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.prometheus_alertmanager
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.prometheus-alertmanager
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
