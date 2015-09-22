Usage
=====

1. Read everything you can find about debian-repository-management on the web
1. Read everything you can find about gpg-signing debian-packages and repositories on the web
1. Forget two third of what you read because it's wrong
1. build some debian-packages
1. Read [Installation]
1. Read [Scripts]
1. copy some files to `incoming_dir`
1. exec `./archive-queue.sh && ./archive-install.sh`
1. edit your client apt-sources.list to get access to `archive_dir`
1. update your client