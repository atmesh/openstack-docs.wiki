This HOWTO explains how to install and use BOLD Retriever on an OpenStack instance. BOLD Retriever can query the bold database (www.barcodinglife.com) for identifications on the sequences stored in a fasta file. There are no limitations on the amount of sequences to be queried, and the full BOLD database (including unpublished data) can be queried. Bold retriever is a python script that will only work with python 2.7, the git repository can be found at https://github.com/carlosp420/bold_retriever

.. note:: The HOWTO assumes that you use the Ubuntu 14.04 image in OpenStack.

Installing BOLD Retriever
=========================

1. Log in to your OpenStack instance

2. Install the SciPy stack, as well as git and pip:

    .. code-block:: sh
    
        sudo apt-get upgrade
        sudo apt-get install python-numpy python-scipy python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose git python-pip

3. To install Biopython download the tarball, extract and copy to server. See for more detailed info: http://biopython.org/wiki/Download#Installation_Instructions

    .. code-block:: sh
    
        wget http://biopython.org/DIST/biopython-1.65.tar.gz
        tar biopython-1.65.tar.gz
    
Build Biopython:

    .. code-block:: sh
    
        python setup.py build
        python setup.py test
        sudo python setup.py install

4. Get the BOLD Retriever from github using the git tools:

    .. code-block:: sh

        git clone https://github.com/carlosp420/bold_retriever.git

5. Install the remaining requirements for the bold retriever:

    .. code-block:: sh
    
        cd bold_retriever
        pip install -r requirements.txt

And systems are go.

Running BOLD Retriever
======================

1. Using scp or winscp, copy a fasta file to the OpenStack instance, and log in to your instance.

2. To query the bold database, type:

    .. code-block:: sh

        python bold_retriever.py -f ZA2013-0565.fasta -db COX1_SPECIES > output.txt

Where the -db specifies the database to be queried. The options are: COX1_SPECIES, COX1, COX1_SPECIES_PUBLIC, COX1_L640BP. For detailed information see http://www.boldsystems.org/index.php/resources/api?type=idengine

The output is a tab-delimited text file.