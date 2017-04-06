# Building HAWQ   

The instructions provided below specify the steps to build HAWQ on IBM z Systems for following distributions:    

•	RHEL 7.1  

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing HAWQ  
#### 1) Install dependencies  
• RHEL7.1 :   

    sudo yum install -y man passwd tar which git mlocate links make bzip2 net-tools autoconf automake libtool \ 
        m4 gcc gcc-c++ gdb bison flex gperf maven indent libuuid-devel krb5-devel expat-devel libxml2-devel \ 
        perl-ExtUtils-Embed pam-devel python-devel snappy-devel libyaml-devel libevent-devel bzip2-devel \ 
        openssl-devel openldap-devel readline-devel net-snmp-devel apr-devel libesmtp-devel cmake \ 
        libstdc++.so.6 openssh-clients openssh-server perl-JSON perl-Env libboost* glibc libcurl-devel \ 
        snappy.s390x json-c-devel.s390x boost* wget curl unzip zlib zlib-devel java-1.8.0-openjdk-devel \ 
        pkgconfig  postgresql.s390x postgresql-devel.s390x  

    sudo yum -y groupinstall "Development Tools"   


#### 2) Edit file `/etc/sysctl.conf` to include below contents and execute `sysctl -p` after modifying the file:

```
      	kernel.shmmax = 1000000000
	kernel.shmmni = 4096
	kernel.shmall = 4000000000
	kernel.sem = 250 512000 100 2048
	kernel.sysrq = 1
	kernel.core_uses_pid = 1
	kernel.msgmnb = 65536
	kernel.msgmax = 65536
	kernel.msgmni = 2048
	net.ipv4.tcp_syncookies = 0
	net.ipv4.conf.default.accept_source_route = 0
	net.ipv4.tcp_tw_recycle = 1
	net.ipv4.tcp_max_syn_backlog = 200000
	net.ipv4.conf.all.arp_filter = 1
	net.ipv4.ip_local_port_range = 1281 65535
	net.core.netdev_max_backlog = 200000
	vm.overcommit_memory = 2
	fs.nr_open = 3000000
	kernel.threads-max = 798720
	kernel.pid_max = 798720
	# increase network
	net.core.rmem_max=2097152
	net.core.wmem_max=2097152
```

#### 3) Edit file `/etc/security/limits.conf` to include below contents:

```
      	soft nofile 2900000
	hard nofile 2900000
	soft nproc 131072
	hard nproc 131072
```  

#### 4) Build and Install Protobuf version 2.5.0 using below steps:    
	
* Download Protobuf source code:  
         
          cd /<source_root>/  
          wget https://github.com/google/protobuf/releases/download/v2.5.0/protobuf-2.5.0.tar.gz  
          tar zxvf protobuf-2.5.0.tar.gz  
          cd protobuf-2.5.0  
          

* Retrieve a generic header file from the official repository (available since version 2.6.0): 

        
        wget https://raw.githubusercontent.com/google/protobuf/master/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h -P src/google/protobuf/stubs/ 
        

* Edit file `src/google/protobuf/stubs/atomicops.h`, navigate to `line 184`, add the following lines:

        
        #elif defined(GOOGLE_PROTOBUF_ARCH_S390)
        #include <google/protobuf/stubs/atomicops_internals_generic_gcc.h>
        

* Edit file `protobuf-2.5.0/src/google/protobuf/stubs/platform_macros.h`, navigate to `line 59`, add the following lines:

        
        #elif defined(__s390x__)
        #define GOOGLE_PROTOBUF_ARCH_S390 1
        #define GOOGLE_PROTOBUF_ARCH_64_BIT 1
        
    
* Configure, build and install the binaries:

        
        ./configure
        make
        make check
        make install
        

* Verify the installation:  

        export LD_LIBRARY_PATH=/usr/local/lib
        protoc --version
        
	 _**Note:** Protobuf should report version `libprotoc 2.5.0`_  

* Copy `atomicops_internals_generic_gcc.h` to install directory:  
	
        sudo cp /<source_root>/protobuf-2.5.0/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h /usr/local/include/google/protobuf/stubs/


#### 5) Build and Install Thrift following below steps:  

        git clone https://github.com/apache/thrift.git  
        cd thrift
        git checkout 0.9.3

        ./bootstrap.sh
        ./configure --with-lua=no
        make
        sudo make install

        thrift –version

#### 6) Build and Install Hadoop following below steps:  

* Download dependencies and source code:

        sudo yum install -y tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib-devel cmake java-1.8.0-openjdk-devel pkgconfig openssl-devel  
		   
        cd /<source_root>/
        wget https://github.com/apache/hadoop/archive/rel/release-2.7.3.tar.gz
        tar zxvf release-2.7.3.tar.gz
        cd hadoop-rel-release-2.7.3/  

* Modify the below file as per the diff contents   

     Edit `line 360` of file `hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/security/UserGroupInformation.java`

```diff:  
-    System.getProperty("os.arch").contains("64");  
+    System.getProperty("os.arch").contains("64") || System.getProperty("os.arch").contains("s390x");   
```

* Set environment variables:    
        
        export MAVEN_OPTS="-Xmx2048m -XX:MaxPermSize=1024m"   
        export JVM_ARGS="-Xms1024m -Xmx1024m"  
        export JAVA_HOME=<path_to_java>  
        export PATH=$JAVA_HOME/bin:$PATH   
	

* Build Hadoop:

        cd hadoop-rel-release-2.7.3
        mvn package -Pdist -DskipTests -Dtar -Dmaven.javadoc.skip=true -fn
        

* Setup HDFS:

   * Setup password-less SSH for non root user:     

          ssh-keygen -t rsa  
          cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys  
          chmod 0600 ~/.ssh/authorized_keys  
	
   * Verify Key Based Login:     

          ssh localhost
          exit
	
   * Add the below Environment Variables to ~/.bashrc:     

          export HADOOP_HOME=/<source_root>/hadoop-rel-release-2.7.3/hadoop-dist/target/hadoop-2.7.3
          export HADOOP_INSTALL=$HADOOP_HOME
          export HADOOP_MAPRED_HOME=$HADOOP_HOME
          export HADOOP_COMMON_HOME=$HADOOP_HOME
          export HADOOP_HDFS_HOME=$HADOOP_HOME
          export YARN_HOME=$HADOOP_HOME
          export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
          export JAVA_HOME=<path_to_java>
	
          cd $HADOOP_HOME/etc/hadoop
	
    * Copy file mapred-site.xml.template as below :  

          cp mapred-site.xml.template mapred-site.xml  
          
	
    * Edit core-site.xml:   

        ```
        <configuration>
        <property>
        <name>fs.default.name</name>
        <value>hdfs://localhost:8020</value>
        </property>
        </configuration>
        ```
	
     * Edit hdfs-site.xml:      

        ```
        <configuration>
        <property>
        <name>dfs.replication</name>
        <value>1</value>
        </property>

        <property>
        <name>dfs.name.dir</name>
        <value><custom_path_to_dir></value>
        </property>

        <property>
        <name>dfs.data.dir</name>
        <value><custom_path_to_dir></value>
        </property>
        </configuration>
        ```

     * Edit mapred-site.xml:   
        
        ```
        <configuration>
        <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
        </property>
        </configuration>
        ```
	
     * Edit yarn-site.xml:   
 
        ```       
        <configuration>
        <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
        </property>
        </configuration>
        ```
	
     * Format Namenode:     

        `hdfs namenode -format`
	
     * Start Hadoop Cluster:  
        
        ```  
        cd $HADOOP_HOME/sbin/
        start-dfs.sh
        ```

     * Perform basic tests to make sure HDFS works:   

        ```   
        echo "test data" >> ./localfile  
        hadoop fs -mkdir /test  
        hadoop fs -put ./localfile /test  
        hadoop fs -ls /  
        hadoop fs -get /test/localfile ./hdfsfile  
        ```  

#### 7) Build and Install HAWQ

* Download source code:  
 
     ```
     cd /<source_root>/  
     git clone https://git-wip-us.apache.org/repos/asf/incubator-hawq.git  
     export CODE_BASE=`pwd`/incubator-hawq  
     cd $CODE_BASE  
     ```  

* Edit files `depends/libhdfs3/CMake/Options.cmake` and `depends/libyarn/CMake/Options.cmake`:  
     Change variable `ENABLE_SSE` from `ON` to `OFF` in both the above mentioned files.

* Edit file `./src/backend/utils/misc/atomic.c` to add s390x support by adding `|| defined(__s390x__)` next to `defined(__x86_64__)` **at all occurrences** as per example diff:   
       
```diff
diff --git a/src/backend/utils/misc/atomic.c b/src/backend/utils/misc/atomic.c
index 502c20c..989339a 100644
--- a/src/backend/utils/misc/atomic.c
+++ b/src/backend/utils/misc/atomic.c
@@ -64,7 +64,7 @@ int32 compare_and_swap_32(uint32 *dest, uint32 old, uint32 new)
                :"%eax","%ecx","%edx"
                );

-#elif defined(__x86_64__)
+#elif defined(__x86_64__) || defined(__s390x__)
        res = __sync_bool_compare_and_swap(dest, old, new);
```  
 

* Edit files `depends/libhdfs3/src/common/HWCrc32c.cpp` and `./depends/libyarn/src/common/HWCrc32c.cpp` as per **similar diff for both**:

```diff
diff --git a/depends/libyarn/src/common/HWCrc32c.cpp b/depends/libyarn/src/common/HWCrc32c.cpp
index b13bbfa..2888dbe 100644
--- a/depends/libyarn/src/common/HWCrc32c.cpp
+++ b/depends/libyarn/src/common/HWCrc32c.cpp
@@ -26,12 +26,12 @@
 #include <cpuid.h>
 #endif
-#if ((defined(__X86__) || defined(__i386__) || defined(i386) ...
+#if ((defined(__X86__) || defined(__s390x__) || defined(__i386__) || defined(i386) ...
 #if !defined(__SSE4_2__)

 namespace Yarn {
 namespace Internal {

+#if !defined(__s390x__)
 #if defined(__LP64__)
 static inline uint64_t _mm_crc32_u64(uint64_t crc, uint64_t value) {
	 asm("crc32q %[value], %[crc]\n" : [crc] "+r"(crc) : [value] "rm"(value));
@@ -53,7 +53,7 @@ static inline uint32_t _mm_crc32_u8(uint32_t crc, uint8_t value) {
	 asm("crc32b %[value], %[crc]\n" : [crc] "+r"(crc) : [value] "rm"(value));
	 return crc;
 }

+#endif
 }
 }
	@@ -102,11 +102,13 @@ void HWCrc32c::update(const void * b, int len) {
		 assert(0 == reinterpret_cast<uint64_t>(p) % bytes);
			 for (int i = len / bytes; i > 0; --i) {
+#if !defined(__s390x__)
 #if defined(__LP64__)
			 crc = _mm_crc32_u64(crc, *reinterpret_cast<const uint64_t *>(p));
 #else
			 crc = _mm_crc32_u32(crc, *reinterpret_cast<const uint32_t *>(p));
 #endif
+#endif
			 p = p + bytes;
		 }
	@@ -116,6 +118,7 @@ void HWCrc32c::update(const void * b, int len) {
 }
	 void HWCrc32c::updateInt64(const char * b, int len) {
+#if !defined(__s390x__)
	 assert(len < 8);
		 switch (len) {
@@ -149,6 +152,7 @@ void HWCrc32c::updateInt64(const char * b, int len) {
	 case 0:
		 break;
	 }
+#endif
 }
	 }
```


* Build and install libgsasl dependency:    
     
      cd /<source_root>/   
      wget https://ftp.gnu.org/gnu/gsasl/libgsasl-1.8.0.tar.gz  
      tar xf libgsasl-1.8.0.tar.gz  
      cd libgsasl-1.8.0  
      ./configure  
      make  
      sudo make install   


* Set Environment Variables:    
     
      export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/lib:$LD_LIBRARY_PATH  
      sudo ldconfig

* Configure and build HAWQ:    
     
      cd $CODE_BASE  
      ./configure   
      make -j8  
      sudo make install  
      sudo chown -R <hawq_user> /usr/local/hawq    


#### 8) Configure HAWQ before initializing:   

     
* In file `/usr/local/hawq/bin/hawqconfig`, set `sync_host_str` to `localhost` at line 173.

* Also provide values to the below properties in file `/usr/local/hawq/etc/hawq-site.xml`:   
   
    ```  
    hawq_segment_directory  
    hawq_master_directory  
    hawq_master_temp_directory  
    hawq_segment_temp_directory  
    ```   
  
_**Note:** If `localhost` does get resolved via initializing, replace it with equivalent Host IP in file `/usr/local/hawq/etc/hawq-site.xml`_


#### 9) Init/Start HAWQ:  

* Ensure hdfs is running before you initialize HAWQ.
* Follow `https://cwiki.apache.org/confluence/display/HAWQ/Build+and+Install` at section `Init/Start/Stop HAWQ` for initializing HAWQ.


#### 10) Run unit tests(optional):

     cd $CODE_BASE/src/backend
     make unittest-check  

_**Note:** modify below file to add support for big endian in cmockery source code before running tests:_
```diff  
diff --git a/src/test/unit/cmockery/cmockery.c b/src/test/unit/cmockery/cmockery.c
index 6469520..eeb6afe 100644
--- a/src/test/unit/cmockery/cmockery.c
+++ b/src/test/unit/cmockery/cmockery.c

@@ -1302,6 +1305,17 @@ void _will_assign_memory(
        declare_initialize_value_pointer_pointer(assign_data_pointer, assign_data);
        assert_true(memory);
        assert_true(size);
+       #if defined(__s390x__)
+               if(size <= 4)
+               {
+                       memcpy(mem, memory+4, size);
+               }
+               else
+               {
+                       memcpy(mem, memory, size);
+               }
+       #endif
-       memcpy(mem, memory, size);
        assign_data->memory = mem;
```  


## References:   
* https://github.com/apache/incubator-hawq
* https://cwiki.apache.org/confluence/display/HAWQ/Build+and+Install
* https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html
