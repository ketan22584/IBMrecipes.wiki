# Building Envoy

The instructions provided below specify the steps to build Envoy version 1.4.0 on Linux on IBM Z for the following distributions:  

* Ubuntu (16.04, 17.04)


### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing Envoy 1.4.0
 
#### 1.1) Install the dependencies

  * Ubuntu (16.04, 17.04)
 ```shell
  sudo apt-get update  
  sudo apt-get install -y wget git libtool automake cmake golang-any build-essential openjdk-8-jdk python zip  
 ```

#### 1.2)  Build Bazel

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.5.3/bazel-0.5.3-dist.zip
   unzip bazel-0.5.3-dist.zip
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  

#### 1.3)  Build Envoy  
* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/envoyproxy/envoy.git
  cd envoy/ 
  git checkout v1.4.0
  ``` 

* Do changes in the following files
 TODO

* Build
  ```shell
  bazel build --package_path %workspace%:/home/envoy //source/exe:envoy-static
  ``` 



#### Step 1.4: Execute Test Suite (Optional)  
* Run complete testsuite 
  ```shell
   bazel test //test/... --test_env=ENVOY_IP_TEST_VERSIONS=v4only   
  ```
* Run individual test 
  ```shell
   bazel test //test/common/upstream:ring_hash_lb_test
  ```  
    For example,   
    ```shell
    bazel test //test/common/upstream:ring_hash_lb_test
    ```   
  TODO run one suite
on test
## References:
   https://www.tensorflow.org/  
   http://bazel.io/  
   https://github.com/tensorflow/tensorflow   