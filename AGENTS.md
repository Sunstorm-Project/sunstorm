# Sunstorm repository instructions

Before editing, open and follow `../sunstorm-engineering/AGENTS.md` (relative to this file's directory). If the sibling checkout is absent, read AGENTS.md on the default branch of the [shared engineering repo](https://github.com/Sunstorm-Project/sunstorm-engineering). If both are unavailable, report the missing rules before changing build, installer trust or release behavior.

Start with `README.md`, `DEPENDENCIES` and `solpkg-repo.conf` for distribution and consumer configuration. Trace the package-producing workflow in `sst-build-pipeline` before changing release behavior. For catalog changes, verify dependency closure and the affected package lookup using spm on Solaris 7 SPARC.
