# Workflow

***

To begin with you need the name of a raw data file: $FILE_NAME (e.g. np04_raw_run004875_0009_dl9.root)

To find the location of this file you must ssh into Fermilab and run the following commands:

## Setup 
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

***
The data stored in these files is in a compressed format.  To uncompress the data you need to begin by sourcing a larsoft script that sets up the dunetpc package.

For example the script might look like:
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup larsoft v07_06_00 -q e17:prof
setup dunetpc v07_06_00 -q e17:prof

You may need to change e17:prof bit if you change the version number.

Then run the raw decoder on the raw data file via:
lar -c $DUNETPC_DIR/job/RunRawDecoder.fcl $FILE_NAME -o UnpackedData.root 

Note: The $DUNETPC_DIR variable is set up automatically once setting up dunetpc

From this point you can now run the normal LArSoft reconstruction chain, including Pandora, via:

cp $DUNETPC_DIR/job/protoDUNE_reco.fcl my_protoDUNE_reco.fcl
lar -c $DUNETPC_DIR/job/my_protoDUNE_reco.fcl UnpackedData.root -o RecoData.root

Note: For speed you may want to comment out (using #) everything in reco apart from caldata, gaushit, reco3d, hitpdune, linecluster and pandora in your my_protoDUNE_reco.fcl.

***

Two useful additions to the reconstruction fcl that enable the user to tune the hit finding are:

Peak heights to fit a Gaussian to in the hit finding
physics.producers.gaushit.HitFinderToolVec.CandidateHitsPlane0.RoiThreshold: 18.0
physics.producers.gaushit.HitFinderToolVec.CandidateHitsPlane1.RoiThreshold: 18.0
physics.producers.gaushit.HitFinderToolVec.CandidateHitsPlane2.RoiThreshold: 4.5

and something to do with the frequency of peak fitting (I think)

services.SignalShapingServiceDUNE.IndUFilter: "(x>0.01)*gaus"
services.SignalShapingServiceDUNE.IndVFilter: "(x>0.01)*gaus"

