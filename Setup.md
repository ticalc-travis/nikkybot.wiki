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

Start a Python shell (e.g. “python” or “ipython” commands) and try the following lines:

    import nikkyai
    n = nikkyai.NikkyAI(debug=False)
    m = n.markov
    m.add_markov_rows(m.make_markov_rows("Hello! I am NikkyBot!"))
    n.markov_forward(('I',))

This adds the sentence “Hello! I am NikkyBot!” to the Markov chain corpus and makes the bot complete part of it. If everything goes well, none of the lines except the last should output any messages, and the last line should result in the output “I am NikkyBot!” (assuming it was not trained on any other text yet).

If this test succeeds, this means that DB access is working and the Markov data is successfully being stored and retrieved.

# Training the chat data

The “train.py” script can be used to load the bot with text to use to generate its chat output. It takes a personality name and reads lines of text from standard input. Each line of text starts with a “nickname” in angle brackets, followed by the text “spoken” by that nickname. The format is a bit like an online chat log, since the bot was made for IRC.

Each personality is trained separately. The personalities are configured in the _personalitiesrc.py_ file. The _personality\_regexes_ dictionary in this file defines a list of regular expressions which determine what each personality's nicknames should be. During training, each input line's speaker nickname will be checked against the nickname regular expressions for the personality being trained. If any of the regular expressions match the speaker nickname, the text on the line will be considered as having been spoken by the person the personality is trying to mimic. The personality will thus be trained with the content of the spoken text so that it can output responses based on this content.

If the speaker nickname does not match the personality's nicknames, it will be processed as contextual data, which may be used to try to find more relevant output responses based on keywords that seem to be contextually similar.

Blank lines, or those otherwise not following the expected “<speaker name> spoken text” format, can be used in the input to contextually separate groups of spoken lines. Contextual data will be kept separate between such separating lines, but the content of the lines will otherwise be ignored. Each group of consecutive lines that are “spoken” by the personality will be trained as a single chunk of speech and will also be delimited by either these lines or by lines spoken by nicknames other than the personality's.

The primary personality is “nikky”. An example of training input for the “nikky” personality looks like this:

    <nickname> This is a line of text spoken by “nickname”.
    <nikky> This is spoken by “nikky”.
    <nikky> These lines will be fed into the nikky personality for training
    <someone_else> Somebody else talking
    <nikky> Another line of “nikky” corpus data to train

    <some_dude> This is an entirely different conversation
    <some_dude> It has nothing to do with the above lines
    <some_dude> So there's a blank line to let the training program know
    <nikky> Hi, I'm back!

This input can be saved to a file or generated by another program and piped to train.py. For instance, if it resides in the file “train.txt” in the current directory, then it can be used to train the “nikky” personality like this:

    ./train.py nikky < train.txt

On each run of train.py, the input will be processed and added to the personality's existing knowledge from previous runs. To wipe the personality clean and start training over with a brand new set of input, include the “-r” or “--reset” option:

    ./train.py nikky -r < train.txt

{{{ TODO: Cover populating Markov data, configuring IRC bot, connecting to IRC, etc. }}}

More to come hopefully some day.…
