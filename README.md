# Flask Docker Jenkins Application

This project is a simple Flask application that demonstrates how to build a Docker image and automate the deployment process using Jenkins.

## Project Structure

```
flask-docker-jenkins-app
├── app.py                # The main Flask application
├── requirements.txt      # Python dependencies
├── Dockerfile            # Instructions to build the Docker image
├── Jenkinsfile           # Jenkins pipeline configuration
└── README.md             # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.x
- Docker
- Jenkins

### Installation

1. Clone the repository:

   ```
   git clone <repository-url>
   cd flask-docker-jenkins-app
   ```

2. Install the required Python packages:

   ```
   pip install -r requirements.txt
   ```

### Running the Application Locally

To run the Flask application locally, execute the following command:

```
python app.py
```

You can access the application at `http://localhost:8080`.

### Building the Docker Image

To build the Docker image, run the following command in the project directory:

```
docker build -t flask-docker-jenkins-app .
```

### Running the Docker Container

After building the image, you can run the container using:

```
docker run -p 8080:8080 flask-docker-jenkins-app
```

### Jenkins Pipeline

The `Jenkinsfile` defines the CI/CD pipeline for this project. It includes stages for building the Docker image and pushing it to Docker Hub. Make sure to configure your Jenkins environment with the necessary credentials and Docker settings.

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.