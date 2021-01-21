You can use [Pulp Installer](https://github.com/pulp/pulp_installer) to install, develop and test Pulp plugins, including [GalaxyNG](https://github.com/ansible/galaxy_ng) and [galaxy-importer](https://github.com/ansible/galaxy-importer).

Start by installing the [Pulp Installer requirements](https://pulp-installer.readthedocs.io/en/latest/pulplift/#requirements):

#### Note
When using Virtualbox, install the `virtualbox-sshfs` plugin for file sharing. Pulp Installer assumes you have it installed, but the Pulp Installer docs list it as *recommended*.

Here are the basic steps to provision and run a virtualbox:

1. If you haven't already done so, clone the `pulp_installer` project:

   ```
   $ git clone git@github.com:pulp/pulp_installer
   ```

2. In the same directory as the `pulp_installer` clone, clone `pulpcore` and dependent plugins, including the `galaxy_ng` and `galaxy-importer` projects:

   ```
   $ git clone git@github.com:pulp/pulp_ansible.git
   $ git clone git@github.com:pulp/pulp_container.git
   $ git clone git@github.com:pulp/pulpcore.git
   $ git clone git@github.com:ansible/galaxy_ng.git
   $ git clone git@github.com:ansible/galaxy-importer.git
   ```

3. If you want the Galaxy UI installed, clone the UI project:

   ```
   $ git clone git@github.com:ansible/ansible-hub-ui.git
   ```
    
   #### Note
   Adding the `ansible-hub-ui` project provides access to running the UI, but not realtime development capabilities. The vagrant box provisioning process builds the UI and copies the resulting files into a static directory where they can be served by Gunicorn. Changes
to any UI code would need to have these same steps applied. 

4. Clone the gist containing Ansible playbooks and variable files needed for installation into an `example` directory:

   ```
   git clone git@gist.github.com:629ba52d68301cc9798227b87704df84.git example
   ```
   
5. Set your working directory to the `pulp_installer` directory:

   ```
   $ cd pulp_installer
   ```

6. Update the submodules:
   
   ```
   $ git submodule update --init
   ```

7. Copy the installation playbooks and variable files from the `example` directory into the `pulplift` directory:

   ```
   $ cp ../example/* . 
   ```

8. Make sure you're running the latest `pulp_installer` code:

   ```
   $ cd pulp_installer
   $ git checkout master
   $ git pull --rebase
   ```

9. Install the Ansible Galaxy Collection:

   ```
   $ ansible-galaxy collection install ansible.galaxy_collection -p ./collections
   ```

10. Start the vagrant VM using one of the [available source boxes](https://github.com/pulp/pulplift#available-boxes). For example:

    ```
    $ vagrant up pulp3-source-fedora31
    ```
    #### Note
    When using Centos 8, [there's currently a bug](https://github.com/dustymabe/vagrant-sshfs/pull/111) in `vagrant-sshfs` that causes the `fuse-sshfs` package to not install in the guest. Until that gets fixed, best to use Fedora 31+ to test an Enterprise Linux distro.
    
    To use Centos 8 with Virtualbox (assuming the `vagrant-sshfs` issue is fixed), check `vagrant/boxes.d/30-source.yaml` to see if the box being referenced points to a URL. If so, take a look at `https://cloud.centos.org/centos/8-stream/x86_64/images/`, and update the URL to reference an image that's compatible with Virtualbox. The delivered URL was pointing to a Libvirt compatible box.

    If using Centos 7 with a clone of the `ansible-hub-ui` project, the UI will not build without first upgrading the version of Node. This might be accomplished by adding an inline script to the config section of the `Vagrantfile`. Otherwise, expect the build to fail :-(

11. Run the `galay-config.yml` playbook to configure the galaxy server:
  
    ```
    $ ansible-playbook galaxy-config.yml --extra-vars "@local.dev-config.yml" -l pulp3-source-fedora31
    ```

12. Optional - Switch to the source version of `galaxy-importer` by doing the following:

    ```
    ## SSH into the vagrant box: 
    $ vagrant ssh pulp3-source-fedora31
    
    ## Within the vagrant box, install the local copy of `galaxy-importer` and restart Pulp:
    $ source /usr/local/lib/pulp/bin/activate
    $ cd /home/vagrant/devel/galaxy-importer
    $ pip install --upgrade -e .
    $ prestart
    ```

13. Optional - Enable running `ansible-test` during Collection import:

    ```
    # SSH into the vagrant guest:
    $ vagrant ssh pulp-source-fedora31

    # Install podman-docker
    $ sudo yum install podman-docker

    # Configure galaxy-importer
    $ sudo mkdir /etc/galaxy-importer
    ```

    Copy the following to `/etc/galaxy-importer/galaxy-importer.cfg`

    ```
    [galaxy-importer]
    LOG_LEVEL_MAIN = INFO
    RUN_FLAKE8 = True
    RUN_ANSIBLE_TEST = True
    INFRA_LOCAL_IMAGE = True
    INFRA_LOCAL_DOCKER = False
    INFRA_OSD = False
    ```

### Accessing GalaxNG

Access the UI in a web browser at `https://localhost:4433`. The API can be accessed at `https://localhost:4433/api/galaxy/`. To login, the username is *admin* and the password is *password*.