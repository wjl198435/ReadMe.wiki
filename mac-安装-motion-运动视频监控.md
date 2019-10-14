### 1.原文链接:https://motion-project.github.io/motion_build.html

     brew install ffmpeg pkg-config libjpeg automake postgresql gettext libmicrohttpd
     cd ~
     git clone https://github.com/Motion-Project/motion.git
     cd motion
     autoreconf -fiv
     ./configure
     make
     make install