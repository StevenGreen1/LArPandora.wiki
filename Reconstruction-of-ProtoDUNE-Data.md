# Workflow
To begin with you need the name of a raw data file: $FILE_NAME (e.g. np04_raw_run004875_0009_dl9.root)

To find the location of this file you must ssh into Fermilab and run the following commands:

# Setup 
source /grid/fermiapp/products/common/etc/setups.sh
setup sam_web_client

This should give you access to the samweb commands.  It may be possible to run these commands locally, but you may need to tinker with your local setup.

Find the location of the file using this command:

samweb locate-file -e dune $FILE_NAME 

Example output:
enstore:/pnfs/dune/tape_backed/dunepro/protodune/np04/beam/detector/None/raw/06/13/28/23 = $FERMI_LOCATION
castor:/neutplatform/protodune/rawdata/np04/detector/None/raw/06/13/28/23 = CERN
cern-eos:/eos/experiment/neutplatform/protodune/rawdata/np04/detector/None/raw/06/13/28/23 = CERN

On your local machine you can then scp the file from Fermilab using:

scp USERNAME@dunegpvm01.fnal.gov:$FERMI_LOCATION/$FILE_NAME ./

If you want to send to a different folder to the one you're working in change ./ to /New/File/Location/


