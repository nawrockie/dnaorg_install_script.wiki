# **initial checkout**

dnaorg_install_script depends on dnaorg_scripts, also at github. To
clone a dnaorg_install_script for the first time, and get it set up:

```bash
   $ git clone https://github.com/nawrockie/dnaorg_install_script.git
   $ git clone https://github.com/nawrockie/dnaorg_scripts.git
```

Which will get you the stable master branch of both packages. To do
development on these branches, checkout the develop branches:
```bash
   $ cd dnaorg_install_script
   $ git checkout develop
   $ cd ../dnaorg_scripts
   $ git checkout develop
```

If you want to develop dnaorg_scripts, it's probably worth reading the
wiki for that page:

https://github.com/nawrockie/dnaorg_scripts/wiki

For information about our git workflow, read on.

# **git workflow**

For information about the git workflow that dnaorg_install_script uses, see the wiki page for a similar github repo: esl-fetch-cds at: 

https://github.com/nawrockie/esl-fetch-cds/wiki

The instructions on that page also pertain to dnaorg_install_script,
just replace esl-fetch-cds with dnaorg_install_script and Bio-Easel
with dnaorg_scripts.

-------------------------
The text above was borrowed and modified with permission from Sean Eddy, from the HMMER github repository.
