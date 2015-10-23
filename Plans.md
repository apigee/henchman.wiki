A plan is a collection of tasks written in YAML notation.  Pongo2 templating is supported in plans.  However, the templating is only limited to accessing variables and applying filters to these variables.  Templating can be used by calling `{{ }}` within the plan.  Examples will be shown below.

Insert a fat Plan example here with all features
Insert pratical use case here

### Hosts
Explain features of hosts section.  Include Examples
When there is no host section, the full inventory is loaded in

### Vars
Explain all aspects and features of Vars here.  Include Examples

### Tasks
Tasks are a list of individual task in a YAML format.
Available fields for tasks are as follows:
* name (required) - The name of the task
* module (required) - Module to be ran.  Usually have parameters following this format `key="value" key2="{{ value2 }}"`.  It is recommended to place values in quotes, and REQUIRED to be in quotes for templating.
* local - A boolean value. Defaults to false.  If `local: true` is specified, the task will be run on `localhost`.
* register - Stores the `State, Msg, Output` to be accessed by other tasks.
* when - Allows conditional statements. Everything in this field is going to be evaluated using pongo2 templating.  DO NOT include `{{ }}` in this field.  Go into more detail this. (include examples here or in the example plan?)
* include - Includes another list of tasks.  If this field is present no other field will be processed.
* vars - Allows the use of a specific set of variables for the particular task.  Generally used to set variables for included tasks.
* ignore_erros - A boolean value.  If set to true, the plan won't stop when the task returns an error.  

Maybe include an actual plan example
```yaml
# How to comment in yaml
# Example of a full plan
name: "Example Plan"
vars:
   service: iptables
   keys:
      first: abcd1234
      second: efgh5678
hosts:
   - individual
tasks:
   - name: "Task One"
     shell: cmd="echo hello" loglevel=debug
     register: first
   - name: "Task Two"
     copy: src="~/files/hello.txt" dest="~/"
     when: first.State == "changed"
   - name: "Task Three"
     shell: cmd="echo goodbye"
```
   