# ORI Quickstart

*Welcome! We're excited that you want to use ORI. Here are some steps to get started.*

1. Download source and build binary.

    ```
    git clone git@github.com:orifs/ori.git

    cd ori
    scons
    sudo scons install
    ```

### Common Commands

2. Make a new file system.
    ```
    ori newfs <name-of-fs>
    ```

3. Mount new file system. This will make it reachable.
    ```
    orifs <name-of-fs> <local-dir>
    ```

4. Save current file system for safe keeping. This should be done inside the previous local dir.
    ```
    <add files, edit files...>
    ori snapshot <version-name>
    ```

5. List saved versions of file system.
    ```
    ori log
    ```

6. Unmount file system **before** shutting down computer. An alternative to umount is 'fusermount -uz'.
    ```
    umount <mount-point>
    ```

7. Revert back to past version of file-system.
    ```
    ori log
    ori checkout <commit-hash>

    // to return to latest version
    ori checkout <top-hash>
    ```

8. List all commands
    ```
    ori help
    ```

### Advanced Commands

* Clone file-system from remote.
    ```
    ori replicate <user@host>:<file-system-name>
    orifs <file-system-name> <local-dir>
    ```

* Make a new branch (like git branch).
    ```
    ori branch <branch-name>
    ```

* Change working branch. *Ori checkout applies the changes.*
    ```
    ori branch <branch-name>
    ori log
    ori checkout <commit-id>
    ```

* Configure peer-to-peer synchronization.
    ```
    orisync init
    ```

* Register ori file-system directory as an 'exportable' branch. This directory and it's full history will be importable to other ori file-systems. *Experimental*
    ```
    ori export <dir> <branch-name>
    ```

* Import ori file-system as directory in current file-system. *Experimental*
    ```
    ori import <source-fs> <branch-name> <local-dir>
    ```

### Debuging Commands

*These should be executed in your ~/.ori/\<file-system>/ directory.*

* Check the health of the file-system.
    ```
    oridbg verify
    ```

* List all stored objects for this file-system.
    ```
    oridbg listobj
    ```

* Print an object.
    ```
    oridbg catobj <obj-hash>
    ```

* Rebuild packfile index. Rebuild table describing where objs are stored.
    ```
    oridbg rebuildindex
    ```

* Rebuild reference count. Rebuild table that counts the number of times an obj is referenced.
    ```
    oridbg rebuildrefs
    ```

* View file-system statistics.
    ```
    oridbg stats
    ```

