A plan is a collection of tasks written in YAML notation.  Pongo2 templating is supported in plans.  For more information about templating, go [here](https://github.com/apigee/henchman/wiki/Templating)

Insert a fat Plan example here with all features
Insert practical use case here

### Hosts
Explain features of hosts section.  Include Examples
When there is no host section, the full inventory is loaded in

### Vars
`vars.current_hostname` will get the machine's hostname or ip address.   
`vars.inv.group_name`, where group_name is equal to any group name specified in the inventory will return an array of all the hosts in that group.  
`vars.inv.all_hosts` will return a list of every host specified in the hosts section of the plan.  

Vars can be included in tasks, plans, and inventories.  Here's the priority of vars at each level, meaning the higher priority vars will override the lower priority vars if there are duplicates.  
`tasks > inv hosts > inv group > plans > inv globals`  

In addition, plan level vars can be referenced in an included task using pongo2 notation.  Refer to the last task in the example below.  

Explain all aspects and features of Vars here.  Include Examples

### Tasks
Tasks are a list of individual task in a YAML format.
Available fields for tasks are as follows:
* `debug` - A boolean value.  If set to true, task outputs will be printed and logged.  
* `ignore_errors` - A boolean value.  If set to true, the plan won't stop when the task returns an error.  
* `include` - Includes another list of tasks.  If this field is present no other field will be processed.
* `local` - A boolean value. Defaults to false.  If `local: true` is specified, the task will be run on `localhost`.
* `name` (required) - The name of the task
* `module` (required) - Module to be ran.  Usually have parameters following this format `key="value" key2="{{ value2 }}"`.  It is recommended to place values in quotes, and REQUIRED to be in quotes for templating.
* `register` - Stores the `State, Msg, Output` to be accessed by other tasks.
* `retry` - This is an int which specifies the number of times to retry the task if a task has a result of error, failure, or ignore. 
* `sudo` - A boolean value.  Setting this to true runs the task as a sudo user.
* `vars' - Allows the use of a specific set of variables for the particular task.  Generally used to set variables for included tasks.
* `with_items` - Accepts a list.  This simulates a for loop.  Look at the example below for more use cases.  To use the items in this list, use `{{ item }}` in the task.
* `when` - Allows conditional statements. Everything in this field is going to be evaluated using pongo2 templating.  DO NOT include `{{ }}` in this field.  Make sure to encompass the value with ''. Go into more detail this. (include examples here or in the example plan?)

####task result states
* `ok` - The module succeeded in its execution.
* `changed` - Similar to ok, signifies a file(s) has been changed.
* `skipped` - If a timeout occurs the task will be marked as skipped (currently no task will return this state).
* `ignored` - If `ignore_errors` is set to true, and `error` or `failure` state will be set to this.
* `failure` - Similar to error. 
* `error` - If an error occurred while running the module.  For example if shell command returns a non-zero exit status. 
* `unreachable` - If the task could not connect to the remote system.  

### Plan Level Variables
Setting `debug` or `sudo` at a plan level will set all task level fields to that field.

### Plan Example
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
   strList:
      - "firstItem"
      - "secondItem"
hosts:
   - individual
tasks:
     # The shell command executed will be "echo iptables"
   - name: "Task One"
     shell: cmd="echo {{ vars.service }}"
     register: first
     debug: true

     # When params have to encase the key in single quotes.
     # It is not necessary to, but it is recommended in most cases.
     # Such as comparing to string literals or using filters with parameters.
   - name: "Task Two"
     copy: src="~/files/hello.txt" dest="~/"
     when: 'first.State == "changed"'
     
     # this task will produce an error. Errors generally stop the execution of an entire plan.
     # In this case, it will be skipped and noted.
   - name: "Task Three"
     shell: cmd="echo ads9081233j*&6vv0x"
     local: true
     ignore_errors: true

     # This will include all tasks of includedTasks.yaml at this spot in the plan.
     # NOTE: included tasks are similar to plans except only two fields will be recognized
     #       the name, and tasks fields.  To have vars for that specific task set use vars
     #       at the plan level.
   - name: "Included Tasks"
     include: includedTasks.yaml
     vars:
        service: notIpTables
        key: {{ vars.keys.first }}

     # This will create two tasks each with the {{ item }} as the specified thing in with_items
   - name: "With Items Use One"
     shell: cmd="echo {{ item }}"
     with_items:
        - testOne
        - testTwo
   - name: "With Items {{ item.name }} Use Two"
     shell: cmd="echo {{ item.value }}"
     with_items:
        - { name: 'testOne', value: 'one' }
        - { name: 'testTwo', value: 'two' }
   - name: "With Items Use Three"
     shell: cmd="echo {{ item }}"
     with_items: "{{ vars.strList }}"

```
   