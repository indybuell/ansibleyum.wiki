Welcome to the ansibleyum wiki!

This project is a quick and easy Ansible Playbook for executing a YUM UPDATE against an EC2 instance.  If an update is completed, the playbook restarts apache.

This playbook requires that you have an ansible hosts file configured.  This is currently executing against a hostgroup called "joomla", you can swap that out with whatever group or user you have in your inventory.
