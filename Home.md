#Day2

Welcome to the task-app wiki!
#Day-->02
Docker-->In Devops,Docker is a platform that utilizes containerzation to package and deploy application. It allows developers to bundle their application code, rutime, system tool

mkdir myapp-->Make the directory of myapp
cd myapp
touch Dockerfile

FROM alpine
RUN apk add --no-cache curl
CMD ["echo", :Hello from Docker!"]

cat Dockerfile

docker build -t my-apline-app,-->Convert to image
docker run my-alpine-app

Afternoon Session
rm-->To remove the file

mkdir myapp && cd myapp
touch dockerfile --> To create a app.py file

FROM python:3
WORKDIR /app
COPY. /app
RUN pip install flask
CMD ["python", "app.py"]

touch app.py
past in file to created app.py
from flask import Flask
app Flask (_name)

@app.route("/")
def index():
return "Hello, Web from Docker!"

1f_name="main":
app.run(host="0.0.0.0")

docker build -t flask-app->build the application (convert to image)
docker run -p 5000:5000 flask-app-> run in part 5000

 

