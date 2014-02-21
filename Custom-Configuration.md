By default, each software installed or updated with the deployment script will copy/overwrite the config file. This was done so that config files are kept in sync with the version installed and to remove any deprecated settings that may cause unexpected issues. However, developers need a way to use their own config files and have those changes persist upon software install/updates. This also allow developers share a single directory containing all config files.

### Using Your Own Config Files
1. Create a `.config` folder in the root of the repository.
2. Copy all of the files available in the `deploy/config` into the newly created `.config` directory.
3. Modify the config files in the `.config` directory to your preferences.
4. Run `sudo /vagrant/deploy/config.sh <software>`.

   This will overwrite the existing config file for the specified software with the config files located in the `.config` directory. It will also restart the service/software when possible as well.
   
   The `<software>` parameter must be provided and one of the following:
   - elasticsearch
   - mongodb
   - mysql
   - nginx
   - php
   - redis