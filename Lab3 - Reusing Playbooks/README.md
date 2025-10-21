# Lab3- Reusing Playbooks
This Lab is same as [Lab2](../Lab2%20-%20Playbooks%20and%20Templates/) but in a more organized ways.

This Lab is divided into 4 sub-folders. They are:
- [handlers](./handlers)
- [playbooks](./playbooks)
- [tasks](./tasks)
- [templates](./templates)

### handlers
This folder contains all the handlers used in playbook.
In this case we have only one handler i.e. [restart_apache2.yml](handlers/restart_apache2.yml).

### playbooks
This folder contains all the playbook. In this case, we have 2 playbook. They are
- [install_playbook.yml](./playbooks/install_playbook.yml)
- [remove_playbook.yml](./playbooks/remove_playbook.yml)

### tasks
This folder contains all the task used in all the playbooks. For now, there are 4 tasks. They are:
- [install_apache2.yml](./tasks/install_apache2.yml)
- [install_mysql-server.yml](./tasks/install_mysql-server.yml)
- [remove_apache2.yml](./tasks/remove_apache2.yml)
- [remove_mysql-server.yml](./tasks/remove_mysql-server.yml)

### templates
This folder contains all the templates file. For now, there are 2 templates. They are:
- [index.html.j2](./templates/index.html.j2)
- [ports.conf.j2](./templates/ports.conf.j2)  

## Access ansible-control
```
vagrant ssh anible-control
cd /vagrant/Lab3\ -\ Reusing\ Playbooks/
```

## Example 1: Install apache2 and mysql-server
Use following command:
```
ansible-playbook -i ../inventory  -K playbooks/install_playbook.yml
```
- `../inventory` is because `inventory` file is located 1 directory back.
- `install_playbook.yml` is playbook file.

Output:

<img src="../Asset/06-task-inastll-playbook.png" alt= "task install playbook">

### Confirm Apache2 is running our html file.
- In `install_playbook.yml` file, we have a task to copy the `index.html` file in `/var/www/html` location.

### Command to check:
- For web01:
    ```sh
    curl web01:8000 ; echo
    ```
Output:

<img src="../Asset/07-curl-web.png" alt= "curl install playbook">


- Do same for `web02`.

## Example 2: Remove apache2 and mysql-server
Use following command:
```
ansible-playbook -i ../inventory -K playbooks/remove_playbook.yml
```
- `remove_playbook.yml` is playbook file.

Output:

<img src="../Asset/08-remove-task-playbook.png" alt= "remove playbook">



<h1>This is for Lab3- Reusing Playbooks.</h1>