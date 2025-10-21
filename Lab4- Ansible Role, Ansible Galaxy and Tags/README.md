# Lab4- Ansible Roles, Ansible Galaxy and Tags
This Lab is upgraded version of [Lab3](../Lab3%20-%20Reusing%20Playbooks/) with the help of ansible roles, ansible-galaxy and tags.

## Ansible Roles
Roles let you automatically load related vars, files, tasks, handlers, and other Ansible artifacts based on a known file structure. After you group your content in roles, you can easily reuse them and share them with other users.
If you want to know more about Ansible Roles visit this [link](https://docs.ansible.com/ansible/latest/user_guide/playbooks_reuse_roles.html).


Command:
```sh
ansible-galaxy init roles/$Role_Name
```
- `ansible-galaxy` tool is used to create roles.
- `init` will initialize
- `roles` is sub-directory for all the roles
- `$RoleName` is custom role name

## Roles Directory Structure
<img src="../Asset/09-role-apache2.png">

- `defaults`: Default variables for the role
- `files`: Contains files to copy to destination
- `handlers`: Based on notify do something specified
- `meta`: Mata data about current role
- `tasks`: List of tasks to be executed by the role
- `templates`: Template files to copy
- `tests`: If you want additional verification of your build
- `vars`: Other variables for the role

<h1>Note: </h1>

`main.yml` file is main file which must includes all the necessary custom YAML files.

## Ansible Galaxy 
Ansible galaxy is a tool which is used to create roles.

## Tags
Tags are a word assigned with the tasks which help to manage machine using single playbook.
This means we do not have to create separate playbook to install and remove packages or any other tasks. We can do using one playbook with the helps of `tags`.
- We can also use multiple tags for a single task.

## Access ansible-control
```
vagrant up
vagrant ssh anible-control
cd /vagrant/Lab4-\ Ansible\ Role\ and\ Ansible\ Galaxy/
```

## Create Roles
We need total 3 roles for now. They are:
- `apache2`: To install and remove apache2.
- `nginx`: To install and remove nginx.
- `database`: To install and remove mysql-server.

Command to create `apache2` role:
```
ansible-galaxy init roles/apache2
```
It must create the `apache2` role.

<img src="../Asset/09-role-apache2.png">

Now create roles for `nginx` and `database` by yourself.

## Example 1: List all the tags used in the playbook
Command:
```
ansible-playbook -i ../inventory -K playbooks/playbook.yml --list-tags
```

Output:

<img src="../Asset/10-list-tag.png">


## Example 2: Install packages using installation tag
Command:
```
ansible-playbook -i ../inventory -K playbooks/playbook.yml --tags installation
```
Output:

<img src="../Asset/11-playbook-tag-installation.png">


### Check loadbalancer
Command:
```
curl http://loadbalancer ; echo
```
Output:

<img src="../Asset/12-curl-loadbalancer.png">


<h1>Note:</h1>

In previous lab, we were directly accesing the web hosting from main instances like `web01` and `web02`. But now loadbalancer does the job of balancing load. So we can do curl to `port 80` of `loadbalancer`.


## Example 3: Remove package using removing tag
Command:
```
ansible-playbook -i ../inventory -K playbooks/playbook.yml --tags removing
```
Output:

<img src="../Asset/13-playbook-tag-remove.png">



<h1>This much is for Lab 4.</h1>
