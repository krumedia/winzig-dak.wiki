archive-setup.sh
================
Uses `archive.conf` to setup the files/directories and configurations for running a repository-server.

archive-queue.sh
================
Queues Packages uploaded to `$incoming_dir` through `$queue_dir/unjected` to `$queue_dir/accepted` or `$queue_dir/rejected/`

checks
------
* symlink-attack
* plausible filesizes
* gpg-signature
* builder-signature of deb-files
* md5sums
* distribution-support
* architecture-support
* exact one architecture except `source` or `all` (we need to find a correct pool)
     Prüfung auf symlink-attack (*.changes-Datei ist symlink)
    Prüfung auf size (*.changes-Datei nicht größer als 100kB)
    gpg-signature
        Prüfung auf gültige clearsign-gpg-signatur der *.changes, z.B. mittels (export FILE=example.changes && gpg --clearsign ${FILE} && rm ${FILE} && mv ${FILE}{.asc,})
        signaturlose *.archive-Datei aus *.changes erzeugen, d.h. *.archive ist jetzt identisch mit ursprünglich unsignierter *.changes + ein SignedBy:-Header
    Prüfung auf "builder"-dpkg-signatur aller *.deb-Dateien, falls "$use_dpkg_sig" != yes, z.B. mit dpkg-sig -k 282CBFF9 -s builder example.changes erzeugt (ACHTUNG! Das zerstört ggf. die md5sums in der *changes-Datei).
    Dateien nach $queue_dir/unchecked verschieben
    Prüfung auf md5-sums der Dateien
    Prüfung, ob Distribution unterstützt. ($suite_list bzw. $suite_alias)
    Prüfung, ob angegebene Architekturen in der gegebenen Distribution unterstützt. (arch_list_{$suite})
    Prüfung, ob genau eine Architektur außer source und all angegeben ist. (andernfalls ist keine Zuordnung an einen Pool möglich)
    Dateien nach $queue_dir/accepted verschieben.


archive-install.sh
==================

moves the accepted packages into the corresponding pool-location and triggeres the reindexing.

archive-changes-list.sh
=======================
Usually triggered by archive-install.sh. Collects all changes-files in all pools and writes them into the cache.

archive-reindex-files.sh
========================
Usually triggered by archive-install.sh. Collects all files into file-list caches necessary for archive-reindex-meta

archive-reindex-meta.sh
=======================
Here we go for the main-work. This script calls `apt-ftparchive generate` with the previously by `archive-setup.sh` created `apt-archive.conf`

archive-mirror-push.sh
======================
pushes the repository via rsync to the configured servers.

archive-trigger.sh
==================
Unused. Planned to be executed by incron.

archive-obsolete.sh
===================
delete obsolete packages. WARNING: this has maybe a bug and deletes all versions of a distributions if there is a newer one available in another one (does only affect 'all'?)