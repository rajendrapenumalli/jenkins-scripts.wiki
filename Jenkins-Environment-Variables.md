### Jenkins Environment Variables
* All the environment variables can be viewed from: http://jenkins-url/env-vars.html/
* All the environment variable can be used by surrounding with ${}
* Following are builtin jenkins Environment Variables
```
echo "BUILD_NUMBER" :: $BUILD_NUMBER
echo "BUILD_ID" :: $BUILD_ID
echo "BUILD_DISPLAY_NAME" :: $BUILD_DISPLAY_NAME
echo "JOB_NAME" :: $JOB_NAME
echo "JOB_BASE_NAME" :: $JOB_BASE_NAME
echo "BUILD_TAG" :: $BUILD_TAG
echo "EXECUTOR_NUMBER" :: $EXECUTOR_NUMBER
echo "NODE_NAME" :: $NODE_NAME
echo "NODE_LABELS" :: $NODE_LABELS
echo "WORKSPACE" :: $WORKSPACE
echo "JENKINS_HOME" :: $JENKINS_HOME
echo "JENKINS_URL" :: $JENKINS_URL
echo "BUILD_URL" ::$BUILD_URL
echo "JOB_URL" :: $JOB_URL
```
![Build_Execute_Shell](https://github.com/rajendrapenumalli/jenkins-scripts/blob/master/images/Build_Execute_Shell.png)

![Build_Execute_logs](https://github.com/rajendrapenumalli/jenkins-scripts/blob/master/images/Build_Execute_logs.png)
