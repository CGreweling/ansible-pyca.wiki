This Ansible Script is for a Opencast Capture Agent with pyca.

For the Branch ocp-nuc-fedora:
It is for an Intel kybe lake and can use the intel Hardware encoding.

Steps:
Install Fedora 28
create a user (opencast)
systemctl enable openssh

Edit inventory/hosts.yml and change it to your destination device.
update /pyca if neccessary
Edit pyca/etc/pyca.conf


ansible-playbook pyca.yml -u opencast -K -i inventory/hosts.yml