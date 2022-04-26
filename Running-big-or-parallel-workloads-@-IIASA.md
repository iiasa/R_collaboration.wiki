## Infrastructure

IIASA has servers that can handle R (and other) workloads requiring much memory, many-core [symmetric multi processing](https://en.wikipedia.org/wiki/Symmetric_multiprocessing), the parallel processing of many similar jobs, and have fast storage. You can leverage these resources for your research.

Interactive use of the big `hpg901` Linux server is one option. Interactive use of the biggish Windows servers (`ebro`, `ebro2`, `ebro3`, and `ebro4`) via a remote desktop connection is another. However interactive use has as limitation that your workloads compete for resources with other users. System overload and out-of-memory conditions can and do occur. Moreover, these servers have limited capabilities.

At IIASA we also have compute clusters managed through [HTCondor](https://research.cs.wisc.edu/htcondor/). These are documented on the [Computing on Clusters wiki](https://iiasahub.sharepoint.com/sites/computecluster) and include servers with up to 1TB of memory, 64 cores with 128 threads, and fast locally-attached solid state disks. HTCondor brokers resource allocation so that your jobs get what they need without the risk of conflicts or overload.

## Submitting HTCondor jobs

[Submitting a job to a HTCondor cluster](https://htcondor.readthedocs.io/en/feature/users-manual/submitting-a-job.html) is done through the [`condor_submit`](https://htcondor.readthedocs.io/en/feature/man-pages/condor_submit.html) command. But this can involve quite a bit of setup and management effort when many related jobs and/or many files need to be included in the submission.

To reduce this effort, [well-documented submission scripts](https://github.com/iiasa/Condor_run_R) are available that come pre-configured for the Limpopo cluster. To get started with these scripts, read the [introductory documentation](https://github.com/iiasa/Condor_run_R/blob/master/README.md#Introduction). If you have problems with submitting jobs, see the [troubleshooting guidance](https://github.com/iiasa/Condor_run_R/troubleshooting.md).

There are some pre-installed R packages on Limpopo as listed here: https://iiasahub.sharepoint.com/sites/computecluster/Pages/Software%20on%20Limpopo.aspx

## Network drives

One way of making required data or packages available to your jobs is via network drives. HTCondor jobs can ["run as owner"](https://github.com/iiasa/Condor_run_R/blob/master/configuring.md#run_as_owner) and thus can be given access to the same network drives as you. On Windows execute hosts, appropriate drive letters will need to be mapped to network drives.

**Beware:** drive letter mappings may not be present on execute hosts. At IIASA, a profile script is run when a user starts an interactive session (e.g. via a Remote Desktop Connection). But jobs submitted through HTCondor are likely go be sent to execute hosts to which you never made an interactive connection. The safest approach is therefore explictly map drive letters via the `net use` command can help. On your local Windows machine, issue `net use` command without parameters in a Command Prompt, and you will see a listing of mappings. You can then replicate one of those mappings by issuing
```
net use <letter>: <\\...>
```
on the execute host before your job is run, for example somewhere in the batch file that launches the job. If you use the before-mentioned submission scripts, this is done by overriding the [`BAT_TEMPLATE`](https://github.com/iiasa/Condor_run_R/blob/master/configuring.md#bat_template).

Note that network drives are relatively slow and sometimes there are network dropouts. Your jobs may run slow and are more likely to fail when using them. Sending all files you need along with your job submission is more robust, and the mentioned submission scripts provide [a convenient means](https://github.com/iiasa/Condor_run_R#function-of-submit-scripts) of doing so.

## Provisioning R packages

The R workload that your submit via HTCondor will typically need make to use of several R packages. Some of these may already be preinstalled on execute hosts. For a list of what is preinstalled on the Limpopo cluster, see [here](https://iiasahub.sharepoint.com/sites/computecluster/Pages/Software%20on%20Limpopo.aspx).

One way to access more packages is to add a network directory to `.libPaths` so that submitted jobs can access the same packages as available to your local R environment. E.g. by adding something like
```
environment(.libPaths)$.lib.loc = c("H:/R/win-library/4.1",environment(.libPaths)$.lib.loc)
```
to your R script.

Another option is to [install packages as required](https://stackoverflow.com/questions/52574339/best-way-to-install-required-packages-in-r) in your pesonal R environment on the execute host. But for that, the execute host will need to be able to reach a [CRAN mirror](https://cran.r-project.org/mirrors.html) and have a default CRAN mirror pre-configured. If no default is configured (it is configured for the Limpopo cluster), you can use
```
install.packages("myPackageName", repos=c("https://cloud.r-project.org"))
```
or alternatively specify a default mirror in your `.Rprofile` as follows
```
options(repos = c(CRAN = "https://cloud.r-project.org"))
```

### Provisioning packages via [renv](https://rstudio.github.io/renv/) and [Condor_run_R](https://github.com/iiasa/Condor_run_R)

With [renv](https://rstudio.github.io/renv/) you can maintain a package library local to your R project (on your development machine). With [Condor_run_R](https://github.com/iiasa/Condor_run_R) you can easily bundle up your entire R project tree for submission through HTCondor. The bundle is extracted on the execute host when a job launches, thereby replicating the R project tree including the package library.

#### Handling package conflicts using renv
An alternative to provide packages in the event of conflicts between the R project's libraries on the development machine and the execute host (e.g. GAMS libraries used in gdxrrw) is to leverage both libraries preinstalled on execute hosts and in the bundle produced by renv. Similar to the the approach detailed above, this can be achieved by adding the renv library to `.libPaths`, for example:
```
environment(.libPaths)$.lib.loc = c("renv/library/R-4.X/XXX/",environment(.libPaths)$.lib.loc)
```
