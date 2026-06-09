
## Tech stack used in the project.

- Java 25
- Spring Boot
- MySQL
- Sprint Security
- JWT


### Setup
 
1. Clone the repository
```
git clone https://github.com/dominykas/url-shortener.git
```
 
2. Create a MySQL database
```sql
CREATE DATABASE urlshortener;
```
 
3. Update `src/main/resources/application.properties` with your database credentials
```
spring.datasource.url=jdbc:mysql://localhost:3306/urlshortener
spring.datasource.username=root
spring.datasource.password=your_password
```
 
4. Run the application
```
mvn spring-boot:run
```
 
The app will start on `http://localhost:8080`

## API Endpoints
 
| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | /auth/register | No | Register a new user |
| POST | /auth/login | No | Login and receive JWT token |
| POST | /shorten | Yes | Shorten a URL |
| GET | /{shortCode} | No | Redirect to original URL |
 
## Usage Examples
 
### Register
```
POST /auth/register
Content-Type: application/json
 
{
    "username": "dominykas",
    "email": "dom@gmail.com",
    "password": "password123"
}
```
 
### Login
```
POST /auth/login
Content-Type: application/json
 
{
    "email": "dom@gmail.com",
    "password": "password123"
}
```
 
### Shorten a URL
```
POST /shorten
Authorization: Bearer your_jwt_token
Content-Type: application/json
 
{
    "originalUrl": "https://www.google.com"
}
```
