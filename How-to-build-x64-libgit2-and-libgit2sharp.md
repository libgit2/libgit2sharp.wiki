# How to build x64 libgit2 and libgit2sharp
Also see: https://github.com/libgit2/libgit2/blob/master/README.md

## I used the following environment:
* Visual Studio 2010 SP1 with VC++
* cmake 2.8.5 (shoud be include in PATH)
* git version 1.7.5.1 (cygwin 1.7.9)

## Step 1: Get the Source Code

~~~
> git clone git://github.com/libgit2/libgit2.git
~~~~

## Step 2: Modify CMakeLists.txt
Start the Visual Studio 2010 x64 Win64 Command Prompt.
Set the cmake path:

~~~
> set PATH=c:\usr\local\cmake2.8\bin;%PATH%
~~~

## Step 3: Modify CMakeLists.txt
I will describe later[1](#note1)

~~~
$ git diff CMakeLists.txt
diff --git a/CMakeLists.txt b/CMakeLists.txt
index 26f00c7..9a1dc18 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -48,7 +48,7 @@ OPTION (THREADSAFE "Build libgit2 as threadsafe" OFF)

 # Platform specific compilation flags
 IF (MSVC)
-       SET(CMAKE_C_FLAGS "/W4 /WX /nologo /Zi")
+       SET(CMAKE_C_FLAGS "/W4 /WX- /nologo /Zi")
        # TODO: bring back /RTC1 /RTCc
        SET(CMAKE_C_FLAGS_DEBUG "/Od /DEBUG /MTd")
        SET(CMAKE_C_FLAGS_RELEASE "/MT /O2")
~~~

## Step 4: Generate the Visual Studio Project

~~~
> cd libgit2
> mkdir buildx64
> cd buildx64
> cmake -G "Visual Studio 10 Win64" -DTHREADSAFE=ON -DCMAKE_INSTALL_PREFIX=../bin/x64 ..
-- Check for working C compiler using: Visual Studio 10 Win64
-- Check for working C compiler using: Visual Studio 10 Win64 -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Configuring done
-- Generating done
-- Build files have been written to: C:/home/takekazu/src/libgit2/buildx64
~~~

## Step 5: Build 

~~~
> cmake --build . --config Release --target install
~~~
You will get C4244, C4267 and C4306 build warnings, just ignore for now.

## Step 6: Build LibGit2Sharp
Change project target from x86 to AnyCPU

~~~
$ git diff  LibGit2Sharp.Tests/LibGit2Sharp.Tests.csproj
diff --git a/LibGit2Sharp.Tests/LibGit2Sharp.Tests.csproj b/LibGit2Sharp.Tests/LibGit2Sharp.Tests.csproj
index ddf10df..8ed5884 100644
--- a/LibGit2Sharp.Tests/LibGit2Sharp.Tests.csproj
+++ b/LibGit2Sharp.Tests/LibGit2Sharp.Tests.csproj
@@ -21,7 +21,7 @@
     <DefineConstants>TRACE;DEBUG;NET35</DefineConstants>
     <ErrorReport>prompt</ErrorReport>
     <WarningLevel>4</WarningLevel>
-    <PlatformTarget>x86</PlatformTarget>
+    <PlatformTarget>AnyCPU</PlatformTarget>
     <DocumentationFile />
   </PropertyGroup>
   <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">

$ git diff  LibGit2Sharp/LibGit2Sharp.csproj
diff --git a/LibGit2Sharp/LibGit2Sharp.csproj b/LibGit2Sharp/LibGit2Sharp.csproj
index e38804e..060bd99 100644
--- a/LibGit2Sharp/LibGit2Sharp.csproj
+++ b/LibGit2Sharp/LibGit2Sharp.csproj
@@ -24,7 +24,7 @@
     <WarningLevel>4</WarningLevel>
     <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
     <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
-    <PlatformTarget>x86</PlatformTarget>
+    <PlatformTarget>AnyCPU</PlatformTarget>
     <CodeAnalysisRuleSet>AllRules.ruleset</CodeAnalysisRuleSet>
   </PropertyGroup>
   <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
~~~

## Step 7: Run LibGit2Sharp.Test
Results total 220, errors 0, failures 0, ignored 8, 


## libgit2 VS2010 x64 build has lots of warnings 
It has many errors because libgit2 is not LLP64 clean.
When using 64 bit linux use LP64 model. LP64 and LLP64 is a little different.
In this time I just change /WX compiler option /WX-
See: http://en.wikipedia.org/wiki/64-bit
