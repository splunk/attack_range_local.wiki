This will build a range automatically in Ubuntu 18.04. 

1. with your favorite editor open `deploy_attack_range.sh`
2. Copy the following code into it and save it:  
```
#!/bin/bash
sudo apt-get update 
sudo apt-get install -y python3-dev linux-headers-generic python-dev unzip python-pip vagrant virtualbox virtualbox-dkms python-virtualenv git
sudo gem install winrm-elevated
sudo gem install winrm
git clone https://github.com/splunk/attack_range_local && cd attack_range_local
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install community.windows
```
3. `chmod +x deploy_attack_range.sh`
4. execute the script `./deploy_attack_range.sh`

### Notes

* linux endpoints like [Splunk](https://github.com/splunk/attack_range_local/blob/develop/vagrant/splunk_server/Vagrantfile#L3) can be logged into by using the default [vagrant credentials](https://www.vagrantup.com/docs/boxes/base.html#quot-vagrant-quot-user): username `vagrant` password `vagrant`. Alternatively the `vagrant ssh` [command](https://www.vagrantup.com/docs/cli/ssh.html) can be used.