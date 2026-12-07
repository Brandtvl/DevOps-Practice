FROM eclipse-temurin:21-jdk
WORKDIR /app
RUN curl -O https://jdbc.postgresql.org/download/postgresql-42.7.2.jar
COPY App.java .
RUN javac -encoding UTF-8 App.java
CMD ["java", "-cp", ".:postgresql-42.7.2.jar", "App"]
