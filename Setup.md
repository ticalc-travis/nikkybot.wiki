(WIP; currently incomplete)

# Introduction

This is an attempt to make a (very) rough set of notes of the steps needed to get NikkyBot set up and running in some form on a GNU/Linux distro, from scratch. This set of instructions was developed from a default installation of Ubuntu 16.04.2 in VirtualBox. Adjustments may be needed for other distros.

The procedure unfortunately isn't currently very friendly or simple. This list assumes familiarity with *nix systems, and some hacking/modifications on the NikkyBot source files will be needed.

# System setup

These steps are assumed to be performed from a user account named “nikkybot” with sudo access.

# Installing basic development tools

    $ sudo apt-get install -y git

(Optional: Install an alternative Python shell such as IPython to make interactive testing/hacking easier.)

# Installing NikkyBot dependencies

    $ sudo apt-get install -y postgresql-9.5 python-psycopg2 python-twisted

# Setting up PostgreSQL

The “nikkybot” role will be used to manage the DB as a normal system user:

    $ sudo -u postgres createuser -d -r nikkybot

The “markovmix” role will be used by NikkyBot itself to access the DB:

    $ createuser markovmix

Create the DB:

    $ createdb markovmix

Edit /etc/postgresql/9.5/main/pg_hba.conf. On the line after the comment ‘"local" is for Unix domain socket connections only’, replace “peer” at the end with “peer map=default”. This will define a default user map for allowing NikkyBot running under the “nikkybot” system user to connect to the DB as role “markovmix”.

Edit /etc/postgresql/9.5/main/pg_ident.conf. At the bottom of the file add the line:

    default nikkybot markovmix

to set up the user map.

Update Postgres with the configuration changes:

    $ sudo systemctl reload postgresql.service

Test DB access for “nikkybot” system user:

    $ psql markovmix nikkybot

A psql prompt should appear if successful (press Ctrl-D or use the command “\q” to quit psql)

Test DB access for “markovmix” role as above:

    $ psql markovmix markovmix

# Prepare NikkyBot

Get the NikkyBot files:

    $ git clone https://github.com/ticalc-travis/nikkybot.git

# Rudimentary test of the Markov/AI engine (optional)

    $ cd nikkybot

Start a Python shell (e.g. ‘python’ or ‘ipython’ commands) and try the following lines:

    import nikkyai
    n = nikkyai.NikkyAI(debug=False)
    m = n.markov
    m.add_markov_rows(m.make_markov_rows("Hello! I am NikkyBot!"))
    n.markov_forward(('I',))

This adds the sentence “Hello! I am NikkyBot!” to the Markov chain corpus and makes the bot complete part of it. If everything goes well, none of the lines except the last should output any messages, and the last line should result in the output “I am NikkyBot!” (assuming it was not trained on any other text yet).

If this test succeeds, this means that DB access is working and the Markov data is successfully being stored and retrieved.

{{{ TODO: Cover populating Markov data, configuring IRC bot, connecting to IRC, etc. }}}

More to come hopefully some day.…
