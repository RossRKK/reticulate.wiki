Reticulate currently runs on the **Rinkeby** network.

To setup a release version Reticulate node:
1. Download and extract the .zip for the latest release.
2. Run either bin/peer on Unix systems or bin/peer.bat on Windows, this will generate the default config.properties file.

To setup the very latest version (for unix based systems):
1. Create a directory to hold the node.
2. Download the setup.sh, build.sh and start.sh and put them in the folder.
3. Run ./setup.sh, this will clone the git repo
4. Run ./build.sh this will update and build the repo.
5. Run ./start.sh this will start the node.
6. See above for how to configure the node's properties.