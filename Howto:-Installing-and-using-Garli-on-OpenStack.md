This HOWTO explains how to install and use Garli on a OpenStack instance. Garli will be automatically installed and configured.
Check `Garli on google code <https://code.google.com/p/garli/>`_ for more info on Garli.

.. note:: The HOWTO assumes that you use the Ubuntu image in OpenStack.

Starting an instance with Garli
===============================

1. Login to the OpenStack dashboard.
2. Open the Instances menu on the left
3. Click on Launch Instance:

   .. image:: https://raw.githubusercontent.com/naturalis/docs/master/img/openstacklaunchinstance.png

4. Choose the following options which are ideal for most input files:

   :Instance name: Name of the instance
   :Flavor: 4RAM-8CPU-10Disk
   :Instance Count: 1
   :Boot Source: Boot from image
   :Image: Openstack Ubuntu 12.04

5. Pick in the Access & Security tab the keypair you want to use for access to your instance. See these Howto's for more information:

   - `Howto: Creating and using OpenStack SSH keypairs on Windows <https://github.com/naturalis/docs/wiki/Howto:-Creating-and-using-OpenStack-SSH-keypairs-on-Windows>`_
   - `Howto: Creating and using OpenStack SSH keypairs on Linux and OSX <https://github.com/naturalis/docs/wiki/Howto:-Creating-and-using-OpenStack-SSH-keypairs-on-Linux-and-OSX>`_

6. Add the default network in the Networking tab.

7. In the Post-Creation tab, add the Customization Script below to make sure Garli will be installed:

   .. code-block:: sh

      #!/bin/sh
      #
      # Cloudinit script for deploying Garli
      #
      set -e -x

      # Git repository to clone
      puppet_source=https://github.com/naturalis/puppet.git

      #
      # Get latest puppet version
      #

      # Debian like
      if [ -f /usr/bin/dpkg ]
      then
        wget http://apt.puppetlabs.com/puppetlabs-release-stable.deb
        dpkg -i puppetlabs-release-stable.deb
        apt-get --yes --quiet update
        apt-get --yes -o Dpkg::Options::="--force-confold" --quiet install git puppet-common ruby1.9.1 libaugeas-ruby
      fi

      #
      # Move original puppet directory
      #
      if [ -d "/etc/puppet.orig" ]; then
        rm -rf /etc/puppet.orig
      fi
      mv /etc/puppet /etc/puppet.orig

      #
      # Fetch puppet configuration from public git repository.
      #
      env GIT_SSL_NO_VERIFY=true git clone --recursive $puppet_source /etc/puppet

      #
      # Copy meta data to hiera backend directory
      #
      # cloud-init json file
      if [ -f /meta.js  ]; then
        cp /meta.js /etc/puppet/hieradata/cloud-init.json
      fi
      # user-data yaml file
      if [ -f /user-data.yaml  ]; then
        cp /user-data.yaml /etc/puppet/hieradata/user-data.yaml
      fi

      puppet apply /etc/puppet/manifests/garli.pp

8. Click OK to launch the instance. OpenStack will now boot the instance after which Garli will be installed. This may take up to five minutes.

Associating a floating IP address
=================================

To be able to access an instance remotely, a floating IP address needs to be associated to the instance.

1. Associate a Floating IP address to the instance, by clicking the 'Associate Floating IP' option in the menu on the right:

   .. image:: https://raw.githubusercontent.com/naturalis/docs/master/img/openstackassociatefloatingipbutton.png

2. Pick a Floating IP address from the drop down menu. If no address is available, add one by clicking the + button:

   .. image:: https://raw.githubusercontent.com/naturalis/docs/master/img/openstackassociatefloatingipdropdown.png

Uploading an input file to your instance
========================================

After two minutes the Ubuntu instance with Garli will be operational. Before starting a run we'll have to copy config files to the instance.

#. On Windows you can use WinSCP to copy files over SSH to the instance. Check the `Howto <https://github.com/naturalis/docs/wiki/Howto:-Copying-files-to-your-OpenStack-instance-on-Windows>`_ for a more detailed explanation.

#. On Linux you can run the following command (change the name of the key and the input file):

   .. code-block:: sh

      scp -i mykey.pem garli.conf ubuntu@10.42.1.49:/home/ubuntu


Logging in and starting a run
=============================

Now we've installed an instance with Garli and copied our input file to it, we'll of course want to start a run. We'll use a program called `screen <http://www.gnu.org/software/screen/>`_ that will allow is to start a process, close the connection, and come back at a later time.

#. First, log in to the instance over SSH.

   .. code-block:: sh

      ssh -i mykey.pem ubuntu@10.42.1.49

   .. note:: See these Howto's for a more detailed explanation:

   - `Howto: Creating and using OpenStack SSH keypairs on Windows <https://github.com/naturalis/docs/wiki/Howto:-Creating-and-using-OpenStack-SSH-keypairs-on-Windows>`_
   - `Howto: Creating and using OpenStack SSH keypairs on Linux and OSX <https://github.com/naturalis/docs/wiki/Howto:-Creating-and-using-OpenStack-SSH-keypairs-on-Linux-and-OSX>`_

#. Start a screen session:

   .. code-block:: sh

      ubuntu@garlitest:~$ screen -DR Garli

#. Check whether the input file was copied succesfully:

   .. code-block:: sh

      ubuntu@Garlitest:~$ ls
      Garli.conf

#. Start a multi processor Garli run (8 cores/VCPUS in this example, depends on the flavor you choose).  data from Garli example directory is used in this example.
Usage: mpirun -np <# of processors to use> <# of times to execute the GARLI "garli.conf" file> Usage Example for running on 8 Cores

   .. code-block:: sh
      ubuntu@Garlitest:~$ cd /opt/garli-2.01/example/basic
      ubuntu@Garlitest:~$ mpirun -np 8 Garli 20 > output.log

#. Open a second window in the screen session by pressing 'CTRL-a' and directly after that 'c'

#. With the tail command you can monitor the progress of the run:

   .. code-block:: sh

      ubuntu@Garlitest:~$ tail -f output.log

#. Because we're using screen, it's now possible to close the SSH session. Garli and any other process will keep running. You can always reconnect to the running screen session by logging in and running this command:

   .. code-block:: sh

      screen -DR Garli

   .. note:: Navigating screen is done with a combination of shortcuts, always preceded by 'CTRL-a'. Below are a couple of commands for basic window navigation:

      :Next: Ctrl-a + n
      :Previous: Ctrl-a + p
      :New: Ctrl-a + c
      :Close: Ctrl-a + K

    See the `Screen documentation <http://www.gnu.org/software/screen/manual/screen.html#Commands>`_ for an overview of the default commands.

Downloading the result
======================

#. After the run has finished you can copy the resulting file to your local workstation with SCP or WinSCP. For example:

   .. code-block:: sh

      scp -i mykey.pem ubuntu@10.42.1.49:/home/ubuntu/output.log .
