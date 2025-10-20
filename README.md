# Python Data MLOps

A comprehensive Python course covering fundamentals through advanced MLOps practices, including machine learning, data analysis, and deployment workflows.

## Table of Contents

- [Overview](#overview)
- [Course Structure](#course-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Course Modules](#course-modules)
- [MLOps Tools](#mlops-tools)
- [Docker Commands](#docker-commands)
- [Contributing](#contributing)

## Overview

This repository contains a complete Python curriculum designed for machine learning, data science, and MLOps practitioners. The course progresses from Python basics to advanced topics including MLFlow experimentation, Azure Machine Learning, and containerization with Docker.

## Course Structure

The course is organized into 16 main modules:

1. **Python Basics** - Variables, data types, operators
2. **Control Flow** - Conditional statements and loops
3. **Data Structures** - Lists, tuples, sets, and dictionaries
4. **Functions** - Function definitions, lambda functions, map, and filter
5. **Modules** - Importing modules and standard library
6. **File Handling** - File operations and path management
7. **Exception Handling** - Error handling and custom exceptions
8. **Class and Objects** - OOP principles (inheritance, polymorphism, encapsulation, abstraction)
9. **Advanced Python Concepts** - Iterators, generators, and decorators
10. **Data Analysis with Python** - NumPy, Pandas, Matplotlib, Seaborn
11. **Working with Databases** - SQLite3 operations
12. **Logging in Python** - Logging practices and multiple loggers
13. **Flask** - Web framework basics
14. **MLFlow** - Experiment tracking and model management
15. **Docker Basic** - Containerization fundamentals
16. **Azure Machine Learning** - Cloud ML workflows

## Prerequisites

- Basic understanding of programming concepts
- Python 3.12.7 or higher
- Conda or pip for package management
- Docker (for containerization modules)
- Azure account (for Azure ML modules)

## Installation

### 1. Create Conda Environment

```bash
conda create -p venv python==3.12.7
```

### 2. Activate Environment

```bash
conda activate venv/
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Jupyter Kernel

```bash
pip install ipykernel
```

### Required Packages

The `requirements.txt` includes:
- ipykernel
- numpy
- pandas
- matplotlib
- seaborn
- flask
- mlflow
- scikit-learn
- keras
- tensorflow
- hyperopt

## Course Modules

### Python Fundamentals (Modules 1-9)

Each module contains Jupyter notebooks with theory, examples, and assignments:

- [1-Python Basics](1-Python%20Basics/) - Basic syntax, variables, and operators
- [2-Control Flow](2-Control%20Flow/) - If statements, loops (for, while)
- [3-Data Structures](3-Data%20Structures/) - Lists, tuples, sets, dictionaries
- [4-Functions](4-Functions/) - Function basics, lambda, map, filter
- [5-Modules](5-Modules/) - Import statements, standard library
- [6-File Handling](6-File%20Handling/) - File I/O operations
- [7-Exception Handling](7-Exception%20Handling/) - Try-except blocks
- [8-Class And Objects](8-Class%20And%20Objects/) - OOP concepts
- [9-Advance Python Concepts](9-Advance%20Python%20Concepts/) - Iterators, generators, decorators

### Data Analysis & ML (Modules 10-12)

- [10-Data Analysis With Python](10-Data%20Analysis%20With%20Python/)
  - NumPy for numerical computing
  - Pandas for data manipulation
  - Matplotlib and Seaborn for visualization
  - Data cleaning and analysis techniques

- [11-Working With Databases](11-Working%20With%20Databases/)
  - SQLite3 database operations
  - CRUD operations
  - Database queries

- [12-Logging In Python](12-Logging%20In%20Python/)
  - Logging configuration
  - Multiple logger setup
  - Best practices

### Web & MLOps (Modules 13-16)

- [13-Flask](13-Flask/) - Web application development
- [14-MlFlow](14-MlFlow/) - ML experiment tracking and model registry
- [15-Docker-Basic](15-Docker-Basic/) - Container basics and Docker commands
- [16-AzureMachineLearning](16-AzureMachineLearning/) - Azure ML workflows

## MLOps Tools

### MLFlow

MLFlow is used for experiment tracking, model versioning, and deployment.

#### Starting MLFlow UI

```bash
mlflow ui
```

Access the UI at: `http://localhost:5000`

#### Key Features
- Experiment tracking
- Model registry
- Parameter and metric logging
- Artifact storage
- Model deployment

### Azure Machine Learning

The course includes 11 comprehensive notebooks covering:
- Workspace setup
- Data management
- Model training and deployment
- Pipeline creation
- Batch inference
- MLOps best practices

## Docker Commands

### Basic Docker Operations

#### Build Image
```bash
docker build -t welcome-app .
```

#### List Images
```bash
docker images
```

#### Run Container
```bash
docker run -p 5000:5000 welcome-app
```

#### List Containers
```bash
# Running containers
docker ps

# All containers
docker ps -a

# Container IDs only
docker ps -q
```

#### Stop Container
```bash
docker stop <CONTAINER_ID>
```

### Docker Hub Operations

#### Pull Image
```bash
docker pull docker/getting-started
docker run -d -p 80:80 docker/getting-started
```

Access at: `http://127.0.0.1/tutorial/`

#### Remove Image
```bash
docker image rm -f welcome-app
```

#### Tag and Push Image
```bash
# Build with tag
docker build -t yaropaul/welcome-app .

# Rename image
docker tag yaropaul/welcome-app yaropaul/welcome-app1

# Push to Docker Hub
docker login
docker push yaropaul/welcome-app:latest

# Run from Docker Hub
docker run -d -p 5000:5000 yaropaul/welcome-app:latest
```

### Docker Compose

#### Start Services
```bash
docker compose up
```

#### Stop Services
```bash
docker compose stop
```

## Project Structure

```
Python_data_mlops/
├── 1-Python Basics/
├── 2-Control Flow/
├── 3-Data Structures/
├── 4-Functions/
├── 5-Modules/
├── 6-File Handling/
├── 7-Exception Handling/
├── 8-Class And Objects/
├── 9-Advance Python Concepts/
├── 10-Data Analysis With Python/
├── 11-Working With Databases/
├── 12-Logging In Python/
├── 13-Flask/
├── 14-MlFlow/
├── 15-Docker-Basic/
├── 16-AzureMachineLearning/
├── requirements.txt
└── README.md
```

## Learning Path

### Beginner Track (Modules 1-7)
Start here if you're new to Python. Cover basics through exception handling.

### Intermediate Track (Modules 8-12)
Object-oriented programming, advanced concepts, and data analysis.

### Advanced Track (Modules 13-16)
Web development, MLOps, containerization, and cloud ML.

## Usage

1. Navigate to any module directory
2. Open the corresponding Jupyter notebook
3. Follow along with the examples
4. Complete the assignments in the solution notebooks

## Best Practices

- Always activate your conda environment before starting
- Keep your dependencies updated
- Use version control for your code
- Follow PEP 8 style guidelines
- Write tests for your code
- Document your experiments in MLFlow
- Containerize your applications for reproducibility

## Troubleshooting

### MLFlow Issues
- Ensure MLFlow is installed: `pip install mlflow`
- Check if port 5000 is available
- Verify artifact store permissions

### Docker Issues
- Ensure Docker daemon is running
- Check port conflicts
- Verify Dockerfile syntax

### Environment Issues
- Verify correct Python version
- Reinstall dependencies if needed
- Check conda environment activation

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is intended for educational purposes.

## Contact

For questions or feedback, please open an issue in the repository.