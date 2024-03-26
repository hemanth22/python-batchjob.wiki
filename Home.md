Welcome to the python-batchjob wiki!

New plan under progress

### bashscript.sh

```bash
#!/bin/bash -xv
echo "[TASK 1] Copy file to tmp directory"
cp -v requirements.txt /tmp
cp -v README.md /tmp
cp -v inventory /tmp
cp -v converter_html.awk /tmp
cp -v batchjob.playbook /tmp
cp -v batchjob1.py /tmp
cp -v ansible.cfg /tmp
cp -v batchscript.sh /tmp
cp -v mail_batchjob1.py /tmp
cp -v Dockerfile /tmp
export ANSIBLE_LOCAL_TEMP=/tmp/ansible_temp
echo "[TASK 2] Print Python3 Verions"
cd /tmp/
ansible-playbook batchjob.playbook
```

### Dockerfile.bash

```Dockerfile
# Use CentOS Stream 8 as base image
FROM quay.io/rockylinux/rockylinux:8

USER root

WORKDIR /root

# Copy all localhost files to the container
COPY . /root/

# Install Python 3.9 and Ansible
RUN dnf install sudo python39 -y && python3.9 -m pip install --upgrade pip && python3.9 -m pip install --no-cache-dir -r requirements.txt && alternatives --set python3 /usr/bin/python3.9 && alternatives --set python /usr/bin/python3.9

# Execute the Ansible playbook
CMD ["bash", "batchscript.sh"]
```