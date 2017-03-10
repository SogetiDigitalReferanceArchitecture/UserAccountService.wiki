Welcome to the UserAccountService wiki!

Added following in the ibm container build service to make it work
################################################################################
#!/bin/bash
# The following colors have been defined to help with presentation of logs: green, red, label_color, no_color.  
log_and_echo "$LABEL" "Starting build script"
export JAVA_HOME=~/java8

chmod +x gradlew
./gradlew build docker

cp -r docker/* .

# The IBM Container BM Containers plug-in (cf ic), Git client (git), and IDS Inventory CLI (ids-inv) have been installed.
# Based on the organization and space selected in the Job credentials are in place for both IBM Container Service and IBM Bluemix 
#####################
# Run unit tests    #
#####################
log_and_echo "$LABEL" "No unit tests cases have been checked in"

SPACE=$($IC_COMMAND info|grep 'Bluemix Space'|awk '{print $NF}'|sed "s/\(.*\)\((.*\)/\1/")
IMAGE_NAME=$(echo $IMAGE_NAME|sed "s/-$SPACE//")
REGISTRY_URL=${CCS_REGISTRY_HOST}/${NAMESPACE}
FULL_REPOSITORY_NAME=${REGISTRY_URL}/${IMAGE_NAME}:${SPACE}
###############################################################################################