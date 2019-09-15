## 1.下载安装 anaconda https://www.anaconda.com/distribution/
## 2.添加国内镜像源：
  ### vi ~/.condarc
  ###    替换成如下内容：
```
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  msys2: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  bioconda: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  menpo: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  pytorch: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud

```
## 3.pip China source
    vim ~/.pip/pip.conf
  ```
[global]
timeout = 6000
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = pypi.tuna.tsinghua.edu.cn
  ```
## 4.wacht cudn
    watch  -n 0.1 nvidia-smi

## 5.导入环境：
  ### conda env create -f python36_pytorch0.4.1_cuda8.0.yml 
  ### python36_pytorch0.4.1_cuda8.0.yml 文件内容如下：
```
name: CenterNet
channels:
  - pytorch
  - defaults
dependencies:
  - _libgcc_mutex=0.1=main
  - blas=1.0=mkl
  - ca-certificates=2019.5.15=1
  - certifi=2019.6.16=py36_1
  - cffi=1.12.3=py36h2e261b9_0
  - freetype=2.9.1=h8a8886c_1
  - intel-openmp=2019.4=243
  - jpeg=9b=h024ee3a_2
  - libedit=3.1.20181209=hc058e9b_0
  - libffi=3.2.1=hd88cf55_4
  - libgcc-ng=9.1.0=hdf63c60_0
  - libgfortran-ng=7.3.0=hdf63c60_0
  - libpng=1.6.37=hbc83047_0
  - libstdcxx-ng=9.1.0=hdf63c60_0
  - libtiff=4.0.10=h2733197_2
  - mkl=2019.4=243
  - mkl-service=2.0.2=py36h7b6447c_0
  - mkl_fft=1.0.14=py36ha843d7b_0
  - mkl_random=1.0.2=py36hd81dba3_0
  - ncurses=6.1=he6710b0_1
  - ninja=1.9.0=py36hfd86e86_0
  - numpy=1.16.4=py36h7e9f1db_0
  - numpy-base=1.16.4=py36hde5b4d6_0
  - olefile=0.46=py36_0
  - openssl=1.1.1c=h7b6447c_1
  - pillow=6.1.0=py36h34e0f95_0
  - pip=19.2.2=py36_0
  - pycparser=2.19=py36_0
  - python=3.6.9=h265db76_0
  - readline=7.0=h7b6447c_5
  - setuptools=41.0.1=py36_0
  - six=1.12.0=py36_0
  - sqlite=3.29.0=h7b6447c_0
  - tk=8.6.8=hbc83047_0
  - wheel=0.33.4=py36_0
  - xz=5.2.4=h14c3975_4
  - zlib=1.2.11=h7b6447c_3
  - zstd=1.3.7=h0b5b093_0
  - cuda80=1.0=h205658b_0
  - pytorch=0.4.1=py36_py35_py27__9.0.176_7.1.2_2
  - torchvision=0.2.1=py_2
  - pip:
    - cycler==0.10.0
    - cython==0.29.13
    - easydict==1.9
    - kiwisolver==1.1.0
    - llvmlite==0.29.0
    - matplotlib==3.1.1
    - numba==0.45.1
    - opencv-python==4.1.1.26
    - progress==1.5
    - pyparsing==2.4.2
    - python-dateutil==2.8.0
    - scipy==1.3.1
    - torch==0.4.1.post2
prefix: /home/jack/anaconda3/envs/CenterNet

```




