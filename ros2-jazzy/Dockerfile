FROM osrf/ros:jazzy-desktop
ARG DEBIAN_FRONTEND=noninteractive

# Install things that need root first
RUN apt-get update && apt-get install -y sudo vim git fonts-font-awesome curl wget zsh tmux \
 && echo "ubuntu ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu \
 && chmod 0440 /etc/sudoers.d/ubuntu \
 && chsh -s /bin/zsh ubuntu \
 && mkdir -p /app && chown ubuntu:ubuntu /app

USER ubuntu
WORKDIR /home/ubuntu/repositories

# Now run the user-specific setup as ubuntu
COPY --chown=ubuntu:ubuntu install-zsh.sh /tmp/install-zsh.sh
RUN chmod +x /tmp/install-zsh.sh && /tmp/install-zsh.sh && rm /tmp/install-zsh.sh
RUN echo 'source /opt/ros/jazzy/setup.zsh' >> /home/ubuntu/.zshrc

SHELL ["/bin/zsh", "-c"]
CMD ["/bin/zsh"]
