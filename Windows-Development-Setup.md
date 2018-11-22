NOTE: This is work-in-progress.

# Basic Steps

- install VS 2017
  - include Windows 10 SDK
  - include C++ 
- install CUDA Toolkit (preferebly v10)
  - open CUDA Sample project
  - right-click bandwidthTest -> retarget to installed SDK version
  - right-click deviceQuery -> retarget to installed SDK version
  - build both
  - run both results in cmd.exe
- install msys2
  - cmd.exe 
    -> execute vcvars64.bat in VS2017_ROOT/VC/Auxiliary/Build/
    -> execute MSYS_ROOT/mingw64.exe
  - update core packages 
    -> `pacman -Suu`
    -> `pacman -Syu`
  - install dev packages
    -> `pacman -S $(cat pkgs.txt)`
  - set up bash environment
    -> `cp epoch.sh /etc/profile.d/`
- install Erlang/OTP 20.3 64-bit Windows version
- install Git bash for Windows
- open Git bash
  - clone epoch repo into MSYS_USER_ROOT/SOME_DEST_FOLDER

Files are at https://gist.github.com/tolbrino/11f511021dd90e031b13ac8272214a40