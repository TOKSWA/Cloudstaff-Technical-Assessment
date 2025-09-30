# WordPress Docker Multi-Container Setup

This project sets up a **WordPress environment** with **MySQL** using Docker Compose. It creates a multi-container setup where WordPress runs in one container and MySQL runs in another, with persistent storage.

---

## **Project Structure**

- `docker-compose.yml` → orchestrates WordPress and MySQL services  
- `Dockerfile` → optional, used to customize WordPress (e.g., install plugins or PHP extensions)  
- `README.md` → this documentation  

---

## **Services**

1. **WordPress**
   - Image: `wordpress:latest`
   - Exposed on port `8080`
   - Connects to MySQL database
   - Stores website files in a Docker volume (`wp_html_data`) for persistence

2. **MySQL**
   - Image: `mysql:8.0`
   - Uses non-root user for WordPress connection (`wp_user`)
   - Persistent storage using Docker volume (`wp_db_data`)
   - Configured for WordPress compatibility (`mysql_native_password`)



