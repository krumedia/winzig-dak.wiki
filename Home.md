Installation
============

Edit `archive.conf` and run `./archive-setup.sh`

archive.conf Variables
----------------------
| Variable | Usage | Example |
| -------- | ----- | ------- |
| `archive_name` | The name of the archive (will be propagated) | winzig-dak Example Archive |
| `archive_url` | The public url of the archive | update.example.com |
| `archive_version` | The version of the archive | 1.0 |
| `archive_maint` | The email-address of the maintainer | maintainer@example.com |
| `archive_owner` | The local POSIX-account user for new files | winzig-dak |
| `archive_group` | The local POSIX-group for new files | winzig-dak |
| `archive_perms` | The permissions for new files | 644 |
| `archive_perms_dir` | The permissions for new directories | 755 |
| `archive_keyid` | The id of the gpg-key to use for signing | 0x1234567
| `archive_keyrings` | TODO | |
| `archive_push_mirrors` | rsync ssh-destinations for pushing a clone of this repository | ssh-dest:/target/dir |
| `debian_archive` | the destination of a debian-archive for cloning upstream-packages (must be ftp) | ftp://ftp.debian.org/debian/ |
| `srv_dir` | the root-directory for all operations | /var/lib/winzig-dak |
| `cache_dir` | the cache-directory | $srv_dir/cache |
| `queue_dir` | the queue-directory | $srv_dir/queue |
| `incoming_dir` | the directory where new packages are placed | $srv_dir/ftp/incoming |
| `archive_dir` | the directory where the archive is built | $srv_dir/ftp/debian |
| `pool_dir` | the directory for the pools | $archive_dir/pool |
| `indices_dir` | the directory for the indices | $archive_dir/indices |
| `dists_dir` | the directory for dist-informations | $archive_dir/dists |
| `obsolete_dir` | the directory where obsolete packages will be moved (disabled atm, they will be deleted) | $archive_dir/obsolete |
| `log_dir` | the directory for logfiles (we have logs?) | /var/log/winzig-dak/ |
| `apt_config` | the name of the file for apt-configuration | apt-archive.conf |
| `section_list` | a space separated list of all available sections | main contrib non-free |
| `suite_list` | a space separated list of all available distributions | jessie stretch sid experimental |
| `arch_list_*` | a space separated list of all available architectures for each distribution | arch_list_jessie="source all amd64" |