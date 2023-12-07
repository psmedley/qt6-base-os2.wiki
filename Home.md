Welcome to the qt6-base-os2 wiki!

Building qtbase?

I use a conf.cmd with the following:<br>
`set LIBS=-lpthread -lcx` <br>
`dash ../configure -prefix /qt6-6.2.x -no-opengl -release -system-sqlite -openssl-linked -no-pch -- -DQT_BUILD_EXAMPLES=ON -DQT_BUILD_TESTS=OFF 2>&1 | tee configure.log`<br>

and build with:<br>
`set beginlibpath=u:\dev\qt6-base-os2\build\lib`<br>
`cmake --build . >stdout 2>stderr`
