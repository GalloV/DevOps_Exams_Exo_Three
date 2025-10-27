# WordPress with MySQL - Docker Compose

A WordPress blog setup with MySQL database using Docker Compose.
## Architecture

The application consists of two services:
- **WordPress**: Web application running on port 8080
- **MySQL**: Database service for WordPress data storage

- WordPress running on port 8080
- Persistent data storage for both services
- Health checks for database availability
- Isolated network for service communication


### Starting the Application
```bash
docker-compose up -d
#To view logs
docker-compose logs -f
```

### Accessing WordPress

To access wordpress Open your browser and navigate to: `http://localhost:8080`

