First you will need an Ethereum wallet file (https://github.com/ethereum/wiki/wiki/Web3-Secret-Storage-Definition) these can be generated using many Ethereum clients such as eth and geth. Alternatively, use the wallet.json file in the repo (its password is "password"). Reticulate currently runs on the **Rinkeby** network.

To setup a release version Reticulate node:
1. Download and extract the .zip for the latest release.
2. Run either bin/peer on Unix systems or bin/peer.bat on Windows, this will generate the default config.properties file.
3. Open the config and update the missing fields. Set the contact address to: 0xb8733F478bfd755BFBdc50fD2e16FC82245976B7 and the password field to the password to your wallet (ik I need a better system for this, maybe don't use your main wallet).
4. Restart the node. You can now interact with the node through its command line interface, or by accessing its web server on port 4567.

To setup the very latest version (for unix based systems):
1. Create a directory to hold the node.
2. Download the setup.sh, build.sh and start.sh and put them in the folder.
3. Run ./setup.sh, this will clone the git repo
4. Run ./build.sh this will update and build the repo.
5. Run ./start.sh this will start the node.
6. See above for how to configure the node's properties.