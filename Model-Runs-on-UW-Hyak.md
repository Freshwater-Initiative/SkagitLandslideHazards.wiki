University of Washington students and employees can request a login; this project is hosted by the Coastal group and NSF PREEVENTS project.  With a Hyak login, users can interact with the job scheduler and transferdata to and from Hyak. Compute work should be done by requesting an interactive session on (or submitting batch jobs to) compute nodes.

Visit the Hyak user wiki for more details: http://wiki.hyak.uw.edu/Hyak+mox+Overview  

Questions? E-mail help@uw.edu with "hyak" in the subject.

Helpful resources: 
Run "scontrol show res" to see any reservations in place that will prevent your jobs from running with a "(ReqNodeNotAvail,*" error.

Useful code bits:

Edit file for submitting job
>nano submitDHSVM.slurm

Submit job
>sbatch submitDHSVM.slurm

Check jobs in group
>squeue -q coastal

Check jobs for user (e.g. cband)
>squeue -u cband
