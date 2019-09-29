# https://blog.csdn.net/qq_33200967/article/details/80689543 

![版本匹配](https://github.com/wjl198435/Ubuntu16.04-Pytorch-GPU.Readme/blob/master/gpu-cuda-driver%20version_match.png)

# 手动安装（https://blog.csdn.net/beizhengren/article/details/82865330）
## 下载nvidia驱动
   https://www.nvidia.cn/content/DriverDownload-March2009/confirmation.php?url=/XFree86/Linux-x86_64/384.59/NVIDIA-Linux-x86_64-384.59.run&lang=cn&type=geforcem

sudo ./NVIDIA-Linux-x86_64-384.111.run -no-x-check -no-nouveau-check -no-opengl-files

### 最新完整连接：
https://blog.csdn.net/chengyq116/article/details/93765723
## 0.卸载nvidia驱动
```
  sudo apt-get --purge remove nvidia*
  sudo apt autoremove
```
## To remove CUDA Toolkit:
### $ sudo apt-get --purge remove "*cublas*" "cuda*"
    sudo apt-get autoremove --purge "cuda*" 更干净删除
## To remove NVIDIA Drivers:
### $ sudo apt-get --purge remove "*nvidia*"

### 启动界面 
    ### sudo service lightdm restart

# 界面安装
## 1.安装Nvidia driver 
 ###   System Setting -> SoftWare&Updates-> Additions Driver ->Nvidia corporation

## 2.安装cuda8.0 - CUDA Toolkit 8.0 GA2  (https://developer.nvidia.com/cuda-toolkit-archive)
    ### 2.1.cuda-repo-ubuntu1604-8-0-local-cublas-performance-update_8.0.61-1_amd64.deb
    ### 2.2.cuda-repo-ubuntu1604-8-0-local-ga2_8.0.61-1_amd64.deb
## 3.安装cudnn 7.1.4.18-1 for cuda8.0()
  ###  3.1 身份验证登陆：https://developer.nvidia.com/rdp/cudnn-archive
  ###  3.2选择 Download cuDNN v7.1.4 (May 16, 2018), for CUDA 8.0
          ```
            libcudnn7_7.1.4.18-1+cuda8.0_amd64.deb
            libcudnn7-dev_7.1.4.18-1+cuda8.0_amd64.deb
            libcudnn7-doc_7.1.4.18-1+cuda8.0_amd64.deb

          ```

## 4.验证安装：
   ### 4.1.nvidia-smi
   ### 4.2 pytorch 测试代码：
```
import torch
import time

if __name__ == "__main__":
    print(torch.__version__)
    print(torch.cuda.is_available())

    a = torch.randn(10000, 1000)
    b = torch.randn(1000, 2000)

    t0 = time.time()
    c = torch.matmul(a, b)
    print("cpu: ", time.time() - t0)

    device = torch.device('cuda')
    a = a.to(device)
    b = b.to(device)

    t0 = time.time()
    c = torch.matmul(a, b)
    print("gpu1: ", time.time() - t0)

    t0 = time.time()
    c = torch.matmul(a, b)
    print("gpu2: ", time.time() - t0)
```



   