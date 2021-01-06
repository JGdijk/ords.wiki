The retrieved models contain the following functions:

* **update**(data) will update the model 

    data {name: 'new_task_name', ...}

* **remove**() will remove the model

* **attach**() _see the relations section_

* **detach**() _see the relations section_

* **addRelation**() _see the relations section_

e.g.

    ords.use('task').find(1).subscribe(task => {
        this.task = task;
    })
 
    let data = {name: 'new_task_name'};
    this.task.update(data);