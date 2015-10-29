Henchman executes a plan (a collection of tasks) on a given set of machines. Each plan will run the list of tasks by SSHing into a machine, and generally copy over the module specified by the task and execute it.

For now, we support only SSH (and Local) as the transport mechanism but writing new transports should be easy. 