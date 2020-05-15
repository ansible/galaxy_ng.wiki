The following provides instructions for installing Galaxy NG on a virtual machine, with an example playbook that installs Pulp and Galaxy NG from PyPi packages.

Future iterations will include support for installing from RPMs and installing to Kubernetes and OpenShift. 

## Requirements
You will be using the Pulp Installer to complete the installation, so please review the requirements at [the Pulp Installer project](https://github.com/pulp/pulp_installer#system-requirements).

## Installation Steps

1. Clone the Pulp Installer project:

    ```
    git clone https://github.com/pulp/pulp_installer.git
    ```

2. Set your working directory to the `pulp_installer` directory.

3. Create a playbook called `install.yml` that contains the following:

    * **Warning**: please change the value assigned to `pulp_default_admin_password` in the subsequent example. This value is the initial password for the Pulp admin.

    ```
    - hosts: all
      vars:
        pulp_settings:
          secret_key: secret
          content_origin: "http://{{ ansible_fqdn }}"
          x_pulp_api_host: "{{ pulp_api_host }}"
          x_pulp_api_port: "{{ pulp_api_port }}" 
          x_pulp_api_user: "admin"
          x_pulp_api_password: "{{ pulp_default_admin_password }}"
          x_pulp_api_prefix: "pulp_ansible/galaxy/automation-hub/api"
        pulp_default_admin_password: password
        pulp_install_plugins:
          pulp-ansible: {}
          galaxy-ng: {}
            # source_dir: "git+https://github.com/ansible/galaxy_ng.git#egg=galaxy-ng"
          pulp-container: {}
        pulp_source_dir: "git+https://github.com/pulp/pulpcore.git@3.3.0#egg=pulpcore"
        pulp_api_workers: 4
      roles:
        - pulp-database
        - pulp-workers
        - pulp-resource-manager
        - pulp-webserver
        - pulp-content
        - chouseknecht.ansible_galaxy_config
      environment:
        DJANGO_SETTINGS_MODULE: pulpcore.app.settings
    ```

4. Install Ansible role dependencies by running the following commands to download roles from [Community Galaxy](https://galaxy.ansible.com):

    ``` 
    $ ansible-galaxy install -r requirements.yml
    ```
    
    ```
    $ ansible-galaxy install chouseknecht.ansible_galaxy_config 
    ```

5. Run the `install.yml` playbook

   The following provides an example of how to start playbook execution. It assumes an inventory file called `hosts` exists in the current directory and contains the target host(s) where Galaxy server is to be installed: 

    ``` 
    $ ansible-playbook install.yml -i hosts
    ``` 

   For more information about inventory files, view [Intro to Ansible Inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)

## Logging in

By default the local Galaxy NG server is listening on port 80. Point your browser to the host where the server was installed, and a login page will be presented. For example, point your browser to `http://127.0.0.1`.

In the login dialog, use "admin" as the username, and the password supplied in your playbook. This is the value of "pulp_default_admin_password".

## Uploading a collection

Once logged in, you will be taken to the Collections page, and presented with an empty list. Since the server was just installed, and the database is empty, there are no collections to display.

---
**NOTE**

If you need an example collection, we suggest downloading [this demo collection from Community Galaxy](https://galaxy.ansible.com/newswangerd/collection_demo). Click the *Download tarball* link, and save it to your local file system. As you follow the steps in the *Create a namespace* section below, use *newswangerd* for the namespace name.

---

### Create a namespace
To publish a collection to the server, you will first need a namespace. Create a new namespace using the following steps:

1. Click on the *Namespaces* menu.
2. Click the *Create* button at the top of the page.
3. In the resulting dialog, enter a value for the *Name*. The value you enter must match the namespace value in the collection archive metadata that you will be publishing. 
4. Leave the *Namespace Owners* field blank.
5. Click the *Create* button.

### Upload the archive
With the new namespace created, you will be taken to a page showing the collections available in the namespace. To publish the first collection, click on the *Upload collection* button in the top-right corner of the page. Using the dialog, choose the collection archive file from the local file system.

The collection archive will upload, and an import job will be started. You will be taken to the *My Imports* page where you can view the job output as it runs. During the import process the server analyzes the archive metadata, unpacks the archive, and runs `ansible-test` to analyze the content.

### Certify the collection
After the import process completes, the new collection version must be certified before it's available for search and download. To mark it as certified, do the following:

1. Access the *Certification Dashboard* by changing the the browser path to ``/ui/certification-dashboard``
2. Click the *Certify* button to the right of the collection version.

View the new collection by clicking on the *Collections* menu option, and on the subsequent page you now see a tile that you can click on.