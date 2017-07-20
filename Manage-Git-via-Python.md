* To generate TOC: 
   * read: https://stackoverflow.com/questions/9721944/automatic-toc-in-github-flavoured-markdown
   * use Python script: https://github.com/amaiorano/md-to-toc

The content is solely comprised of notes or quoting Wiki, Stack Overflow and other on-line resources, i.e. it's not orginal.

# Introduction to Content Version (Revision) Controlling

## Dictionary (Terms)

### Revision Control System (RCS) (also known as "Version Control")
* Revision Control System (RCS) interchangeably can be named a "Version Control" system
* It is an early version control system (**VCS**). Most commonly run as stand-alone applications, but revision control is also embedded in various types of software such as:
   * word processors
   * spreadsheets, 
   * collaborative web docs
   * various **content** management systems (CMS)
* RCS stores the latest version and backward deltas for fastest access to the trunk **tip** compared to SCCS and an improved user interface, at the cost of slow branch **tip** access and missing support for included/excluded deltas.

### Source Code Control System (SCCS) 
* SCCS is a part of UNIX; based on interleaved deltas, can construct versions as arbitrary sets of revisions. Extracting an arbitrary version takes essentially the same time and is thus more useful in environments that rely heavily on branching and merging with multiple "current" and identical versions.
* Most UNIX versions include a version of SCCS, which, however, is often no longer actively developed.
* **Bitkeeper** and **TeamWare** use the SCCS file format internally and can be considered successors to SCCS

### Version Control System (VCS)

* Revision Control System (RCS) is an early version control system (VCS).

#### Distributed Revision Control System DVCS (also known as DRCS)

Distributed version control, also known as distributed revision control or decentralized version control, allows many software developers to work on a given project without requiring them to share a common network. The software revisions are stored in a distributed revision control system (DRCS), also known as a distributed version control system (DVCS).

## Contemporary VCS systems

* As Internet opened its path through the world, **third** generation of these tools emerged providing a **decentralized** version control system, allowing users to keep their revisions in multiple machines, while contributing to the same project. In this generation there are:
   * Git, 
   * Arch tools (Bazaar, ArX), 
   * BitKeeper, (**OBSOLETE??**)
   * Mercurial, 
   * Monotone, 
   * and many others 
* as the third generation of VCS software tools.

## Versioning file systems

* From: https://en.wikipedia.org/wiki/Versioning_file_system
* git implementation documents call git a "content addressable filesystem with a VCS user interface written on top of it."

### Journaling file system

* A journaling file system is a file system that keeps track of changes not yet committed to the file system's main part by recording the intentions of such changes in a data structure known as a "journal", which is usually a circular log.

# Git (a variant of DVCS)

## Implementations

* The **libgit2** implementation of Git is an ANSI C software library with no other dependencies, which can be built on multiple platforms including Windows, Linux, macOS, and BSD. It has **bindings** for many programming languages, including Ruby, Python, and Haskell.
* The **Dulwich** implementation of Git is a pure Python software component for Python 2.
* The JGit implementation of Git is a pure Java software library, designed to be embedded in any Java application. JGit is used in the Gerrit code review tool and in EGit, a Git client for the Eclipse IDE.
* JS-Git is a JavaScript implementation of a subset of Git.

## Manage Git via Python 

* use `sh` module for not just `git` (e.g. GitPython module) but most command-line utilities that need to be used from Python code. Link:  amoffat.github.io/sh 
* Literature:
   * https://stackoverflow.com/questions/1456269/python-git-module-experiences

### GitPython

* GitPython does a good job of **abstracting** the command line tools so that you do not need to use **subprocess** 
* a **wrapper** on the underlying git tools
* GitPython currently is the easiest to use. It supports wrapping of many git plumbing commands and has pluggable object database (Dulwich being one of them), and if a command isn't implemented, provides an easy api for shelling out to the command line.

#### Legit

* This a wrapper that makes use of GitPython.
* Link to source code: https://github.com/kennethreitz/legit/blob/develop/legit/scm.py

### Dulwich

Link: https://www.dulwich.io/

* Dulwich is a pure-Python implementation of the Git file formats and protocols.
* The project is named after the village in which Mr. and Mrs. Git live in the Monty Python sketch.
* Note that Dulwich nowadays also has a `dulwich.porcelain` module, which provides higher-level operations. Link: https://www.dulwich.io/apidocs/dulwich.porcelain.html
* Maybe it helps, but Bazaar and Mercurial are both using Dulwich for their Git interoperability.

#### Gittle

* Gittle is a high-level wrapper around Dulwich. It's rather easy to use.
* Links:
   * https://stackoverflow.com/questions/5350518/is-there-implementation-of-git-in-pure-python

### StGit

* Also, StGit looks interesting, but I would need the functionality extracted into a separate module and do not want wait for that to happen right now.
* StGit is a Python application providing similar functionality to Quilt (i.e. pushing/popping patches to/from a stack) on top of Git.  These operations are performed using Git commands and the patches are stored as Git commit objects, allowing easy merging of the StGit patches into other repositories using standard Git functionality. StGit is licensed under the GNU General Public License.
* Note that StGit is not an **SCM** interface on top of Git and it expects a previously initialized Git repository. For standard SCM operations, either use plain Git commands or the Cogito tool.

### `subprocess` module

* In (much) less time than I spent trying to get the three modules above working, I managed to get git commands working via the subprocess module, e.g.:

~~~ python
def gitAdd(fileName, repoDir):
    cmd = ['git', 'add', fileName]
    p = subprocess.Popen(cmd, cwd=repoDir)
    p.wait()

gitAdd('exampleFile.txt', '/usr/local/example_git_repo_dir')
~~~
 
### PyGit2

* I'd recommend **pygit2** - it uses the excellent **libgit2** bindings
* Stay away from this combination if you ever plan on clients using cygwin. pygit2 is a wrapper for libgit2 and libgit2 has dropped all cygwin support. The comment I got from one of the dev's, "You can try, but it be a miracle if it builds" beautiful API, yes, but half my clients are cygwin therefore I can't use it. Probably going to GitPython.


### GitPython versus Dulwich

* GitPython uses git by calling it as a **subprocess**. But I'm working in an environment in which I am not allowed to create new processes (computer cluster) and therefore using GitPython doesn't work - it raises an exception. A pure python implementation can help in that it would **not** require a new process.

# Other Version Control Systems (VCS) tools associated with Python

## Mercurial

* https://en.wikipedia.org/wiki/Mercurial
* Mercurial, a cross-platform, distributed revision-control tool for software developers, is mainly implemented using the Python programming language, but includes a binary diff implementation written in C.
* The Linux kernel project decided to use Git rather than Mercurial, but Mercurial is now used by many other projects (see below). "Git vs. Mercurial" has become one of the holy wars of hacker culture.

## pyvcs - A minimal VCS abstraction layer for Python

* `pyvcs` is a minimal VCS abstraction layer for Python.
* It's goals are to provide as much functionality as is necessary, and no further.  
* It doesn't try to abstract every layer or feature of a VCS, just what's necessary to build a code browsing UI.
* Currently supported VCS backends are:

    * Mercurial
    * Git
    * Subversion
    * Bazaar

## Bazzar 

* GNU Bazaar (formerly Bazaar-NG, command line tool bzr) is a distributed and client–server revision control system sponsored by Canonical.
* Bazaar can be used by a single developer working on multiple branches of local content, or by teams collaborating across a network.
* Bazaar is written in the Python programming language, with packages for major GNU/Linux distributions, Mac OS X and Microsoft Windows. Bazaar is free software and part of the GNU Project.

