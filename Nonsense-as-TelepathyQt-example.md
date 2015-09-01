To simplify development process, it is useful to have TelepathyQt, QXmpp and Nonsense in one single project.

Follow script can be used to setup Nonsense as TelepathyQt example with custom QXmpp library AND still have all projects in different directories to keep git operations the same.

Usage:
- `mkdir telepathy-nonsense-bundle; cd telepathy-nonsense-bundle`
- Create a new file in the directory (say, bundle.sh) and copy/paste the script content to the file
- `chmod +x bundle.sh; ./bundle.sh` OR `. bundle.sh`
- The script will create a new directory "bin" and place there some scripts)
- If you want to have a full clone of telepathy-qt and qxmpp repositories, comment out the 3rd line in bin/download.sh (the line is GIT_DEPTH="--depth 1").
- Run `bin/all.sh` script
- TelepathyQt now includes nonsense with qxmpp library as example.
- telepathy-nonsense and qxmpp directories contains the actual source files (exclude CMakeLists.txt).

Script:

    #!/bin/sh
    
    mkdir bin
    cd bin
    
    echo "all.sh"
    cat <<'EOF' > all.sh
    #!/bin/sh
    
    # figure out the absolute path to the script being run a bit
    # non-obvious, the ${0%/*} pulls the path out of $0, cd's into the
    # specified directory, then uses $PWD to figure out where that
    # directory lives - and all this in a subshell, so we don't affect
    # $PWD
    
    SCRIPTS_DIR=$(cd "${0%/*}" && echo $PWD)
    
    $SCRIPTS_DIR/download.sh
    $SCRIPTS_DIR/link.sh
    $SCRIPTS_DIR/cmake.sh
    
    EOF
    chmod +x all.sh
    
    echo "download.sh"
    cat <<'EOF' > download.sh
    #!/bin/sh
    
    GIT_DEPTH="--depth 1"
    
    git clone https://github.com/TelepathyQt/telepathy-qt.git $GIT_DEPTH
    git clone https://github.com/TelepathyQt/telepathy-nonsense.git
    git clone https://github.com/qxmpp-project/qxmpp.git $GIT_DEPTH
    
    EOF
    chmod +x download.sh
    
    echo "link.sh"
    cat <<'EOF' > link.sh
    #!/bin/sh
    
    CM_DIR=telepathy-qt/examples/nonsense
    TOP_DIR=`pwd`
    mkdir $CM_DIR
    
    cd $CM_DIR
    ln -s $TOP_DIR/telepathy-nonsense/*cc .
    ln -s $TOP_DIR/telepathy-nonsense/*hh .
    ln -s $TOP_DIR/telepathy-nonsense/*.in .
    
    mkdir qxmpp
    
    cd qxmpp
    ln -s $TOP_DIR/qxmpp/src .
    
    EOF
    chmod +x link.sh
    
    echo "cmake.sh"
    cat <<'EOF' > cmake.sh
    #!/bin/sh
    
    CM_DIR=telepathy-qt/examples/nonsense
    TOP_DIR=`pwd`
    
    cd telepathy-qt/examples
    
    if [ `grep nonsense CMakeLists.txt|wc -l` = '0' ]; then
     echo "add_subdirectory(nonsense)" >> CMakeLists.txt
    fi
    
    cd nonsense
    cp $TOP_DIR/telepathy-nonsense/CMakeLists.txt .
    
    # Remove all find_package TelepathyQt
    sed -i '/find_package(TelepathyQt/d' CMakeLists.txt
    
    # Remove all find_package QXmpp
    sed -i '/find_package(QXmpp/d' CMakeLists.txt
    
    # ${QXMPP_INCLUDE_DIR} to qxmpp/src/base and qxmpp/src/client
    sed -i 's/${QXMPP_INCLUDE_DIR}/qxmpp\/src\/base qxmpp\/src\/client/g' CMakeLists.txt
    
    # Replace TelepathyQt CMake-found libraries with TpQt "this-project" ones.
    sed -i 's/\${TELEPATHY_QT._LIBRARIES}/telepathy-qt\${QT_VERSION_MAJOR}/g' CMakeLists.txt
    sed -i 's/\${TELEPATHY_QT._SERVICE_LIBRARIES}/telepathy-qt\${QT_VERSION_MAJOR}-service/g' CMakeLists.txt
    
    sed -i 's/\${QXMPP_LIBRARIES}/qxmpp/g' CMakeLists.txt
    
    echo "add_subdirectory(qxmpp)" >> CMakeLists.txt
    
    cd qxmpp
    wget https://raw.githubusercontent.com/pol51/QXMPP-CMake/master/CMakeLists.txt
    
    echo "remove_definitions(-DQT_NO_CAST_FROM_ASCII)" >> CMakeLists.txt
    
    EOF
    chmod +x cmake.sh

    cd ..
    
    echo "Done."
