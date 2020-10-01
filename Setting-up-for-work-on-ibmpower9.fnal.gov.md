Make sure you have an active Kerberos ticket.
Then, `ssh` to `tev.fnal.gov`.

On `tev`, use `srun` to access the Power9 node:

    srun --cpus-per-task=16   --unbuffered --pty -A numint --partition=ppc64  --gres=gpu:1 /bin/bash


On the power9 node, then source the setup script:

    source ~paterno/setup-power-environment.sh


In $TOPDIR, make a `build` directory. In that directory, setup a build using `cmake`:

    cmake -DCMAKE_MODULE_PATH="/data/${USER}/power/repos/gpuintegration/cubacpp/cmake/modules/" -DCUBA_DIR=$TOPDIR/cuba -DCMAKE_BUILD_TYPE=Release ../