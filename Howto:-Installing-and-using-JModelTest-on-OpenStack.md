This HOWTO explains how to install and use JModelTest on an OpenStack instance. By default, JModelTest will use all processors the machine has, and for larger datasets upwards to 10gb of RAM. For more details on how to set the parameters for an analysis, see the manual that is available in the same google drive where the tarball packages with the program are located. The source code is openly available at https://github.com/ddarriba/jmodeltest2

.. note:: The HOWTO assumes that you use the Ubuntu 14.04 image in OpenStack.

Installing JModelTest
=====================

1. Download a tarball package of the latest version of JModelTest from their Google Drive: https://drive.google.com/folderview?id=0ByrkKOPtF_n_OUs3d0dNcnJPYXM#list

Pick the version without "win" in the filename.

2. Using scp or winscp, copy the package to the OpenStack instance where you want to run JModelTest, and log in on the virtual machine.

3. Unpack the tarball package with

    .. code-block:: sh
    
        tar -zxvf jmodeltest-2.1.7.tar.gz

4. JModelTest uses java to run, so install that:

    .. code-block:: sh
    
        sudo apt-get update
        sudo apt-get isntall openjdk-7-jre


Start an analysis
=================

1. Use scp or winscp to copy a nexus formatted dataset to your OpenStack instance and log in on the OpenStack instance.

2. Create a subfolder from where you will run the analysis, e.g. modeltest1, and place the dataset in that foler.

    .. code-block:: sh
    
        mkdir modeltest1
        mv dataset.nex modeltest1/
        cd modeltest1

3. Start a screen session to allow the analysis to run independantly of your ssh connection.

    .. code-block:: sh
    
        screen -DR modeltest

4. Start a JModelTest analysis by typing:

    .. code-block:: sh

        java -jar ../jmodeltest-2.1.7/jModelTest.jar -d dataset.nex -g 4 -i -f -AIC -BIC -a > screenoutput.log
