FROM ubuntu:24.04
WORKDIR /usr/apps/curler 
COPY ./script.sh .
RUN apt-get update && apt-get install -y curl  
RUN chmod +x ./script.sh
CMD ["./script.sh"]
