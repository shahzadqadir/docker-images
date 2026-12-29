FROM golang:tip-alpine3.25

RUN apk add --no-cache bash bash-completion && \
	apk add shadow

RUN useradd -ms /bin/bash script

WORKDIR /home/script

USER script