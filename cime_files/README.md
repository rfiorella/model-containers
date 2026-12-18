# CIME machine files

`e3sm-dev/Dockerfile` copies this directory into the image at `/home/e3smuser/.cime`. CIME picks it up as user-level machine configuration.

| Machine | Purpose | MPI binding |
|---|---|---|
| `docker` | General container use: developer tests, OLMT single-point runs, ensembles of many concurrent jobs on one node | none (`--bind-to none`) |
| `docker-ats` | ELM-ATS builds (paths under `/home/$USER/work`) | `--bind-to core --map-by numa` |
| `docker-chicoma-cpu` | One large (up to 512-rank) job per node, chicoma-scale testing | `--bind-to core --map-by numa` |

## CPU affinity and the `docker` machine

`docker` does not bind MPI ranks. `e3sm.exe` keeps the CPU affinity it inherits from whatever started the container.

### Why

Ensemble drivers often run many single-point cases at once on one node and pin each one with `taskset`, e.g.

```
taskset -c 17 ch-run ... image.sqfs -- python3 ./site_fullrun.py ...
```

If the machine file says `mpirun --bind-to core`, every one of those jobs' model runs lands on the same core (core 0), even though the setup steps ran on the right CPU. The container isn't where this goes wrong. Affinity and environment pass through `ch-run` unchanged, and two later steps *inside* the container undo the pinning:

1. **CIME rewrites the environment before every run.** `case.run` calls `case.load_env(reset=True)`, which copies `<environment_variables>` from the case's `env_mach_specific.xml` into `os.environ`. `env_mach_specific.xml` is generated from this file when `create_newcase` runs. **Any `OMPI_MCA_*` variable that is also defined here overrides the value you set with `ch-run --set-env`.**
2. **mpirun replaces the inherited CPU mask.** With `--bind-to core`, OpenMPI binds each rank itself and throws away the taskset mask. OpenMPI 4.x chooses cores from the hwloc topology. hwloc limits that topology only by cgroup cpusets, not by `sched_setaffinity`/`taskset`. `ch-run` doesn't create a cgroup, so mpirun sees the whole node and puts rank 0 of every job on the first core of NUMA 0.

The setup steps (create_newcase, xmlchange, case.build, compilers) never set their own affinity, so they keep the taskset mask. Only the mpirun-launched model process is rebound. Each OLMT stage (ad_spinup, final spinup, transient) is a separate `case.submit` → `case.run` → `mpirun` call, so each stage appears to "reset" to core 0.

Core binding is fine for one job per container, or when the runtime limits CPUs through a cgroup (`docker run --cpuset-cpus`, Slurm cgroups). In those cases hwloc sees only the allowed cores. `docker-chicoma-cpu` keeps binding for that reason.

### Overriding per case

To bind ranks for a single case (e.g. a multi-rank performance test), set the full launcher on the case instead of editing this file:

```
./xmlchange MPI_RUN_COMMAND="mpirun -np 4 --bind-to core --map-by numa"
```

CIME uses `MPI_RUN_COMMAND` verbatim in place of the `<mpirun>` block above.

### Checking what a case will do

```
./preview_run                          # shows the mpirun command and env CIME will use
taskset -pc $(pgrep -f e3sm.exe)       # while running: actual affinity of the model
mpirun -np 1 --report-bindings true    # what OpenMPI would bind to
```
