#Base image

FROM python:3.10-slim AS build

WORKDIR /app

COPY . /app

#RUN apt-get update && apt-get install -y python3 python3-pip

#multistage_build
FROM python:3.10-slim

#copy binary from base image
COPY --from=build /app /app

# set the entry point
CMD ["python3","app.py"]
