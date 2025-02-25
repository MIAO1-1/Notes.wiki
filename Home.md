### 📚 机器人学习路线 & 资料

## **1️⃣ 机械结构 & 电机控制**
### **📘 推荐书籍**
- 《机器人动力学与控制》（MIT 经典教材）
- 《Introduction to Robotics: Mechanics and Control》 - John J. Craig（机器人学经典）
- 《电机控制基础》 - 适合学习 BLDC & 伺服控制

### **🔗 开源项目**
- **Mini Pupper（开源四足机器人）**
  - GitHub: [https://github.com/mangdangroboticsclub/MiniPupper](https://github.com/mangdangroboticsclub/MiniPupper)
- **Mini Cheetah（MIT 开源四足机器人）**
  - GitHub: [https://github.com/mjyc/mini-cheetah](https://github.com/mjyc/mini-cheetah)

### **🛠️ 实践建议**
- 使用 **舵机 + ESP32** 搭建简单四足机器人
- 学习 **步态控制（Trot、Gallop）**

---

## **2️⃣ 传感器 & 计算机视觉**
### **📘 推荐书籍**
- 《机器人感知与智能控制》 - 学习 IMU、摄像头、LiDAR
- 《OpenCV 计算机视觉编程》 - 视觉处理入门

### **🔗 开源项目**
- **MPU6050 姿态融合（Kalman + Complementary Filter）**
  - GitHub: [https://github.com/TKJElectronics/KalmanFilter](https://github.com/TKJElectronics/KalmanFilter)
- **OpenCV 目标跟踪**
  - GitHub: [https://github.com/opencv/opencv](https://github.com/opencv/opencv)

### **🛠️ 实践建议**
- 使用 **MPU6050 + Kalman 滤波** 计算机器人姿态
- 使用 **OpenCV + ESP32** 进行目标跟踪

---

## **3️⃣ 运动控制 & 逆运动学**
### **📘 推荐书籍**
- 《现代机器人学》 - 运动学 & 逆运动学
- 《Fundamentals of Robot Motion》 - 机器人轨迹规划

### **🔗 开源项目**
- **逆运动学（IK）Python 代码**
  - GitHub: [https://github.com/AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
- **步态控制（Gait Control）**
  - GitHub: [https://github.com/ANYbotics/anymal_b_simple_description](https://github.com/ANYbotics/anymal_b_simple_description)

### **🛠️ 实践建议**
- 使用 Python 实现 **2D 机械臂的逆运动学**
- 使用 **MATLAB 或 Python** 画出机器人轨迹

---

## **4️⃣ 嵌入式开发（STM32 & ROS）**
### **📘 推荐书籍**
- 《STM32 参考手册》 - 适合学习嵌入式机器人控制
- 《Programming Robots with ROS》 - ROS 入门必读

### **🔗 开源项目**
- **ROS2 + Gazebo 机器人仿真**
  - GitHub: [https://github.com/ros-simulation/gazebo_ros_pkgs](https://github.com/ros-simulation/gazebo_ros_pkgs)
- **STM32 机器人控制**
  - GitHub: [https://github.com/MCU-Periph/stm32-bldc](https://github.com/MCU-Periph/stm32-bldc)

### **🛠️ 实践建议**
- 使用 **STM32 + BLDC（VESC）** 控制电机
- 在 **Gazebo** 里模拟四足机器人

---

## **5️⃣ AI & SLAM（高阶）**
### **📘 推荐书籍**
- 《深度学习与机器人》 - 学习 AI 视觉
- 《Probabilistic Robotics》 - SLAM 经典书籍

### **🔗 开源项目**
- **SLAM（ORB-SLAM2）**
  - GitHub: [https://github.com/raulmur/ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2)
- **AI 目标检测（YOLOv8）**
  - GitHub: [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)

### **🛠️ 实践建议**
- 使用 **YOLO + OpenCV** 进行目标检测
- 在 **ROS2 里跑 ORB-SLAM2**

---

### **💡 总结学习路径**
- **基础阶段**：搭建 **ESP32 机器人 + OpenCV 视觉**
- **进阶阶段**：练习 **ROS + 逆运动学**
- **高阶阶段**：研究 **SLAM + AI 机器人**

如果需要更详细的代码示例或者教程，可以继续交流！🚀

