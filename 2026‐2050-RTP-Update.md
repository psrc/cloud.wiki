To set up new machine:

- Install miniconda for Windows
- Install [Emme OpenPaths software](https://github.com/psrc/soundcast/wiki/Soundcast-Install#emme-setup)
- Create two [Soundcast virtual environemnts](https://github.com/psrc/soundcast/wiki/Soundcast-Install#set-up-environment-variables)
- Create urbansim environment
    - yaml install file to be created but likely won't work for all libraries
    - conda env create --name urbansim python=2.7
    - pip install:
        - **numpy**
        - **scipy**
        - **lxml==4.1.1**
        - **setuptools**
        - **sqlalchemy==0.7.8**
        - **h5py**
    - install the following from [files on the R drive](R:\e2projects_two\Urbansim\integration\2023_RTP)
         - install **elixir** from egg
         - install **pyqt4** from wheel
         - may also need to install the C++ msi 
        
[Original install instructions on Twiki](http://aws-linux/twiki/bin/view/Urbansim/Download/SixtyFourBitMachines)