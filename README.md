Service overview:

- Implement Redis Pub/Sub Message Broker for chat application.

![IMG20260222104713.jpg](redis-chat/src/main/resources/static/IMG20260222104713.jpg)

How to run:
- start docker container with redis: docker run -d -p 6379:6379 redis
- run application
- open url: http://localhost:8080/chat.html

Run on another instance:
- Open terminal
- Go to project directory and run : 
  - mvn clean package -DskipTests
  - java -jar target/redis-chat-0.0.1-SNAPSHOT.jar --server.port=7070