# Base Image

FROM ubuntu:latest AS build

WORKDIR /app

COPY . /app

RUN apt-get update && apt-get install -y python3 python3-pip


#Distoless image
FROM gcr.io/distroless/python3
COPY --from=build /app /app

CMD ["/app/app.py"]
