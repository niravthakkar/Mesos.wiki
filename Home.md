
# Building Apache Mesos 0.28.0
The following build instructions have been tested on SLES12SP1 and RHEL7 on Z systems

##### General Notes:
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it. 

### 1. Install dependencies
##### On SLES12SP1:

```
sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang
```
##### ON RHEL7:
```
sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 python-devel which
```

Export JAVA_HOME and PATH environment variables to point to java-1.8.0 and java-1.8.0/bin respectively.

##### For example on SLES12SP1:
```
export JAVA_HOME=/usr/lib64/jvm/java-1.8.0
export PATH=/usr/lib64/jvm/java-1.8.0/bin:$PATH
```
##### For example on RHEL7:
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0
export PATH=/usr/lib/jvm/java-1.8.0/bin:$PATH
```
##### Maven is also a dependency to build Mesos. Maven can be installed as follows:

```
cd /<source_root>/
wget http://mirror.fibergrid.in/apache/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar zxvf apache-maven-3.3.9-bin.tar.gz
export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
```

### 2. Download and configure latest stable release of Mesos
```
cd /<source_root>/
wget http://www.apache.org/dist/mesos/0.28.0/mesos-0.28.0.tar.gz
tar -zxf mesos-0.28.0.tar.gz
cd mesos-0.28.0
mkdir build
cd build
../configure
```
### 3. Apply patches required for build

```
cd /<source_root>/mesos-0.28.0/3rdparty/libprocess/3rdparty
git clone https://gist.github.com/BennettSmith/7111094
cat 7111094/0001-Add-generic-GCC-support-for-atomic-operations.patch >> protobuf-2.5.0.patch
cat 7111094/0001-Add-generic-gcc-header-to-Makefile.am.patch >>protobuf-2.5.0.patch
```

Add the following content at the end of ```/<source_root>/mesos-0.28.0/3rdparty/leveldb-1.4.patch``` file.
```
diff --git a/port/build_detect_platform b/port/build_detect_platform
--- a/port/atomic_pointer.h  2016-03-08 13:44:18.301665963 +0000
+++ b/port/atomic_pointer.h  2016-03-08 13:44:41.051665963 +0000
@@ -36,6 +36,8 @@
 #define ARCH_CPU_X86_FAMILY 1
 #elif defined(__ARMEL__)
 #define ARCH_CPU_ARM_FAMILY 1
+#elif defined(__s390x__) || defined(__s390__)
+#define ARCH_CPU_S390_FAMILY 1
 #endif

 namespace leveldb {
@@ -83,6 +85,14 @@
 }
 #define LEVELDB_HAVE_MEMORY_BARRIER

+// S390
+#elif defined(ARCH_CPU_S390_FAMILY)
+
+inline void MemoryBarrier() {
+  asm volatile("bcr 15,0" : : : "memory");
+}
+#define LEVELDB_HAVE_MEMORY_BARRIER
+
 #endif

 // AtomicPointer built using platform-specific MemoryBarrier()
@@ -137,6 +147,7 @@
 #undef LEVELDB_HAVE_MEMORY_BARRIER
 #undef ARCH_CPU_X86_FAMILY
 #undef ARCH_CPU_ARM_FAMILY
+#undef ARCH_CPU_S390_FAMILY

 }  // namespace port
 }  // namespace leveldb
diff --git a/port/port_posix.h b/port/port_posix.h
index 485ad10..6a81431 100644
--- a/port/port_posix.h
+++ b/port/port_posix.h
@@ -7,14 +7,19 @@
 #ifndef STORAGE_LEVELDB_PORT_PORT_POSIX_H_
 #define STORAGE_LEVELDB_PORT_PORT_POSIX_H_
 
+#undef PLATFORM_IS_LITTLE_ENDIAN
 #if defined(OS_MACOSX)
   #include <machine/endian.h>
+  #if defined(__DARWIN_LITTLE_ENDIAN) && defined(__DARWIN_BYTE_ORDER)
+    #define PLATFORM_IS_LITTLE_ENDIAN \
+        (__DARWIN_BYTE_ORDER == __DARWIN_LITTLE_ENDIAN)
+  #endif
 #elif defined(OS_SOLARIS)
   #include <sys/isa_defs.h>
   #ifdef _LITTLE_ENDIAN
-    #define LITTLE_ENDIAN
+    #define PLATFORM_IS_LITTLE_ENDIAN true
   #else
-    #define BIG_ENDIAN
+    #define PLATFORM_IS_LITTLE_ENDIAN false
   #endif
 #elif defined(OS_FREEBSD) || defined(OS_OPENBSD) || defined(OS_NETBSD) ||\
       defined(OS_DRAGONFLYBSD)
@@ -31,10 +36,8 @@
 #include <string>
 #include "port/atomic_pointer.h"
 
-#ifdef LITTLE_ENDIAN
-#define IS_LITTLE_ENDIAN true
-#else
-#define IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
+#ifndef PLATFORM_IS_LITTLE_ENDIAN
+  #define PLATFORM_IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
 #endif
 
 #if defined(OS_MACOSX) || defined(OS_SOLARIS) || defined(OS_FREEBSD) ||\
@@ -54,7 +57,8 @@
 namespace leveldb {
 namespace port {
 
-static const bool kLittleEndian = IS_LITTLE_ENDIAN;
+static const bool kLittleEndian = PLATFORM_IS_LITTLE_ENDIAN;
+#undef PLATFORM_IS_LITTLE_ENDIAN
 
 class CondVar;
 
diff --git a/util/coding_test.cc b/util/coding_test.cc
index 4cc856c..2c52b17 100644
--- a/util/coding_test.cc
+++ b/util/coding_test.cc
@@ -51,6 +51,29 @@ TEST(Coding, Fixed64) {
   }
 }
 
+// Test that encoding routines generate little-endian encodings
+TEST(Coding, EncodingOutput) {
+  std::string dst;
+  PutFixed32(&dst, 0x04030201);
+  ASSERT_EQ(4, dst.size());
+  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
+  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
+  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
+  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
+
+  dst.clear();
+  PutFixed64(&dst, 0x0807060504030201ull);
+  ASSERT_EQ(8, dst.size());
+  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
+  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
+  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
+  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
+  ASSERT_EQ(0x05, static_cast<int>(dst[4]));
+  ASSERT_EQ(0x06, static_cast<int>(dst[5]));
+  ASSERT_EQ(0x07, static_cast<int>(dst[6]));
+  ASSERT_EQ(0x08, static_cast<int>(dst[7]));
+}
+
 TEST(Coding, Varint32) {
   std::string s;
   for (uint32_t i = 0; i < (32 * 32); i++) {

```

Add the following include statement in file: ```/<source_root>/mesos-0.28.0/src/linux/fs.cpp```
```
#include <syscall.h>
```
Run ```make``` command in ```/<source_root>/mesos-0.28.0/build``` directory. 
When the following error occurs:
```
src/mt_adaptor.c:487: Error: Unrecognized opcode: `lock'
Makefile:743: recipe for target 'libzkmt_la-mt_adaptor.lo' failed
make[5]: *** [libzkmt_la-mt_adaptor.lo] Error 1
make[5]: Leaving directory '/home/test/mesos-0.28.0/build/3rdparty/zookeeper-3.4.5/src/c'
Makefile:468: recipe for target 'all' failed
make[4]: *** [all] Error 2
make[4]: Leaving directory '/home/test/mesos-0.28.0/build/3rdparty/zookeeper-3.4.5/src/c'
Makefile:777: recipe for target 'zookeeper-3.4.5/src/c/libzookeeper_mt.la' failed
make[3]: *** [zookeeper-3.4.5/src/c/libzookeeper_mt.la] Error 2
make[3]: Leaving directory '/home/test/mesos-0.28.0/build/3rdparty'
Makefile:491: recipe for target 'all-recursive' failed
make[2]: *** [all-recursive] Error 1
make[2]: Leaving directory '/home/test/mesos-0.28.0/build/3rdparty'
Makefile:444: recipe for target 'all' failed
make[1]: *** [all] Error 2
make[1]: Leaving directory '/home/test/mesos-0.28.0/build/3rdparty'
Makefile:730: recipe for target 'all-recursive' failed
make: *** [all-recursive] Error 1
```

Run the following command to apply patch for Zookeeper:
```
cd /<source_root>/mesos-0.28.0/build/3rdparty/zookeeper-3.4.5/src/c
wget https://issues.apache.org/jira/secure/attachment/12570030/mt_adaptor.c.patch 
patch src/mt_adaptor.c mt_adaptor.c.patch
```

### 4. Build mesos 
```
cd /<source_root>/mesos-0.28.0/build
make
```
### 5. Run test cases:
##### Apply patch
```
cd /<source_root>/mesos-0.28.0/build/3rdparty/libprocess/3rdparty/ry-http-parser-1c3624a
``` 
Create a http_patch file with following content:
```
diff --git a/http_parser.c b/http_parser.c
index 9c5640f..5834e65 100644
--- a/http_parser.c
+++ b/http_parser.c
@@ -324,6 +324,7 @@ size_t http_parser_execute (http_parser *parser,
   char c, ch;
   const char *p = data, *pe;
   int64_t to_read;
+  int8_t length;
 
   enum state state = (enum state) parser->state;
   enum header_states header_state = (enum header_states) parser->header_state;
@@ -1460,9 +1461,9 @@ size_t http_parser_execute (http_parser *parser,
       {
         assert(parser->flags & F_CHUNKED);
 
-        c = unhex[(unsigned char)ch];
-        if (c == -1) goto error;
-        parser->content_length = c;
+        length = unhex[(unsigned char)ch];
+        if (length == -1) goto error;
+        parser->content_length = length;
         state = s_chunk_size;
         break;
       }
@@ -1476,9 +1477,9 @@ size_t http_parser_execute (http_parser *parser,
           break;
         }
 
-        c = unhex[(unsigned char)ch];
+        length = unhex[(unsigned char)ch];
 
-        if (c == -1) {
+        if (length == -1) {
           if (ch == ';' || ch == ' ') {
             state = s_chunk_parameters;
             break;
@@ -1487,7 +1488,7 @@ size_t http_parser_execute (http_parser *parser,
         }
 
         parser->content_length *= 16;
-        parser->content_length += c;
+        parser->content_length += length;
         break;
       }
```
Apply the patch and run test cases:
```
patch http_parser.c http_patch
cd /<source_root>/mesos-0.28.0/build
make check
```
Note: Some test cases are skipped here as they marked to be executed as root user. And there are some intermittent test case failures here. 
##### To execute test cases marked for root user, Following are the instructions: 
i. Docker service needs to be running to execute docker related test cases.

ii. These test cases will search for docker binary in /usr/bin folder. If your docker binary is not in this path, Please create symlink in /usr/bin to docker binary.

iii. As part of test cases, docker containers are created by downloading the following images from docker hub. By default these images are amd64 arch images. we need to replace these images with equivalent s390x images for test cases to pass.

a. alpine   -   can be replaced with s390x/busybox image.

b. mesosphere/alpine-expect -   can be replaced with s390x/debian with expect package installed on it.

c. mesosphere/inky - can be built by using the following docker file.

```
FROM busybox
MAINTAINER support@mesosphere.io
CMD ["inky"]
ENTRYPOINT ["echo"]
```
d. tnachen/test-executor - Equivalent image can be built with following steps:
```
Go is required to build the repository,  Go can be build using published recipe(https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)
cd /root 
export GOPATH=/root && export PATH=$GOPATH/bin:$PATH
mkdir -p src/github.com/mesos/mesos-go
cd $GOPATH/src 
git clone https://github.com/tnachen/go-mesos.git github.com/mesos/mesos-go
cd github.com/mesos/mesos-go/examples/
go get github.com/tools/godep
godep restore && go install ./...
In Makefile, remove RACE (currently from line numbers: 2 and 11)
make
```
e. mesosphere/test-executor - steps are same as ```tnachen/test-executor``` but in git clone step URL needs to be changed to ```https://github.com/yifan-gu/go-mesos```. And at the end execute the command: ```cp /root/go-mesos/examples/Godeps/_workspace/src/github.com/mesos/mesos-go/examples/_output/executor /bin/test-executor```
##### Now run test cases as root user:
```
make check
```
### 6. To install:
```
make install
```