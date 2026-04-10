FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC

# Basic dependencies
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    gnupg \
    lsb-release \
    software-properties-common \
    build-essential \
    cmake \
    git \
    python3 \
    python3-pip \
    python3-venv \
    sudo \
    && rm -rf /var/lib/apt/lists/*

# Install GPU/graphics libraries for hardware acceleration
RUN apt-get update && apt-get install -y \
    mesa-utils \
    libgl1-mesa-glx \
    libgl1-mesa-dri \
    libglu1-mesa \
    libegl1 \
    libglx0 \
    libxcb-cursor0 \
    && rm -rf /var/lib/apt/lists/*

# Install NVIDIA OpenGL libraries for GPU-accelerated rendering
# Download and extract NVIDIA GL libraries manually to avoid package conflicts
# This matches the host driver (580.126.09) and enables Gazebo to use the GPU
RUN apt-get update \
    && cd /tmp \
    && apt-get download libnvidia-gl-580 \
    && dpkg -x libnvidia-gl-580_*.deb /tmp/nvidia-gl \
    && cp /tmp/nvidia-gl/usr/lib/x86_64-linux-gnu/lib*nvidia* /usr/lib/x86_64-linux-gnu/ || true \
    && mkdir -p /usr/share/glvnd/egl_vendor.d \
    && cp /tmp/nvidia-gl/usr/share/glvnd/egl_vendor.d/* /usr/share/glvnd/egl_vendor.d/ \
    && ldconfig \
    && rm -rf /tmp/nvidia-gl /tmp/libnvidia-gl-580_*.deb \
    && rm -rf /var/lib/apt/lists/*

# Add Gazebo Garden repository (for Ubuntu 22.04)
RUN wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# Install Gazebo Garden with GPU rendering support
RUN apt-get update && apt-get install -y \
    gz-garden \
    libgz-sim7-dev \
    libgz-transport12-dev \
    libgz-msgs9-dev \
    libgz-plugin2-dev \
    libgz-math7-dev \
    libgz-rendering7-dev \
    libgz-rendering7-ogre2 \
    && rm -rf /var/lib/apt/lists/*

# Install ROS 2 Humble (optional, for Crazyswarm2)
RUN curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/ros2.list > /dev/null \
    && apt-get update && apt-get install -y \
    ros-humble-desktop \
    ros-humble-ros-gz \
    ros-humble-motion-capture-tracking-interfaces \
    ros-humble-motion-capture-tracking \
    ros-humble-tf-transformations \
    ros-humble-rmw-cyclonedds-cpp \
    && rm -rf /var/lib/apt/lists/*

# Crazyflie firmware build dependencies
RUN apt-get update && apt-get install -y \
    swig \
    python3-yaml \
    && pip3 install jinja2 \
    && rm -rf /var/lib/apt/lists/*

# Upgrade pip to support PEP 660 editable installs
RUN pip3 install --upgrade pip setuptools wheel

# Python dependencies for cflib
RUN pip3 install --no-cache-dir \
    numpy \
    pyyaml \
    mujoco \
    "typing_extensions<4.13"

# Create non-root user
ARG USERNAME=developer
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && usermod -aG video,render $USERNAME

USER $USERNAME
WORKDIR /workspace

# Install colcon for ROS 2 builds
RUN pip3 install --user colcon-common-extensions

# Set up environment
RUN echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc \
    && echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc \
    && echo "export GZ_SIM_RESOURCE_PATH=/workspace/crazyflie-firmware/tools/crazyflie-simulation/simulator_files/gazebo" >> ~/.bashrc \
    && echo "export GZ_SIM_SYSTEM_PLUGIN_PATH=/workspace/sitl_make/build/build_crazysim_gz" >> ~/.bashrc \
    && echo "export LIBGL_ALWAYS_SOFTWARE=0" >> ~/.bashrc \
    && echo "export LIBGL_ALWAYS_INDIRECT=0" >> ~/.bashrc
