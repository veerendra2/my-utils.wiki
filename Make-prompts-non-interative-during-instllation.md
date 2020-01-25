1. Install `debconf-utils` package
   ```
    sudo apt-get install debconf-utils
   ```
2. Install package manually to see what is the debconfig string
   ```
   $ sudo apt-get install macchanger -y
   ### Choose an option from promt
   $ debconf-get-selections | grep macchanger
   macchanger	macchanger/automatically_run boolean false
   
3. Once we get the string, we automation the prompt answer like below add that string in debconfig DB
   ```
   echo 'macchanger macchanger/automatically_run boolean false' | sudo debconf-set-selections
   ```
4. Now uninstall `macchanger` package and re-install it again, it should not ask prompt