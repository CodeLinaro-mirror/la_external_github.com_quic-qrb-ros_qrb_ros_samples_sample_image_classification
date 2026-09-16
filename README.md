

<div >
  <h1>AI Sample Resnet101</h1>
  <p align="center">
</div>

![](https://github.com/qualcomm-qrb-ros/qrb_ros_samples/blob/gif/ai_vision/sample_resnet101/resource/output.gif)

---

## 👋 Overview

The `sample_resnet101` is a Python-based ROS node that performs image classification using QNN-based inference.

[ResNet101](https://huggingface.co/qualcomm/ResNet101) is a machine learning model that can classify images from the Imagenet dataset. It can also be used as a backbone in building more complex models for specific use cases.

![image-20250723181610392](./resource/pipeline2.png)

| Node Name                                                    | Function                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [qrb ros camera](https://github.com/qualcomm-qrb-ros/qrb_ros_camera) | Qualcomm ROS 2 package that captures images with parameters and publishes them to ROS topics. |
| image publisher                                              | Publishes image data to a ROS topic—can be camera frames, local files, or processed outputs. |
| image classification preprocess                              | Subscribes to image data, reshapes/resizes it, and republishes it to a downstream topic. |
| [qrb ros nn interface](https://github.com/qualcomm-qrb-ros/qrb_ros_nn_inference) | Loads a trained AI model, receives preprocessed images, performs inference, and publishes results. |
| image classification postprocess                             | Matches inference output with label files and converts results into human-readable form. |

## 🔎 Table of contents

  * [Used ROS Topics](#-used-ros-topics)
  * [Supported targets](#-supported-targets)
  * [Installation](#-installation)
  * [Usage](#-usage)
  * [Build from source](#-build-from-source)
  * [Contributing](#-contributing)
  * [Contributors](#%EF%B8%8F-contributors)
  * [FAQs](#-faqs)
  * [License](#-license)

## ⚓ Used ROS Topics 

| ROS Topic                       | Type                                          | Description                    |
| ------------------------------- | --------------------------------------------- | ------------------------------ |
| `/image_raw `                   | `< sensor_msgs.msg.Image> `                   | public image info              |
| `/qrb_inference_input_tensor `  | `< qrb_ros_tensor_list_msgs/msg/TensorList> ` | preprocess message             |
| `/qrb_inference_output_tensor ` | `< qrb_ros_tensor_list_msgs/msg/TensorList> ` | nn interface result with model |
| `/resnet101_results `           | `< sensor_msgs.msg.String> `                  | model output label             |

## 🎯 Supported targets

<table >
  <tr>
    <th>GMSL Camera Support</th>
    <td>LI-VENUS-OX03F10-OAX40-GM2A-118H(YUV)</td>
  </tr>
</table>



## 🚀 Usage

<details>
  <summary>Usage details</summary>

```bash
source /opt/ros/jazzy/setup.bash
export ADSP_LIBRARY_PATH="/usr/lib/rfsa/adsp;/usr/lib/rfsa/adsp/hexagon-v81"
export CDSP_LIBRARY_PATH="/vendor/dsp/cdsp0;/usr/lib/rfsa/adsp/hexagon-v81"
ros2 launch sample_resnet101 launch_with_qrb_ros_camera_iq10.py
```

When using this launch script, it will use the default parameters:

```py
DeclareLaunchArgument(
'image_path',
default_value=os.path.join(package_path, 'glasses.jpg'),
description='Path to the image file'
)

# Node for image_publisher
image_publisher_node = Node(
package='image_publisher',  
executable='image_publisher_node', 
namespace=namespace,
name='image_publisher_node', 
output='screen', 
parameters=[
{'filename': image_path},  
{'rate': 10.0},  # Set the publishing rate to 10 Hz
]
)
```

It will send local glasses.jpg file, and outputs image at `10` Hz. 

The output for these commands:

```
ubuntu@ubuntu:~/fulan/sample_resnet101$ ros2 launch sample_resnet101 launch_with_image_publisher.py
[INFO] [launch]: All log files can be found below /home/ubuntu/.ros/log/2025-11-13-06-59-30-271923-ubuntu-19419
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [image_publisher_node-1]: process started with pid [19443]
[INFO] [qrb_ros_resnet101-2]: process started with pid [19444]
[INFO] [component_container-3]: process started with pid [19445]
[INFO] [qrb_ros_resnet101_posprocess-4]: process started with pid [19446]
[image_publisher_node-1] /opt/ros/jazzy/lib/image_publisher/image_publisher_node: /lib/aarch64-linux-gnu/libOpenCL.so.1: no version information available (required by /lib/aarch64-linux-gnu/libavutil.so.58)
[image_publisher_node-1] /opt/ros/jazzy/lib/image_publisher/image_publisher_node: /lib/aarch64-linux-gnu/libOpenCL.so.1: no version information available (required by /lib/aarch64-linux-gnu/libavutil.so.58)
[component_container-3] [INFO] [1763017170.922404357] [container]: Load Library: /opt/ros/jazzy/lib/libqrb_ros_inference_node.so
[component_container-3] [INFO] [1763017170.925104647] [container]: Found class: rclcpp_components::NodeFactoryTemplate<qrb_ros::nn_inference::QrbRosInferenceNode>
[component_container-3] [INFO] [1763017170.925156575] [container]: Instantiate class: rclcpp_components::NodeFactoryTemplate<qrb_ros::nn_inference::QrbRosInferenceNode>
[component_container-3] [QRB INFO] Loading model from binary file: /opt/model/ResNet101_w8a8.bin
[component_container-3]  <W> Initializing HtpProvider
[component_container-3] [QRB INFO] /usr/lib/libQnnHtp.so initialize successfully
[image_publisher_node-1] [INFO] [1763017171.015774965] [image_publisher_node]: Reset filename as '/home/ubuntu/fulan/sample_resnet101/install/sample_resnet101/share/sample_resnet101/glasses.jpg'
[image_publisher_node-1] [INFO] [1763017171.016006842] [image_publisher_node]: File name for publishing image is: /home/ubuntu/fulan/sample_resnet101/install/sample_resnet101/share/sample_resnet101/glasses.jpg
[image_publisher_node-1] [INFO] [1763017171.049932058] [image_publisher_node]: Flip horizontal image is: false
[image_publisher_node-1] [INFO] [1763017171.050000809] [image_publisher_node]: Flip flip_vertical image is: false
[image_publisher_node-1] [INFO] [1763017171.051078842] [image_publisher_node]: no camera_info_url exist
[component_container-3] /prj/qct/webtech_scratch20/mlg_user_admin/qaisw_source_repo/rel/qairt-2.39.0/release/snpe_src/avante-tools/prebuilt/dsp/hexagon-sdk-5.5.5/ipc/fastrpc/rpcmem/src/rpcmem_android.c:38:dummy call to rpcmem_init, rpcmem APIs will be used from libxdsprpc
[component_container-3] [QRB INFO] Qnn device initialize successfully
[component_container-3]  <W> Logs will be sent to the system's default channel
[component_container-3]  <W> m_CFBCallbackInfoObj is not initialized, return emptyList
[component_container-3]  <W> Logs will be sent to the system's default channel
[component_container-3] [QRB INFO] Initialize Qnn graph from binary file successfully
[component_container-3] [INFO] [1763017171.102869931] [nn_inference_node]: Inference init successfully!
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/nn_inference_node' in container '/container'


```

Then you can check ROS topics with the name`/resnet101_output` in other shell terminal

```bash
ros2 topic echo /resnet101_output
data: 'sunglass
  '
```

</details>

## 🤝 Contributing

We love community contributions! Get started by reading our [CONTRIBUTING.md](CONTRIBUTING.md).<br>
Feel free to create an issue for bug report, feature requests or any discussion💡.

## ❤️ Contributors

Thanks to all our contributors who have helped make this project better!

<table>
  <tr>
    <td align="center"><a href="https://github.com/quic-fulan"><img src="https://avatars.githubusercontent.com/u/129727781?v=4" width="100" height="100" alt="quic-fulan"/><br /><sub><b>quic-fulan</b></sub></a></td>
  </tr>
</table>


## ❔ FAQs

<details>
<summary>Why only output text result?</summary><br>
Post-processed text output is useful for integration into other ROS-based demo samples.
</details>


## 📜 License

Project is licensed under the [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html) License. See [LICENSE](./LICENSE) for the full license text.
