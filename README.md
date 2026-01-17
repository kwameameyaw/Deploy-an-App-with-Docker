<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy an App with Docker

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eb)

**Author:** Kwame Ameyaw  
**Email:** kwameameyaw@aol.com

---

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_c4df13c84)

---

## Introducing Today's Project!

### What is Docker?

Docker is a containerization platform that packages applications and their dependencies into lightweight, portable containers that can run consistently across different environments. It is useful because it eliminates environment-related issues, simplifies application deployment, and makes it easy to move applications from local development to the cloud. I used Docker in this project to build a custom container image, run the application locally, and deploy the same containerized application to AWS Elastic Beanstalk, ensuring consistent behavior from development through production.

### One thing I didn't expect...

One thing I didn’t expect in this project was how even small changes to the application, like updating a single HTML file, still required rebuilding the Docker image and redeploying it before the updates appeared in the live environment. This helped me better understand how container images are immutable and why rebuilding and redeploying are core parts of a container-based workflow.

### This project took me...

This project took me approximately an hour to complete, including setting up Docker, building and running containers locally, and deploying the application to AWS Elastic Beanstalk. The most challenging part was understanding how container images work and remembering to rebuild and redeploy the image whenever I made changes to the application. It was most rewarding to see my containerized application successfully deployed and accessible on the web, confirming that everything worked from local development through to a live cloud environment.

---

## Understanding Containers and Docker

### Containers

Containers are lightweight, portable units that package an application together with everything it needs to run, such as code, runtime, libraries, and system dependencies. They run in isolated environments while sharing the host operating system’s kernel. They are useful because they ensure consistency across development, testing, and production environments, reduce “it works on my machine” issues, and allow applications to start quickly with minimal overhead. Containers also make it easier to deploy, scale, and manage applications in the cloud, which is why they’re widely used in modern DevOps and CI/CD workflows.

A container image is a read-only template that contains everything needed to run an application, including the application code, runtime, libraries, dependencies, and configuration.

### Docker

Docker is a containerization platform that allows you to build, package, and run applications inside containers. It provides the tools and standards needed to create container images and run them consistently across different environments, from a developer’s laptop to cloud infrastructure. Docker Desktop is a desktop application that makes it easy to use Docker on your local machine. It includes Docker Engine, Docker CLI, and a graphical interface, allowing you to build images, run containers, and manage them locally without complex setup.

The Docker daemon is the background service that runs on your machine and does the heavy lifting for Docker. It listens for commands from the Docker client and is responsible for building images, running containers, managing networks, and handling storage.

---

## Running an Nginx Image

Nginx is a high-performance web server that serves web content to users over HTTP and HTTPS. It’s commonly used to host websites, serve static files, and act as a reverse proxy or load balancer. In containerized applications, Nginx is often used because it’s lightweight, fast, and reliable, making it ideal for running inside Docker containers and serving web pages efficiently.

The command I ran to start a new container launched an Nginx web server inside a Docker container. As a result, the Nginx container starts running in the background, and its default webpage becomes accessible in a web browser via port 80.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_6245f5bb10)

---

## Creating a Custom Image

The Dockerfile is a text file that contains a set of instructions telling Docker how to build a container image. It defines things like the base image to use, which files to include, commands to run during the build process, and how the container should start.

My Dockerfile tells Docker three things: Use the latest Nginx image as the base for my container, copy my custom index.html file into the container so Nginx serves it, and open port 80 in the container so the web server can accept incoming traffic.

The command I used to build a custom image with my Dockerfile was 'docker build -t my-web-app .' The '.' at the end of the command tells Docker to use the current directory as the build context.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_4c741d1913)

---

## Running My Custom Image

There was an error when I ran my custom image because there was an existing container still using the default Docker network, so Docker couldn’t remove or reuse it. I resolved this by stopping and removing the running container attached to that network port.

The container image is the built blueprint (my-web-app) that contains everything needed to run the application, including the base Nginx image, my index.html file, and configuration. It’s read-only and can be reused to create multiple containers. The container is the running instance of that image. It’s the live environment where Nginx serves my webpage, with its own network, filesystem, and process space. I can start, stop, and interact with the container without changing the original image.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_74b5c3d619)

---

## Elastic Beanstalk

Elastic Beanstalk is an AWS managed service that makes it easy to deploy, run, and scale applications without having to manage the underlying infrastructure. It automatically handles tasks like provisioning servers, load balancing, scaling, and monitoring.

Deploying my custom image with Elastic Beanstalk took me approximately two minutes, including creating the Elastic Beanstalk environment, configuring the Docker platform, and waiting for the application to become healthy and publicly accessible.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_26d5573b23)

---

## Deploying App Updates

To learn how to deploy app updates with Elastic Beanstalk, I updated my app by modifying the index.html file to include new content and a custom image. I verified those changes by opening my index.html file with my web browser.

My app updates didn’t show up in my live environment immediately because Elastic Beanstalk was still running the previous Docker image, and simply changing the index.html file locally doesn’t automatically update the deployed container. To deploy my changes, I only had to rebuild the Docker image and redeploy the updated application to Elastic Beanstalk, which replaced the old container with the new version containing my changes.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-compute-eb_5b7034684)

---

---
