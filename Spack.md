# Installation
## Spack selbst installieren
1. spack herunterladen
   ```
   git clone https://github.com/christian-heusel/spack.git
   ```
2. Folgendes in die `~/.bashrc` legen:
   ```bash
   export SPACK_ROOT=/path/to/spack
   . $SPACK_ROOT/share/spack/setup-env.sh
   ```
3. to add the scratch-directory for building, find buildstage in `$SPACK_ROOT/etc/spack/defaults/config.yaml` and add `$SCRATCH`
   ```
   build_stage:
     - $SCRATCH
     - $tempdir/$user/spack-stage
     - ~/.spack/stage
   ```

# Spack auf dem NSCC Cluster
## binutils
Wenn man mit einem neueren `gcc` (z.B. 9.2 / 8.2) etwas compilen möchte braucht man eine neuere Version der `binutils`
```
module load /app/modules/dev-gnu/binutils/2.26
```
## usage of system packages
Some packages might not compile on the cluster (for example cuda). One can use the system package by specifying it in:
`spack/etc/defaults/packages.yaml`