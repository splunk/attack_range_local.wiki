This will build a range automatically in Ubuntu 18.04.

1) With your favorite editor open deploy_attack_range.sh  
2) Copy the following code into it and save it:
```
#!/bin/bash
sudo apt-get update 
sudo apt-get install -y python3-dev linux-headers-generic python-dev unzip python-pip vagrant virtualbox virtualbox-dkms python-virtualenv
sudo gem install winrm-elevated
sudo gem install winrm
git clone https://github.com/splunk/attack_range_local && cd attack_range_local
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
chmod +x deploy_attack_range.sh
execute the script ./deploy_attack_range.sh
```

# Notes
Linux endpoints like Splunk can be logged into by using the default vagrant credentials: username vagrant password vagrant. Alternatively the vagrant ssh command can be used.