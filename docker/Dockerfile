FROM kalilinux/kali-rolling

LABEL maintainer="PostMetalFun1992"

ARG USERNAME=postmetalfun1992
ARG USER_ID=1000
ARG GROUP_ID=1000

COPY packages.txt /tmp/packages.txt

RUN apt-get update && \
    packages=$(sed -e 's/\r//g' -e 's/#.*//' -e '/^$/d' /tmp/packages.txt | tr '\n' ' ') && \
    echo "Installing packages: $packages" && \
    apt-get install -y --no-install-recommends $packages && \
    rm -rf /var/lib/apt/lists/* /tmp/packages.txt

RUN setcap cap_net_raw,cap_net_admin,cap_net_bind_service+eip /usr/bin/nmap

RUN groupadd -g $GROUP_ID $USERNAME && \
    useradd -m -u $USER_ID -g $GROUP_ID -s /bin/bash $USERNAME

RUN mkdir -p /home/$USERNAME/.msf4 && \
    chown -R $USER_ID:$GROUP_ID /home/$USERNAME/.msf4

WORKDIR /home/$USERNAME
USER $USERNAME

CMD ["/bin/bash"]
