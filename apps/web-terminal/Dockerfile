FROM alpine:3.23

ARG TARGETARCH
ARG KUBECTL_VERSION=v1.37.3

RUN apk add --no-cache \
    bash \
    curl \
    ca-certificates \
    ttyd

RUN curl -fsSL \
      "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
      -o /tmp/kubectl \
    && curl -fsSL \
      "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256" \
      -o /tmp/kubectl.sha256 \
    && echo "$(cat /tmp/kubectl.sha256)  /tmp/kubectl" | sha256sum -c - \
    && install -m 0755 /tmp/kubectl /usr/local/bin/kubectl \
    && rm -f /tmp/kubectl /tmp/kubectl.sha256

RUN addgroup -g 10001 reviewer \
    && adduser -D -u 10001 -G reviewer -s /bin/bash reviewer

ENV HOME=/home/reviewer
ENV TERM=xterm-256color
ENV PS1="reviewer@osc-k8s:\w\$ "

USER 10001:10001

WORKDIR /home/reviewer

EXPOSE 7681

CMD ["ttyd", "-W", "-O", "-p", "7681", "-m", "2", "bash", "--noprofile", "--norc"]