# Docker Comprehensive Speaker Notes
## A Detailed Teaching Guide for Docker Fundamentals

### Table of Contents
1. [Docker Object Types](#docker-object-types)
2. [Docker Images Overview](#docker-images-overview)
3. [Docker Containers](#docker-containers)
4. [Services and Tasks](#services-and-tasks)
5. [Dockerfile and BuildKit](#dockerfile-and-buildkit)
6. [Docker Layers and Image Management](#docker-layers-and-image-management)
7. [Docker Registry and Docker Hub](#docker-registry-and-docker-hub)
8. [Docker Content Trust](#docker-content-trust)
9. [Image and Container Cleanup](#image-and-container-cleanup)

---

## Docker Object Types

### Introduction
**Speaker Notes:** Welcome to this section on Docker objects. Think of Docker as a complete ecosystem with different components working together, just like how a car has an engine, wheels, steering wheel, etc. Each component has a specific purpose.

### What are Docker Objects?
Docker consists of various objects that are required to fulfill the objective of using Docker. These objects work together to create a complete containerization solution.

**Key Teaching Points:**
- **Analogy:** Compare Docker objects to building blocks - each block has a specific purpose and they work together to build something bigger
- **Real-world example:** Like a restaurant kitchen where you have ingredients (images), cooking processes (containers), recipes (Dockerfiles), and serving systems (services)

### Main Docker Objects:
1. **Images** - The blueprints or templates
2. **Containers** - Running instances of images
3. **Networks** - Communication channels between containers
4. **Volumes** - Persistent data storage
5. **Services** - Scaled applications across multiple containers
6. **Swarm** - Cluster of Docker engines

**Teaching Tip:** Use the analogy of a blueprint (image) vs. an actual house (container) - you can build multiple houses from one blueprint.

---

## Docker Images Overview

### What is a Docker Image?

**Speaker Notes:** An image is like a snapshot or template that contains everything needed to run an application. Think of it as a recipe that includes all ingredients and instructions.

#### Key Concepts:

**1. Read-only Template**
- An image is a read-only template with instructions for creating a Docker container
- Contains the application code, runtime, libraries, environment variables, and configuration files
- **Analogy:** Like a CD/DVD - you can read from it but can't modify the original

**2. Dockerfile Connection**
- Images are built using Dockerfiles
- Each instruction in a Dockerfile creates a layer in the image
- **Teaching Note:** Mention that "Dockerfile and its instructions will be discussed later in detail and there will be demos on the same"

#### Layered Architecture Benefits:
- **Lightweight:** Only changed layers need to be rebuilt
- **Fast:** Reuses existing layers when possible
- **Efficient:** Shares common layers between images

**Teaching Example:** 
```
If you have Image A with Ubuntu base + Java
And Image B with Ubuntu base + Python
They share the Ubuntu base layer, saving space!
```

### Image Relationships

#### Parent Image vs Base Image

**Speaker Notes:** This is a crucial concept that often confuses beginners. Use clear examples to differentiate.

**Parent Image:**
- The image your image is based on
- Refers to the `FROM` directive in Dockerfile
- Example: `FROM ubuntu:20.04` - ubuntu:20.04 is the parent image

**Base Image:**
- Has `FROM scratch` in its Dockerfile
- The most fundamental image with no parent
- Usually contains only the bare minimum OS components

**Teaching Analogy:** 
- **Base Image:** Like the foundation of a house
- **Parent Image:** Like the floor you're building on (which sits on the foundation)

#### Image Customization Example:
```
FROM ubuntu:20.04
RUN apt-get update && apt-get install -y apache2
COPY myapp/ /var/www/html/
```
**Explanation:** Starting with Ubuntu parent image, adding Apache web server, and copying your application.

---

## Docker Containers

### What is a Container?

**Speaker Notes:** Now we move from the blueprint (image) to the actual running application (container). This is where the magic happens!

#### Core Definition:
A container is a **runnable instance** of an image. Think of it as bringing your image to life.

#### Key Operations:
- **Create:** Set up a new container from an image
- **Start:** Begin running the container
- **Stop:** Pause the container (can be restarted)
- **Move:** Transfer containers between hosts
- **Delete:** Permanently remove the container

#### Container Characteristics:

**1. Isolation:**
- Containers are well isolated from each other and the host
- Each container has its own:
  - Process space
  - Network interface
  - File system view
- **Analogy:** Like separate apartments in a building - each has its own space but shares the building infrastructure

**2. Configurability:**
You can control isolation levels for:
- **Network:** How containers communicate
- **Storage:** What data persists
- **Resources:** CPU and memory limits

**3. Ephemeral Nature:**
- When a container is removed, non-persistent changes disappear
- Only data in persistent storage (volumes) survives
- **Teaching Point:** Emphasize the importance of volumes for data persistence

### Container Modes

**Speaker Notes:** Containers can run in different modes depending on how you want to interact with them.

#### 1. Interactive Mode
- Allows real-time interaction with the container
- Useful for debugging, testing, or development
- Command: `docker run -it ubuntu bash`

#### 2. Detached Mode  
- Container runs in the background
- Suitable for services, web servers, databases
- Command: `docker run -d nginx`

**Teaching Example:**
- **Interactive:** Like having a conversation with someone
- **Detached:** Like sending a letter - you don't need to wait for immediate response

### Container Interaction with Outside World

**Speaker Notes:** This is a critical concept for understanding how containerized applications serve real users.

#### Port Binding Concept:
- Containers have internal ports
- Host machine has external ports  
- **Port binding** connects external traffic to internal container services

**Example Scenario:**
```
Host Port 8080 → Container Port 80 (Apache)
```
- Users access: `http://localhost:8080`
- Traffic routes to: Apache running on port 80 inside container

**Teaching Note:** "We will discuss ports in detail in upcoming lessons, but remember - without port binding, your containerized web app is like a house with no address!"

---

## Services and Tasks

### Services Overview

**Speaker Notes:** Now we're moving from single containers to managing multiple containers as a coordinated system. This is where Docker becomes truly powerful for production applications.

#### What are Services?
Services allow you to **scale containers across multiple Docker daemons** working together as a swarm.

#### Swarm Architecture:
- **Swarm:** Collection of Docker daemons
- **Managers:** Control and orchestrate the swarm
- **Workers:** Execute the actual work
- **Communication:** All daemons communicate using Docker API

**Teaching Analogy:** Think of a swarm like a company:
- **Managers:** Department heads who make decisions
- **Workers:** Employees who do the actual work
- **Docker API:** Company communication system (email, meetings)

### Work Scheduling in Swarm

**Speaker Notes:** Understanding the workflow is crucial for troubleshooting and optimizing containerized applications.

#### Scheduling Sequence:
1. **Create Service:** `docker service create` or UCP web UI
2. **Request Processing:** Goes to Docker manager node
3. **Task Scheduling:** Manager schedules service on specific nodes
4. **Task Execution:** Each service starts multiple tasks
5. **Lifecycle Management:** Tasks progress through various states

**Teaching Example:**
```
Think of ordering food delivery:
1. You place order (create service)
2. Restaurant receives order (manager node)
3. Restaurant assigns order to delivery driver (schedule task)
4. Driver picks up and delivers (task execution)
5. Order status updates (task states)
```

### Task States Explained

**Speaker Notes:** Tasks have a specific lifecycle. Understanding these states helps in monitoring and troubleshooting.

#### Task State Progression:

**NEW** → **PENDING** → **ASSIGNED** → **ACCEPTED** → **PREPARING** → **STARTING** → **RUNNING** → **COMPLETE**

#### Detailed State Explanations:

**NEW:**
- Task was just initialized
- Like a job posting being created

**PENDING:**
- Resources allocated for the task
- Like reserving a meeting room

**ASSIGNED:**
- Docker assigned task to specific nodes
- Like assigning a project to a team member

**ACCEPTED:**
- Worker node accepted the task
- **Note:** If rejected, state changes to REJECTED

**PREPARING:**
- Docker is preparing the task environment
- Like setting up your workspace before starting work

**STARTING:**
- Docker is starting the task
- Like opening your applications and getting ready

**RUNNING:**
- Task is actively executing
- The actual work is happening

**COMPLETE:**
- Task finished successfully (no error code)
- Job well done!

#### Error States:

**FAILED:**
- Task exited with error code
- Something went wrong during execution

**SHUTDOWN:**
- Docker requested task to shut down
- Planned termination

**REJECTED:**
- Worker node rejected the task
- Usually due to resource constraints or conflicts

**ORPHANED:**
- Node was down too long
- Lost connection to the swarm

**REMOVE:**
- Task isn't terminal but service was removed/scaled down
- Cleanup state

**Teaching Tip:** Draw a flowchart on the board showing state transitions to help visual learners.

---

## Dockerfile and BuildKit

### Dockerfile Overview

**Speaker Notes:** Now we're getting into how to create your own images. This is where you become a Docker developer, not just a user!

#### What is docker build?
The `docker build` command builds an image from a **Dockerfile** and a **context**.

#### Understanding Build Context:
**Context** = Set of files at specified location (PATH or URL)

**Examples:**
- **PATH:** Directory on your local filesystem
- **URL:** Git repository location

**Important:** Context is processed recursively
- PATH includes all subdirectories
- URL includes repository and submodules

#### Basic Build Example:
```bash
$ docker build .
Sending build context to Docker daemon  6.51 MB
```

**Teaching Points:**
- The `.` means current directory
- Docker sends entire context to daemon
- Large contexts = slower builds

### Dockerfile Format and Instructions

**Speaker Notes:** Dockerfile uses a specific syntax. Think of it as a recipe with step-by-step instructions.

#### Basic Format:
```dockerfile
# Comment
INSTRUCTION arguments
```

#### Essential Instructions:
- **FROM:** Base image to start from
- **RUN:** Execute commands in new layer  
- **CMD:** Default command to run
- **COPY/ADD:** Copy files into image
- **EXPOSE:** Document which ports the app uses
- **ENV:** Set environment variables
- **WORKDIR:** Set working directory

**Teaching Note:** "We'll dive deep into each instruction with hands-on examples in our next session."

### BuildKit Introduction

**Speaker Notes:** BuildKit is Docker's modern build engine. It's like upgrading from an old car to a Tesla - same destination, much better performance!

#### What is BuildKit?
- New integrated tool for building images
- Requires Docker daemon running
- Similar to `docker run` but with security restrictions
- **Security:** No volumes, no privileged mode

#### Core Purpose:
Toolkit for converting source code to build artifacts in an **efficient, expressive, and repeatable** manner.

### BuildKit Benefits

**Speaker Notes:** These benefits directly translate to better developer experience and faster CI/CD pipelines.

#### Performance Improvements:
1. **Unused Stage Detection:** Skip executing unused build stages
2. **Parallel Building:** Build independent stages simultaneously  
3. **Incremental Transfers:** Only transfer changed files between builds
4. **Smart Context Handling:** Skip transferring unused files
5. **External Dockerfile Support:** Use advanced Dockerfile features

#### Operational Benefits:
1. **No Side Effects:** Doesn't create intermediate images/containers
2. **Intelligent Caching:** Prioritizes build cache for automatic pruning
3. **Backward Compatibility:** Works with existing Dockerfiles

**Teaching Analogy:** 
Traditional build = Cooking one dish at a time
BuildKit = Having multiple chefs cooking different parts of the meal simultaneously

### Installing and Using BuildKit

#### Method 1: Environment Variable (Temporary)
```bash
$ DOCKER_BUILDKIT=1 docker build .
```

#### Method 2: Daemon Configuration (Permanent)
Edit `/etc/docker/daemon.json`:
```json
{
  "features": {
    "buildkit": true
  }
}
```
Then restart Docker daemon.

### Dockerfile Syntax Directive

**Speaker Notes:** This is an advanced feature that allows using custom Dockerfile implementations.

#### Syntax Examples:
```dockerfile
# syntax=[remote image reference]
# syntax=docker/dockerfile
# syntax=docker/dockerfile:1.0
# syntax=docker.io/docker/dockerfile:1
# syntax=docker/dockerfile:1.0.0-experimental
# syntax=example.com/user/repo:tag@sha256:abcdef...
```

**Teaching Note:** "This feature is only enabled with BuildKit backend. It's like choosing different compilers for your code."

---

## Docker Layers and Image Management

### Understanding Docker Layers

**Speaker Notes:** Layers are fundamental to understanding Docker's efficiency. Think of layers like floors in a building - each floor adds something new but builds on what's below.

#### How Layers Work:
- Each Dockerfile instruction creates a new layer
- Layers are stacked to form the complete image
- **Bottom-up construction:**
  - First layer: `FROM` instruction (foundation)
  - Second layer: First `COPY`/`RUN` instruction
  - And so on...

#### Layer Benefits:
1. **Reusability:** Common layers shared between images
2. **Efficiency:** Only changed layers need rebuilding
3. **Caching:** Speeds up subsequent builds

**Teaching Example:**
```dockerfile
FROM ubuntu:20.04        # Layer 1
RUN apt-get update       # Layer 2  
COPY app.py /app/        # Layer 3
CMD ["python", "/app/app.py"]  # Layer 4
```

### Containers vs Images: The Layer Difference

**Speaker Notes:** This is a crucial concept that explains why containers can be modified while images cannot.

#### Key Difference:
- **Image:** Read-only layers stacked together
- **Container:** Image + writable layer on top

#### What Happens During Container Operations:
1. **Container Creation:** Adds thin writable layer on top of image
2. **File Modifications:** Stored in writable layer only
3. **Container Deletion:** Writable layer deleted, image unchanged

**Teaching Analogy:**
- **Image:** Published book (can't modify)
- **Container:** Book + sticky notes (your notes don't change the original book)

### Identifying Layers

**Speaker Notes:** Let's get hands-on! Understanding how to inspect layers helps with troubleshooting and optimization.

#### Commands for Layer Inspection:

**Step 1: Get Image ID**
```bash
$ docker images
```

**Step 2: Inspect Image Layers**
```bash
$ docker history <IMAGE_ID>
```

**Alternative: Detailed Layer Info**
```bash
$ docker inspect <IMAGE_ID>
```

**Teaching Exercise:** "Create at least 2 images using Dockerfile, then use these commands to explore their layers."

### Container Size on Disk

**Speaker Notes:** Understanding container sizing is crucial for resource management and troubleshooting storage issues.

#### Checking Container Sizes:
```bash
$ docker ps -s
```

#### Size Columns Explained:

**size:**
- Amount of data in the writable layer
- Data unique to this container
- **Example:** Log files, temporary files, user uploads

**virtual size:**
- Read-only image data + writable layer size
- **Important:** This can be misleading!

#### Size Calculation Reality:
- **Two containers from same image:** Share 100% of read-only data
- **Containers from different images:** Share common layers only
- **Total disk usage ≠ Sum of virtual sizes**

**Formula for multiple containers from same image:**
```
Total Size = SUM(writable layer sizes) + One image size
```

### Ways Containers Use Disk Space

**Speaker Notes:** Containers consume disk space in several ways. Understanding these helps with capacity planning.

#### Primary Disk Usage Areas:
1. **Image Layers:** Base image data (shared)
2. **Writable Layer:** Container-specific changes
3. **Volumes:** Persistent data storage
4. **Logs:** Container output logs
5. **Metadata:** Container configuration and state

### Image Flattening

**Speaker Notes:** Flattening is like compressing multiple layers into a single layer. It has pros and cons.

#### What is Flattening?
Converting multiple layers into a single layer to:
- Reduce image size
- Simplify distribution
- Remove build history

#### Important Notes:
- **Only containers can be flattened** (not images directly)
- **Process:** Image → Container → Export → Import
- **Trade-off:** Loses layer history and caching benefits

#### Flattening Process:
1. Create container from image
2. Export container to tarball
3. Import tarball as new image

**Teaching Warning:** "This method does not preserve the history of the container."

### Docker Commit

**Speaker Notes:** Docker commit lets you save container changes as a new image. It's like taking a snapshot of your work.

#### When to Use Docker Commit:
- Debug a container by making changes
- Export a working dataset
- Save configuration changes
- Create templates from modified containers

#### Basic Commit Process:
```bash
$ docker ps                                    # Find container ID
$ docker commit <CONTAINER_ID> <repository:tag>  # Create new image
$ docker images                                # Verify new image
```

#### Advanced Commit Options:

**--pause (default: true):**
- Pauses container during commit
- Prevents data corruption
- Use `--pause=false` for uninterrupted service

**--change option:**
Apply Dockerfile instructions to committed image:
```bash
$ docker commit --change="CMD ['nginx']" <CONTAINER_ID> my-nginx:v1
```

**Supported instructions:** CMD, ENTRYPOINT, ENV, EXPOSE, LABEL, ONBUILD, USER, VOLUME, WORKDIR

### Practical Commit Example

**Speaker Notes:** Let's walk through a real-world example of modifying and committing a container.

#### Scenario: Creating Custom NGINX Template

**Step 1: Pull and Run Base Image**
```bash
$ docker pull nginx
$ docker run --name nginx-template-base -p 8080:80 -e TERM=xterm -d nginx
```

**Step 2: Access and Modify Container**
```bash
$ docker exec -it <CONTAINER_ID> bash
# Inside container:
apt-get update
apt-get install nano
apt-get install build-essential  
apt-get install php7.4
exit
```

**Step 3: Commit Changes**
```bash
$ docker commit <CONTAINER_ID> nginx-template
```

**Step 4: Use New Template**
```bash
$ docker run --name nginx-dev -p 8080:80 -e TERM=xterm -d nginx-template
```

**Teaching Point:** "Now you have a reusable template with all your tools pre-installed!"

### Image Tagging

**Speaker Notes:** Tags are like version labels for your images. They help organize and identify different versions.

#### What are Tags?
Tags convey useful information about specific image versions or variants.

#### Tagging During Build:
```bash
$ docker build -t repo_name:version_0.1 .
```

#### Tagging Best Practices:
- **Semantic versioning:** v1.0.0, v1.0.1, v2.0.0
- **Environment tags:** dev, staging, prod
- **Feature tags:** with-ssl, minimal, full

**Teaching Example:**
```bash
$ docker build -t myapp:v1.0.0 .
$ docker tag myapp:v1.0.0 myapp:latest
$ docker tag myapp:v1.0.0 myapp:stable
```

### Image Filtering

**Speaker Notes:** Filtering helps you find specific images in large repositories. It's like having a search function for your image library.

#### Show Untagged (Dangling) Images:
```bash
$ docker images --filter "dangling=true"
```
**Use case:** Find orphaned images taking up space

#### Filter by Label:
```bash
$ docker images --filter "label=com.example.version"
$ docker images --filter "label=com.example.version=1.0"
```

#### Filter by Time:
```bash
$ docker images --filter "before=image1"
$ docker images --filter "since=image3"
```

#### Filter by Reference Pattern:
```bash
$ docker images --filter=reference='busy:libc'
$ docker images --filter=reference='busy:uclibc' --filter=reference='busy:glibc'
```

### Output Formatting

**Speaker Notes:** Custom formatting helps you extract exactly the information you need, especially useful for scripts and automation.

#### Available Placeholders:
- `.ID`: Image ID
- `.Repository`: Image repository
- `.Tag`: Image tag  
- `.Digest`: Image digest
- `.CreatedSince`: Time elapsed since creation
- `.CreatedAt`: Creation timestamp
- `.Size`: Image disk size

#### Example Usage:
```bash
$ docker images --format "table {{.ID}}\t{{.Repository}}\t{{.Tag}}"
```

### Basic Image Commands

**Speaker Notes:** These are your everyday tools for image management. Master these commands for efficient Docker workflows.

#### Essential Commands:

**docker image ls (or docker images):**
- Lists all images
- **Scenarios:** Inventory check, finding image IDs, checking sizes

**docker image rm (or docker rmi):**  
- Removes images
- **Scenarios:** Cleanup, freeing disk space, removing outdated versions

**docker image prune:**
- Removes dangling images by default
- **Scenarios:** Automated cleanup, reclaiming space

#### Prune Options:
```bash
$ docker image prune          # Remove dangling images
$ docker image prune -a       # Remove all unused images
$ docker image prune --filter "until=24h"  # Remove images older than 24h
```

**Teaching Tip:** "Always demonstrate these commands with various options. Include scenarios where each command would be most useful."

### Copy-on-Write Strategy

**Speaker Notes:** This is the underlying technology that makes Docker layers efficient. It's like having a smart filing system that avoids duplication.

#### How Copy-on-Write Works:
1. **Multiple containers share read-only layers**
2. **When container modifies a file:**
   - File is copied from read-only layer to writable layer
   - Modification happens in writable layer
   - Original file in read-only layer remains unchanged

#### Benefits:
- **Space efficiency:** No duplication until modification needed
- **Fast container startup:** No need to copy entire image
- **Layer sharing:** Common layers shared across containers

**Teaching Analogy:** Like a library where everyone can read the same book, but if someone wants to make notes, they get their own copy to write in.

---

## Docker Registry and Docker Hub

### Docker Registry Overview

**Speaker Notes:** A registry is like a library or warehouse for Docker images. It's where you store, organize, and distribute your containerized applications.

#### What is a Docker Registry?
The Registry is a **stateless, highly scalable server-side application** that stores and lets you distribute Docker images.

#### Key Characteristics:
- **Stateless:** No persistent connections or sessions
- **Scalable:** Handles multiple concurrent requests
- **Compatible:** Works with Docker engine version 1.6.0+
- **Open Source:** Apache license (permissive)

### Why Use a Registry?

**Speaker Notes:** Understanding the "why" helps students appreciate when and how to use registries in real projects.

#### Primary Use Cases:

**1. Control Image Storage:**
- Decide exactly where your images are stored
- Meet compliance and security requirements
- **Example:** Healthcare apps requiring on-premises storage

**2. Own Your Distribution Pipeline:**
- Complete control over how images are distributed
- Custom access controls and permissions
- **Example:** Enterprise environments with strict security policies

**3. Integration with Development Workflow:**
- Seamlessly integrate with CI/CD pipelines
- Automate image builds and deployments
- **Example:** Automatic builds triggered by code commits

### Registry Alternatives

**Speaker Notes:** Present options so students can choose the best solution for their needs.

#### Option 1: Docker Hub (Recommended for Beginners)
- **Pros:** Zero maintenance, ready-to-go solution
- **Features:** Free hosting, organization accounts, automated builds
- **Best for:** Learning, small projects, open source

#### Option 2: Docker Trusted Registry (Enterprise)
- **Pros:** Commercial support, enterprise features
- **Features:** Advanced security, compliance tools
- **Best for:** Large organizations, production environments

#### Option 3: Self-Hosted Registry
- **Pros:** Complete control, customization
- **Cons:** Requires maintenance and infrastructure
- **Best for:** Specific compliance needs, custom workflows

### Docker Hub Deep Dive

**Speaker Notes:** Docker Hub is like GitHub for Docker images. Most students will start here.

#### What is Docker Hub?
- Free-to-use hosted registry
- Public and private repositories
- Integration with development workflows
- Community images and official images

#### Repository Concept:
- **Repository:** Collection of related Docker images
- **Single repository:** Can hold multiple image versions (tags)
- **Organization:** Like folders for grouping related repositories

**Teaching Example:**
```
Repository: nginx
├── nginx:latest
├── nginx:1.20
├── nginx:1.20-alpine
└── nginx:alpine
```

### Creating a Docker Hub Repository

**Speaker Notes:** Walk through the process step-by-step. This is often the first hands-on activity students do.

#### Steps to Create Repository:

**1. Sign up for Docker Hub account**
- Visit hub.docker.com
- Create free account
- Verify email address

**2. Create New Repository**
- Click "Create Repository"
- Choose repository name
- Select public or private
- Add description (optional)

**3. Repository Settings**
- **Name:** Must be unique within your namespace
- **Description:** Helps others understand your image
- **Visibility:** Public (free) or Private (limited free, paid for more)

#### Repository Naming Conventions:
```
Format: [username/]repository[:tag]
Examples:
- nginx (official image)
- myuser/myapp (user image)
- myorg/myapp:v1.0 (with tag)
```

### Private Repositories

**Speaker Notes:** Explain the distinction between public and private, and when to use each.

#### Public vs Private:

**Public Repositories:**
- Visible to everyone
- Can be pulled by anyone
- Good for open source projects
- **Unlimited** public repositories

**Private Repositories:**
- Only accessible to authorized users
- Require authentication to pull
- Good for proprietary applications
- **Limited:** 1 free private repository per personal account

#### Private Repository Features:
- **Team Access:** Control who can push/pull
- **Webhooks:** Integration with CI/CD systems
- **Vulnerability Scanning:** Security analysis of images

**Teaching Note:** "Private repositories are not searchable through docker search command."

### Docker Push Operation

**Speaker Notes:** This is how you upload your images to share them or deploy them. It's like uploading code to GitHub.

#### Push Workflow:

**Step 1: Prepare Your Image**
```bash
# Find container with your changes
$ docker ps

# Commit container to new image  
$ docker commit c16378f943fe rhel-httpd
```

**Step 2: Tag for Registry**
```bash
# Tag image with registry location
$ docker tag rhel-httpd registry-host:5000/myadmin/rhel-httpd
```

**Step 3: Push to Registry**
```bash
$ docker push registry-host:5000/myadmin/rhel-httpd
```

**Step 4: Verify Upload**
```bash
$ docker images
# Should show both local and registry-tagged versions
```

#### Push to Docker Hub Example:
```bash
# Tag for Docker Hub
$ docker tag myapp:latest myusername/myapp:latest

# Push to Docker Hub
$ docker push myusername/myapp:latest
```

### Docker Pull Operation

**Speaker Notes:** Pulling is how you download images. It's the most common Docker operation students will use.

#### Basic Pull Syntax:
```bash
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
```

#### Pull Examples:

**From Docker Hub (default):**
```bash
$ docker pull ubuntu:20.04
$ docker pull nginx:latest
$ docker pull python:3.9-alpine
```

**From Custom Registry:**
```bash
$ docker pull myregistry.local:5000/testing/test-image
```

#### Important Pull Notes:
- **Default registry:** Docker Hub (no registry specified)
- **Default tag:** latest (if no tag specified)  
- **Authentication:** Managed by `docker login`
- **Protocol:** Uses HTTPS by default

#### Registry URL Format:
```
Format: [registry-host[:port]/]username/repository[:tag]
Examples:
- nginx (Docker Hub, latest tag)
- myregistry.com:5000/myapp:v1.0 (custom registry)
- localhost:5000/test-image (local registry)
```

### Registry Security and Authentication

**Speaker Notes:** Security is crucial when dealing with container images, especially in production environments.

#### Authentication Process:
```bash
# Login to registry
$ docker login [registry-url]
Username: myusername
Password: mypassword
Login Succeeded

# Credentials stored in ~/.docker/config.json
```

#### Security Considerations:
- **Secure connections:** Always use HTTPS in production
- **Access tokens:** Use tokens instead of passwords when possible
- **Least privilege:** Grant minimum necessary permissions
- **Regular audits:** Monitor who accesses what images

---

## Docker Content Trust

### Introduction to Docker Content Trust (DCT)

**Speaker Notes:** DCT is like having a digital signature on your images. It ensures you're getting authentic, unmodified images.

#### What is Docker Content Trust?
DCT provides the ability to use **digital signatures** for data sent to and received from remote Docker registries.

#### Key Benefits:
- **Integrity verification:** Ensure images haven't been tampered with
- **Publisher authentication:** Verify who created the image
- **Client-side verification:** Check signatures before using images
- **Runtime verification:** Validate images at deployment time

**Teaching Analogy:** Like having a tamper-evident seal on medicine bottles - you know if someone has modified the contents.

### DCT Key Management

**Speaker Notes:** Keys are the foundation of the trust system. Explain this like a secure building with different levels of access cards.

#### Key Types in DCT:

**1. Offline Key (Root Key):**
- Root of DCT for an image tag
- Stored securely offline
- **Analogy:** Master key that opens everything

**2. Repository/Tagging Keys:**  
- Sign individual tags
- Used for day-to-day operations
- **Analogy:** Department keys for specific areas

**3. Server-Managed Keys:**
- **Timestamp Key:** Provides freshness guarantees
- Managed by the registry server
- **Analogy:** Time-stamping service at a bank

#### Key Set Creation:
Keys are automatically created when DCT operation is first invoked for an image.

### DCT Workflow and Architecture

**Speaker Notes:** Understanding the flow helps troubleshoot issues and implement DCT properly.

#### Publisher Workflow:
1. **Build image:** Create Docker image locally
2. **Sign image:** Use DCT keys to create signature  
3. **Push image:** Upload image and signature to registry
4. **Key management:** Securely store and rotate keys

#### Consumer Workflow:
1. **Enable DCT:** Set DOCKER_CONTENT_TRUST=1
2. **Pull image:** Docker automatically verifies signature
3. **Verification:** Client checks signature against known keys
4. **Use image:** Only use verified, trusted images

#### Trust Granularity:
- **Repository level:** Trust decisions per repository
- **Tag level:** Different tags can have different trust levels
- **Publisher discretion:** Publishers choose which tags to sign

**Example Scenario:**
```
mongo repository has tags:
├── latest (signed)
├── 3.1.2 (signed)  
├── experimental (unsigned)
└── beta (unsigned)
```

### Enabling and Using DCT

**Speaker Notes:** Show practical implementation steps. This is where theory becomes practice.

#### Enabling DCT:

**Method 1: Environment Variable (Temporary)**
```bash
$ export DOCKER_CONTENT_TRUST=1
$ docker pull nginx:latest  # Will verify signature
```

**Method 2: Per-Command**
```bash  
$ DOCKER_CONTENT_TRUST=1 docker pull nginx:latest
```

#### DCT Operations:

**Pushing Signed Images:**
```bash
$ export DOCKER_CONTENT_TRUST=1
$ docker push myregistry/myapp:v1.0
# Will prompt for signing keys if not already configured
```

**Pulling Verified Images:**
```bash
$ export DOCKER_CONTENT_TRUST=1  
$ docker pull myregistry/myapp:v1.0
# Will fail if signature verification fails
```

#### Trust Delegation:
- **Repository owners:** Can delegate signing authority
- **Delegated signers:** Can sign specific tags
- **Key rotation:** Regularly update signing keys for security

---

## Image and Container Cleanup

### Why Cleanup Matters

**Speaker Notes:** Docker can accumulate a lot of data over time. Regular cleanup is like organizing your workspace - it improves performance and prevents issues.

#### Common Cleanup Scenarios:
- **Development environments:** Frequent image builds create many layers
- **CI/CD pipelines:** Automated builds can fill up disk space
- **Production servers:** Long-running systems accumulate unused images
- **Local development:** Testing different images and versions

### Image Pruning

**Speaker Notes:** Pruning is your primary cleanup tool. It's automated cleanup that follows specific rules.

#### Basic Image Prune:
```bash
$ docker image prune
```
**What it removes:** Dangling images (untagged and not referenced by containers)

#### Advanced Pruning Options:

**Remove All Unused Images:**
```bash
$ docker image prune -a
```
**What it removes:** All images not referenced by any container

**Time-Based Pruning:**
```bash  
$ docker image prune --filter "until=24h"
$ docker image prune --filter "until=2022-01-01T00:00:00"
```

**Label-Based Pruning:**
```bash
$ docker image prune --filter "label=maintainer=john"
$ docker image prune --filter "label!=keep"
```

#### Prune Command Options:

**Interactive Confirmation:**
```bash
$ docker image prune  # Prompts for confirmation
$ docker image prune -f  # Force, no confirmation
```

**Dry Run (See What Would Be Removed):**
```bash
$ docker image prune --filter "until=24h" --dry-run
```

### Container Pruning

**Speaker Notes:** Containers also need cleanup, especially stopped containers that are no longer needed.

#### Basic Container Prune:
```bash
$ docker container prune
```
**What it removes:** All stopped containers

#### Container Pruning Options:

**Time-Based Container Cleanup:**
```bash
$ docker container prune --filter "until=24h"
```

**Label-Based Container Cleanup:**
```bash
$ docker container prune --filter "label=environment=test"
```

#### Container States and Cleanup:
- **Running containers:** Never removed by prune
- **Stopped containers:** Removed by basic prune
- **Exited containers:** Removed by basic prune  
- **Created but never started:** Removed by basic prune

### System-Wide Cleanup

**Speaker Notes:** Sometimes you need to clean everything at once. This is the nuclear option for cleanup.

#### Complete System Prune:
```bash
$ docker system prune
```
**Removes:**
- Stopped containers
- Dangling images  
- Unused networks
- Unused build cache

#### Aggressive System Prune:
```bash
$ docker system prune -a
```
**Additionally removes:**
- All unused images (not just dangling)
- All unused volumes

#### System Prune with Filters:
```bash
$ docker system prune --filter "until=72h"
$ docker system prune --filter "label=cleanup=true"
```

### Volume Cleanup

**Speaker Notes:** Volumes persist data, so be extra careful when cleaning them up. Always verify what you're removing.

#### Volume Pruning:
```bash
$ docker volume prune
```
**What it removes:** Volumes not referenced by any container

#### Volume Cleanup Considerations:
- **Data persistence:** Volumes contain important data
- **Backup first:** Always backup before pruning volumes
- **Named volumes:** Explicitly created volumes
- **Anonymous volumes:** Created automatically by containers

### Network Cleanup

**Speaker Notes:** Networks can accumulate over time, especially in development environments with frequent container creation.

#### Network Pruning:
```bash
$ docker network prune
```
**What it removes:** Networks not used by any container

#### Default Networks (Never Removed):
- **bridge:** Default network
- **host:** Host networking
- **none:** No networking

### Cleanup Best Practices

**Speaker Notes:** Establish good cleanup habits to prevent issues before they occur.

#### Automated Cleanup Strategies:

**1. Scheduled Cleanup (Cron Jobs):**
```bash
# Daily cleanup of old images
0 2 * * * /usr/bin/docker image prune -f --filter "until=48h"

# Weekly aggressive cleanup
0 3 * * 0 /usr/bin/docker system prune -af --filter "until=168h"
```

**2. CI/CD Pipeline Cleanup:**
```bash
# After each build
docker image prune -f
docker container prune -f
```

**3. Development Environment Cleanup:**
```bash
# End of day cleanup script
#!/bin/bash
docker container prune -f
docker image prune -f  
docker network prune -f
docker system df  # Show remaining usage
```

#### Cleanup Safety Tips:
1. **Test first:** Use `--dry-run` when available
2. **Backup data:** Especially before volume cleanup
3. **Check dependencies:** Ensure no running services need the resources
4. **Monitor space:** Regular `docker system df` checks
5. **Gradual cleanup:** Start with conservative filters, then expand

#### Monitoring Disk Usage:
```bash
# Overall Docker space usage
$ docker system df

# Detailed breakdown
$ docker system df -v

# Real-time monitoring
$ watch docker system df
```

---

## Conclusion and Best Practices

### Key Takeaways

**Speaker Notes:** Summarize the main concepts to reinforce learning.

#### Essential Concepts Covered:
1. **Docker Objects:** Images, containers, networks, volumes, services
2. **Image Management:** Building, tagging, layering, and distribution  
3. **Container Lifecycle:** Creation, execution, networking, and cleanup
4. **Registry Operations:** Push, pull, and content trust
5. **Maintenance:** Pruning and cleanup strategies

### Recommended Learning Path

**Speaker Notes:** Guide students on next steps for continued learning.

#### Next Steps:
1. **Hands-on Practice:** Build your own images with Dockerfiles
2. **Networking Deep Dive:** Container communication and port mapping
3. **Orchestration:** Docker Swarm and Kubernetes basics
4. **Security:** Image scanning and security best practices
5. **Production Deployment:** Monitoring, logging, and scaling

### Quick Reference Commands

**Speaker Notes:** Provide a cheat sheet for common operations.

```bash
# Image Operations
docker build -t myapp:v1.0 .
docker images
docker image prune -f

# Container Operations  
docker run -d --name myapp -p 8080:80 nginx
docker ps -a
docker container prune -f

# Registry Operations
docker login
docker push myapp:v1.0
docker pull ubuntu:20.04

# Cleanup Operations
docker system prune -f
docker system df
```

**Teaching Note:** "Keep this reference handy during your Docker journey. Practice these commands regularly to build muscle memory!"

---

*This comprehensive guide provides detailed speaker notes for teaching Docker fundamentals. Each section includes explanations, analogies, examples, and teaching tips to help students understand complex concepts in simple terms.*

