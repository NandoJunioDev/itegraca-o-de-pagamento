FROM eclipse-temurin:21-jdk
LABEL authors="Fernando"
WORKDIR /app
COPY target/Itegracaopagamento.jar app.jar
EXPOSE 8080
CMD["java", "-jar", "app.jar"]

ENTRYPOINT ["top", "-b"]