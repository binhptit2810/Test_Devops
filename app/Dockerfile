# Giai doan 1: Build bang Gradle + JDK 17
FROM gradle:8.10-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai doan 2: Chay chi bang JRE 17 + file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao user thuong (khong dung root)
RUN addgroup -S app && adduser -S app -G app

# Copy jar tu giai doan build va gan quyen cho user app
COPY --from=build --chown=app:app /src/build/libs/shoplite.jar /app/shoplite.jar

USER app

# Ho tro truyen phien ban luc build (dung cho 4.3.4d sau nay), mac dinh "dev"
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]