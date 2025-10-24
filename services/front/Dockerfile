ARG NODE_VERSION=''
FROM node:${NODE_VERSION:+${NODE_VERSION}-}alpine

ENV TZ=Asia/Tokyo

RUN apk add tzdata

WORKDIR /app
